# Code Review: HUD Feature and Screenshot/Message Timing Analysis

## Executive Summary

After thorough analysis, I've identified **critical timing misalignment** between HUD updates and screenshots, plus several message modification points. Here are the key findings:

---

## 🔴 CRITICAL: Screenshot-HUD Timing Misalignment

### The Problem

You are **correct** - there IS a timing issue. Here's the sequence:

```python
# In run_agent() loop:

1. bgra = capture_screenshot(conv)        # Screenshot WITH old HUD
2. png_data = _encode_png_rgb(bgra, ...)  # Encode old HUD
3. resp = call_vlm(goal, png_data)        # Model sees old HUD
4. # ... parse response ...
5. ov.set_story(story)                    # Update to NEW story
6. ov.render()                            # Render NEW HUD
7. ex.execute(cmd)                        # Execute action
8. wait_for_screen_settle(conv)           # Wait for stability
9. # Loop back to step 1
```

**The bug:** Step 1 captures the screenshot that will be sent to the model in step 3, but the HUD is updated in steps 5-6 **AFTER** the model has already processed the old screenshot.

### The Consequence

The model sees a **historical/stale HUD message** that describes a previous state, not the current one. This creates:
- Confusion about what was already attempted
- Redundant actions
- Poor decision-making based on outdated context

### The Fix

Move the screenshot capture to **after** HUD rendering:

```python
def run_agent(goal: str, debug_dir: Path | None = None, initial_hud: str | None = None) -> None:
    sw, sh = get_screen_size()
    conv = CoordConverter(sw, sh, SCREEN_W, SCREEN_H)

    with OverlayManager(sw, sh) as ov:
        story = (initial_hud or "").strip()
        if story:
            ov.set_story(story)
            ov.render()

        ex = ActionExecutor(conv)
        step = 0
        failed_parses = 0

        while True:
            step += 1

            # ✅ FIX: Capture AFTER the current HUD is rendered
            # (on first iteration, this captures the initial_hud)
            bgra = capture_screenshot(conv)
            png_data = _encode_png_rgb(bgra, SCREEN_W, SCREEN_H)

            if debug_dir:
                (debug_dir / f"step{step:03d}.png").write_bytes(png_data)

            resp = call_vlm(goal, png_data)
            d = parse_response(resp)

            if not d:
                failed_parses += 1
                if failed_parses >= 3:
                    raise RuntimeError("Failed to parse 3 consecutive responses")
                continue

            failed_parses = 0
            cmd = ActionCommand.from_dict(d)

            if not cmd.validate():
                continue

            # Update story for NEXT iteration
            new_story = _normalize_memory_field(cmd.memory)
            if not new_story and cmd.reasoning:
                new_story = "\n".join(_fallback_sentence_split(cmd.reasoning))

            if new_story:
                line_count = len([ln for ln in new_story.splitlines() if ln.strip()])
                if line_count < 6:
                    story = _merge_story(story, new_story, max_lines=16)
                else:
                    story = _merge_story("", new_story, max_lines=16)

            # Prepare HUD for next iteration (but don't capture yet)
            ov.set_story(story)
            ov.render()

            if cmd.tool == "done":
                break

            delay = ex.execute(cmd)
            time.sleep(delay)
            wait_for_screen_settle(conv)
            time.sleep(0.10)  # Let HUD settle before next capture
```

---

## 📝 Message Modification Points

### 1. **`_normalize_memory_field()` - Converts list to string**

```python
def _normalize_memory_field(mem: Any) -> str:
    if mem is None:
        return ""
    if isinstance(mem, list):
        lines = [str(x).strip() for x in mem if str(x).strip()]
        return "\n".join(lines)  # ⚠️ Joins list elements with newlines
    return str(mem).strip()
```

**Impact:** Converts model's `memory` (expected as `list[str]`) into a single multi-line string.

---

### 2. **`_fallback_sentence_split()` - Fallback reasoning parser**

```python
def _fallback_sentence_split(reasoning: str) -> list[str]:
    if not reasoning:
        return []
    parts = re.split(r"(?<=[.!?])\s+", reasoning.strip())  # ⚠️ Splits on sentence boundaries
    lines = []
    for p in parts:
        p = p.strip()
        if not p:
            continue
        lines.append(p)
    return lines
```

**Impact:** Breaks `reasoning` field into sentences when `memory` is missing. Used as fallback.

---

### 3. **`_merge_story()` - Deduplicates and truncates**

```python
def _merge_story(old_story: str, new_story: str, *, max_lines: int = 16) -> str:
    if not new_story and old_story:
        return old_story
    old_lines = [ln.rstrip() for ln in old_story.splitlines() if ln.strip()]
    new_lines = [ln.rstrip() for ln in new_story.splitlines() if ln.strip()]
    
    merged = []
    seen = set()
    for ln in new_lines + old_lines:  # ⚠️ Prioritizes new lines
        if ln not in seen:
            merged.append(ln)
            seen.add(ln)
        if len(merged) >= max_lines:  # ⚠️ Truncates at 16 lines
            break
    return "\n".join(merged)
```

**Impact:** 
- Removes duplicate lines (exact string match)
- Truncates to 16 lines max
- Prioritizes new lines over old

---

### 4. **`split_story_into_hud_lines()` - Word wrapping with ellipsis**

```python
def split_story_into_hud_lines(
    hdc: w.HDC,
    story: str,
    fonts: list[w.HFONT],
    max_width_px: int,
    max_lines_per_section: tuple[int, int, int],
) -> tuple[list[str], list[str], list[str]]:
    words = re.findall(r"\S+", story)  # ⚠️ Splits into words
    # ...
    # ⚠️ May add ellipsis if overflow
    if remaining and out[last_nonzero]:
        gdi32.SelectObject(hdc, fonts[last_nonzero])
        out[last_nonzero][-1] = _ellipsize_to_fit(hdc, out[last_nonzero][-1], max_width_px)
```

**Impact:**
- Reflows text into pixel-width-constrained lines
- Adds "…" ellipsis if content overflows
- Original phrasing may be broken mid-sentence

---

### 5. **`_wrap_words_to_lines()` - Greedy word wrapping**

```python
def _wrap_words_to_lines(hdc: w.HDC, words: list[str], max_width_px: int, max_lines: int) -> tuple[list[str], list[str]]:
    # ...
    while i < len(words) and len(lines) < max_lines:
        w0 = words[i]
        cand = (" ".join(cur + [w0]) if cur else w0)
        if cur and _text_width_px(hdc, cand) > max_width_px:  # ⚠️ Pixel-based wrap
            lines.append(" ".join(cur))
            cur = []
            continue
        cur.append(w0)
        i += 1
```

**Impact:** Breaks lines based on pixel width, not semantic boundaries.

---

## 🎯 Summary of Message Flow

```
Model Output (memory field)
    ↓
_normalize_memory_field()  [list → string with \n]
    ↓
_merge_story()  [dedupe + truncate to 16 lines]
    ↓
OverlayManager.set_story()  [store in self._story]
    ↓
OverlayManager.render()
    ↓
split_story_into_hud_lines()  [word-wrap + ellipsize]
    ↓
_draw_text_outlined()  [render to overlay bitmap]
    ↓
Screenshot captured (in NEXT iteration) ⚠️
    ↓
Sent to model
```

---

## 🔧 Recommended Fixes

### 1. **Fix Timing (Critical)**
Move screenshot capture to happen **after** `ov.render()` from the previous iteration (see code above).

### 2. **Preserve Original Memory Format**
Consider storing the raw `list[str]` from the model instead of immediately converting to string:

```python
@dataclass(slots=True)
class OverlayManager:
    # ...
    _story_lines: list[str] = None  # Store as list instead of string
    
    def set_story_lines(self, lines: list[str]) -> None:
        self._story_lines = lines or []
    
    def render(self) -> None:
        # Convert to string only when rendering
        story_str = "\n".join(self._story_lines)
        # ... rest of rendering
```

### 3. **Add Timing Diagnostics**
Log when screenshots are captured vs. when HUD is updated:

```python
import logging

logging.info(f"Step {step}: Capturing screenshot with story hash {hash(story)}")
# ... later ...
logging.info(f"Step {step}: Updated HUD to story hash {hash(new_story)}")
```

### 4. **Optional: Visual Timestamp**
Add a small frame counter to the HUD to verify sync:

```python
ov.set_story(f"[Frame {step}]\n{story}")
```

---

## ❓ Questions to Consider

1. **Should the model see its OWN previous output?** Currently it does (the HUD it rendered last time). Is this intended, or should you capture the desktop WITHOUT the overlay, then composite afterward?

2. **Is the 0.10s sleep enough?** The overlay render happens, but Windows compositor may not have displayed it yet. Consider increasing or adding a longer settle time after HUD updates.

3. **Should `_merge_story` prioritize OLD lines?** Currently new lines come first, which may drop important long-term context.

---

## Conclusion

**Your suspicion is correct:** The HUD message displayed in each screenshot is from the **previous iteration**, creating a temporal mismatch. The model is always "one step behind" in terms of what it thinks it wrote vs. what it sees.

The primary fix is to restructure the loop so the screenshot is captured **after** the current iteration's HUD has been rendered and stabilized.
