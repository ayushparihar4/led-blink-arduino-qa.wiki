# LED Blink Arduino — Project Wiki

## Purpose
This repository contains a simple embedded systems sketch for an Arduino Uno
that blinks the onboard LED (pin 13) at a fixed interval. The project is
intentionally small: its goal isn't the firmware itself, but demonstrating a
disciplined QA and collaboration workflow on GitHub — logging issues,
tracing root causes, and resolving them through branches and Pull Requests —
in a way that scales to larger, cross-domain electronics projects.

## Wiring
| Arduino Pin | Component |
|---|---|
| Pin 13 | Onboard LED (no external wiring needed) |
| GND / 5V | Powered via USB from host machine |

## QA Process
Every defect or enhancement is logged as a GitHub Issue with:
- A **label** (Enhancement / Documentation / Chore)
- A **severity** rating (Critical / High / Medium / Low)
- A **milestone** ("v1.0 Stability") to track progress toward a stable release

Fixes are made on a dedicated branch per issue (e.g. `fix/led-pin-constant`),
opened as a Pull Request referencing the issue number, and merged only after
testing evidence is recorded in the PR discussion. Lower-priority items are
left open with a proposed fix noted in a comment, rather than force-closed.