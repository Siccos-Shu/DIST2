# DIST2 — Multicomponent Distillation

**Version 1.6 (2026) | Stéphane HATTOU | Lazarus / Free Pascal**

DIST2 estimates theoretical stages for multicomponent distillation using specified compositions and relative volatilities (2–6 components).

![DIST2 illustration](DIST2.png)

## Features
- Fenske minimum theoretical stages, Underwood minimum reflux and Gilliland stage estimation.
- Pseudo-binary approximation for stage count and feed stage.
- CSV import, case saving, charts, text and PDF reports.

## Downloads
See [Releases](../../releases) for Windows and Linux x86-64 packages, the French user manual and the historical CSV example.

Extract the appropriate ZIP. On Windows run `dist2.exe`. On Linux, if necessary, run `chmod +x dist2` then `./dist2` from the extracted directory. Linux runtime dependencies may vary by distribution.

## Reference case
Import `Cas_reference.csv`. Expected values according to the user manual:

| Quantity | Expected value |
|---|---:|
| Minimum reflux | 0.9372789372 |
| Minimum stages | 5.9997957962 |
| Gilliland stages | 14.1296198368 |
| Method 2 stages | 13.7259902305 |
| Feed stage | 8.6117021433 |

## Limitations
Shortcut sizing estimates only; not a rigorous stage-by-stage simulation. No pressure/temperature-based thermodynamic equilibrium calculation. Independently verify material balances, inputs and results before engineering use. See the manual for input restrictions.

## Author and rights
Stéphane HATTOU. Copyright retained by the author. Source code is not included in this distribution. Licensed under the [Scientific Software Freeware License v1.0](LICENSE). Free personal, academic, research and internal professional use, including commercial enterprises. No unauthorized redistribution or resale. Some versions may expire; consult the author for the applicable date.

[Scientific software website](https://siccos-shu.github.io/scientific-software/)
