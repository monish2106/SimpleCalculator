## Repo snapshot

This is a small, static client-side calculator app. Files to know:

- `index.html` — single static page with the calculator markup and inline `onclick` handlers on buttons.
- `script.js` — core logic: DOM access and functions `append(value)`, `clearDisplay()`, `deleteLast()`, `calculate()`; uses `eval()` after simple symbol replacements.
- `style.css` — all styling; CSS classes of interest: `.calculator`, `.display`, `.buttons`, `.operator`, `.equals`, `.clear`.

## Big-picture architecture & design intent

- No build system, no backend: the app is intended to run directly in a browser. Keep changes minimal and client-only unless you add a proper build or tests.
- UI wiring uses inline `onclick` attributes in `index.html` (e.g., `onclick="append('7')"`). When changing behavior prefer keeping the same approach unless you intentionally migrate to add an event delegation layer — document that change in the PR.
- `script.js` manipulates the single display element `id="display"` and stores the entire expression as the element's `innerText`.

## Safe & focused editing rules for an AI agent

- Preserve existing DOM IDs and classnames (`display`, `.operator`, `.equals`, `.clear`) unless the change is accompanied by an update to both markup and `script.js` and a note in the PR describing the rename.
- Avoid large refactors (framework conversions, moving to modules) in a single patch. If proposing a refactor, split into: (1) non-breaking tests or smoke checks, (2) small migration commit, (3) final switch.
- Be conservative with `eval()` usage: `calculate()` currently does `eval(display.innerText.replace('÷','/').replace('×','*'))`. If replacing `eval`, propose and include tests or manual QA steps because this is a functional hot path.

## Concrete examples to reference

- To append digits/symbols: `append(value)` updates `document.getElementById('display').innerText`.
- To clear: `clearDisplay()` sets the display to `'0'`.
- To delete last char: `deleteLast()` slices the display string and restores `'0'` when empty.
- To evaluate: `calculate()` replaces unicode operator glyphs and calls `eval()` inside a try/catch; errors set display to `'Error'`.

## Developer workflows (how to run & test manually)

- Open `index.html` in a browser for quick testing.
- For a simple local server (recommended when testing CORS/DevTools behavior):

  - Python: `python -m http.server 5500` and open `http://localhost:5500`.
  - Or use any static server (VS Code Live Server extension is also fine).

## What to do in a PR

- Keep changes small and focused. Each PR should include a short testing checklist (how you tested the calculator manually). Example checklist: "Open index.html, click 1+2= -> expect 3; test ÷ and × glyphs; test delete/backspace; test decimal handling."
- If you touch `calculate()`, include test steps or small unit harness (if adding a JS test runner, add a minimal `package.json` and explain the added toolchain in the PR).

## Where to look for follow-ups

- If adding instrumentation or telemetry, prefer non-invasive changes and document the privacy implications in the PR.
- Large enhancements should be proposed in an issue before implementation.

If any of the above is unclear or you'd like the instructions extended (examples for a refactor plan, or a tiny test harness), tell me what to add and I will update this file.
