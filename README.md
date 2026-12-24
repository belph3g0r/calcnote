<div align="center">

<h1>CalcNote</h1>

<p>A simple, minimal notepad calculator for Android.</p>

<p><a href="https://github.com/belph3g0r/calcnote/releases/latest/download/CalcNote-v1.5.apk"><strong>Download v1.5 (APK)</strong></a> &nbsp;·&nbsp; <a href="https://github.com/belph3g0r/calcnote/releases/latest">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/belph3g0r/calcnote/releases">All versions</a></p>

</div>

---

<img align="left" width="120" hspace="12" src="assets/screenshots/mint-budget.jpg" alt="Notes and running totals" />

### Notes & running totals

Label every line as you go and watch running totals update top to bottom. Press `=` anytime to lock a subtotal.

- Long-press and drag the divider to resize columns; your split saves automatically.
- Keep separate tabs — tap `+` to add, long-press to rename or delete.
- Undo (`↶`), redo (`↷`), and one-tap plain-text sharing.

<br clear="left" />

---

<img align="left" width="120" hspace="12" src="assets/screenshots/black-scientific.jpg" alt="Scientific calculator mode" />

### Scientific mode

Keep the layout clean for everyday math, then turn on scientific mode whenever you need more.

- `DEG`/`RAD`, trig & inverse trig, logs, roots, powers, factorials, `π`, and `e`.
- `EXP`, `Ans`, and memory keys (`MC`, `MR`, `M−`, `M+`).

<br clear="left" />

---

<img align="left" width="120" hspace="12" src="assets/screenshots/history.jpg" alt="Calculation history" />

### History

Every subtotal you lock with `=` and every cleared or deleted sheet is saved automatically.

Tap any entry to reopen it as its own tab and continue where you left off.

<br clear="left" />

---

<img align="left" width="120" hspace="12" src="assets/screenshots/settings.jpg" alt="Settings dialog" />

### Settings

Everything lives in one clean sheet — flip scientific mode on or off and pick the theme that feels right.

<br clear="left" />

---

## Themes

Five built-in palettes across dark, light, and pure AMOLED:

<p align="center">
  <img src="assets/themes.svg" alt="CalcNote themes: Mint, Paper, Black, Ocean, and Rose" width="100%" />
</p>

## Lightweight & Private

CalcNote is **1.1 MB**, opens fast, and works completely on your device.

- **Offline only** — no internet permission, no ads, no analytics, no accounts.
- **No extra permissions** — no access to storage, contacts, camera, mic, or location.
- **Stored locally** — your tabs, history, theme, and divider split stay on your phone (`allowBackup="false"`).
- **Signed & optimized** — built with R8 optimization and signed with a dedicated RSA-4096 key (v2 & v3 schemes).

## What's Fixed in v1.5

CalcNote **v1.5** updates directly over v1.0 (same RSA-4096 signing key) and fixes calculation accuracy, operator behavior, and input edge cases:

- **Exact decimal arithmetic** — `+`, `−`, `×`, `M+`, and `M−` now use `BigDecimal` math to avoid floating-point rounding noise (e.g., `0.1 + 0.2 = 0.3`).
- **Proper order of operations** — `×` and `÷` rows bind to the number directly above them; press `=` to close and lock a group.
- **Standalone percentage fix** — relative `+`/`−` percentages apply only to standalone percentage rows (e.g., `+ 10%`), not grouped expressions ending in `%`.
- **Implicit multiplication** — expressions with trailing digits (e.g., `(2)3`, `2!3`) now multiply as expected.
- **Invalid expression errors** — invalid or incomplete lines now show `Error` instead of being silently skipped in the running total.
- **Scientific notation & precision** — tiny non-zero values (`1e-12` to `1e-9`) display in scientific notation instead of rounding to `0.00`, `1E+n` exponents parse properly, `EXP` blocks duplicate or invalid placements (and non-sign operators after `E`), and `Ans`/`MR` recall uses 15-digit `BigDecimal.valueOf` precision.
- **Safer `Ans` / `MR` insertion** — auto-wraps recalled values in parentheses when placed right after a digit or decimal, returns `0` for `Ans` on the first row, and ignores empty or invalid values.
- **Smarter input & backspace** — leading `.` formats as `0.`; `%`, `!`, `^`, `x²`, `x⁻¹`, and `EXP` are ignored without a preceding value; pressing `⌫` on a row with an empty expression and a note moves up instead of deleting the note.
- **State safety** — added bounds guards for active tab index, theme index, empty tab lists, and divider split.

## Details

- **Current Version:** [v1.5](https://github.com/belph3g0r/calcnote/releases/tag/v1.5) (in-place update over [v1.0](https://github.com/belph3g0r/calcnote/releases/tag/v1.0))
- **Previous Version:** [v1.0](https://github.com/belph3g0r/calcnote/releases/tag/v1.0) — initial public release
- **Size:** 1.1 MB
- **Requires:** Android 7.0 or newer
- **Network:** Offline — no internet access
- **License:** All Rights Reserved

## License

Copyright © 2026. **All Rights Reserved.**

CalcNote is free to download and use for **personal, non-commercial use only**.
You may not copy, modify, fork, redistribute, reverse engineer, or reuse any part of this app or its design without written permission. See [LICENSE](LICENSE) for full details.

---

<p align="center">
  <sub>Simple, calm, and built to stay out of the way.</sub>
</p>
