# Android money-box proof at 542e4844

Commit under test: `542e484401494623a7ccbae9e25832985739a3a8` on `fix/money-box-keep-text-on-focus`.

- Device: Android emulator `emulator-5554` on this Linux machine.
- Input: real screen touches on the app numeric keypad (60 ms contact). Draft values read from `form_drafts.data_json` in the app database.
- Timing setup: the numeric keypad was first opened on the neighbouring zero amount box, then item 15 was tapped and the first digit followed after the measured 100 ms delay. This makes the 100 ms tap-to-key interval physically meaningful; a first tap that itself opens a keypad cannot be followed by a visible-key tap at 100 ms. Later digits were deliberately paced.
- Android accessibility exposes the zero placeholder as `0.00`; the screenshots are the evidence that an untouched zero is grey placeholder text while typed text is black. The focused screenshot is the blue-ringed box; a static capture can miss the blinking caret.

## Result summary

| Case | Runs | Result |
|---|---:|---|
| type `1234.56`, first digit at 100 ms | 10/10 | saved `1234.56` |
| focused filled `1,234.56`, Home 5 s, return by launcher/recents | 8/8 | text unchanged; draft `1234.56` |
| untouched zero placeholder, focused placeholder, first key | visual | see screenshots below |

## Timing runs: saved draft values

| Run | Typed text before Done | `creditable_tax_withheld` in draft | Result |
|---:|---|---:|---|
| 1 | `1234.56` | `1234.56` | PASS |
| 2 | `1234.56` | `1234.56` | PASS |
| 3 | `1234.56` | `1234.56` | PASS |
| 4 | `1234.56` | `1234.56` | PASS |
| 5 | `1234.56` | `1234.56` | PASS |
| 6 | `1234.56` | `1234.56` | PASS |
| 7 | `1234.56` | `1234.56` | PASS |
| 8 | `1234.56` | `1234.56` | PASS |
| 9 | `1234.56` | `1234.56` | PASS |
| 10 | `1234.56` | `1234.56` | PASS |

## Home/resume runs

| Run | Return path | Before | After | Draft | Result |
|---:|---|---|---|---:|---|
| 1 | launcher | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 2 | recents | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 3 | launcher | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 4 | recents | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 5 | launcher | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 6 | recents | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 7 | launcher | `1,234.56` | `1,234.56` | `1234.56` | PASS |
| 8 | recents | `1,234.56` | `1,234.56` | `1234.56` | PASS |

## Zero placeholder and first-key evidence

| Stage | Evidence |
|---|---|
| untouched zero amount: empty text, grey `0.00` placeholder | ![zero unfocused](android/zero-unfocused-crop.png) |
| focused zero amount before the first key: grey `0.00` remains visible in the focused box | ![zero focused](android/zero-focused-placeholder-crop.png) |
| first key `1`: black typed digit replaces the placeholder visually | ![first key](android/zero-after-first-key-crop.png) |

## Timing and resume examples

| Case | Evidence |
|---|---|
| 100 ms run 1 immediately after typing | ![100ms typed](android/timing-100ms-run1-typed-crop.png) |
| 100 ms run 1 after leaving/saving | ![100ms saved](android/timing-100ms-run1-saved-crop.png) |
| filled box before Home | ![home before](android/home-launcher-run1-before-crop.png) |
| same filled box after launcher return | ![home after](android/home-launcher-run1-after-crop.png) |

All scripted checks passed. `results.json` and `android-z-proof.log` are the machine-readable evidence.
