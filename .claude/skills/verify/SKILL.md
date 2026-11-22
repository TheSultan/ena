---
name: verify
description: How to run and verify the Ena games (static HTML, no build) headlessly on this machine.
---

# Verifying Ena games

Static HTML files, no build step. Open `<game>/index.html` directly.

Node here is v9 (too old for Playwright), but Google Chrome is installed. Drive games headlessly:

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$CHROME" --headless=new --disable-gpu --allow-file-access-from-files \
  --window-size=1300,1100 --virtual-time-budget=6000 \
  --screenshot=out.png --dump-dom "file:///path/to/harness.html"
```

For interaction (clicking buttons, switching modes), write a scratchpad harness page that iframes the game, scripts clicks via `iframe.contentDocument`, and writes assertion results into a `<pre id="out">` — then grep the `--dump-dom` output and Read the screenshot. `--allow-file-access-from-files` is required for cross-frame access on file://.

Gotchas:
- `--virtual-time-budget` fast-forwards timers and CSS animations; `getComputedStyle` opacity readings mid-run can be stale under virtual time — trust the final screenshot for visual state.
- Confetti and pop-in animations mean waiting ~2.5s (virtual) before asserting on the scene.
