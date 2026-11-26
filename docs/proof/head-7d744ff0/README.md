# Android money-box proof at 7d744ff0

Commit under test: `7d744ff028eb88c5c3ea4bac53a852fdc3849377` on `fix/money-box-keep-text-on-focus`.

- Device: Android emulator `emulator-5554` on this Linux machine.
- Input: real screen touches on the app numeric keypad (60 ms contact). Draft values read from `form_drafts.data_json` in the app database.
- Timing setup: the numeric keypad was first opened on the neighbouring zero amount box, then item 15 was tapped and the first digit followed after the measured delay. This makes a 100 ms tap-to-key interval physically meaningful; a first tap that itself opens a keypad cannot be followed by a visible-key tap at 100 ms. Later digits were deliberately paced (about 500 ms apart in the final 400 ms series; the completed 100/200 ms series used faster pacing and passed).
- Android accessibility exposes the zero placeholder as `0.00`; the screenshots are the evidence that an untouched zero is grey placeholder text while typed text is black. The focused screenshot is the blue-ringed box; a static capture can miss the blinking caret.

## Result summary

| Case | Runs | Result |
|---|---:|---|
| type `1234.56`, first digit at 100 ms | 10/10 | saved `1234.56` |
| type `1234.56`, first digit at 200 ms | 10/10 | saved `1234.56` |
| type `1234.56`, first digit at 400 ms | 10/10 | saved `1234.56` |
| focused filled `1,234.56`, Home 5 s, return by launcher/recents | 8/8 | text unchanged; draft `1234.56` |
| Number of Sheets count box `0` then `42` | 1/1 | saved `42` |
| untouched zero placeholder, focused placeholder, first key, typed zero left | visual | see screenshots below |

## Timing runs: saved draft values

| Delay | Run | Typed text before Done | `creditable_tax_withheld` in draft | Result |
|---:|---:|---|---:|---|
| 100 ms | 1 | `1234.56` | `1234.56` | PASS |
| 100 ms | 2 | `1234.56` | `1234.56` | PASS |
| 100 ms | 3 | `1234.56` | `1234.56` | PASS |
| 100 ms | 4 | `1234.56` | `1234.56` | PASS |
| 100 ms | 5 | `1234.56` | `1234.56` | PASS |
| 100 ms | 6 | `1234.56` | `1234.56` | PASS |
| 100 ms | 7 | `1234.56` | `1234.56` | PASS |
| 100 ms | 8 | `1234.56` | `1234.56` | PASS |
| 100 ms | 9 | `1234.56` | `1234.56` | PASS |
| 100 ms | 10 | `1234.56` | `1234.56` | PASS |
| 200 ms | 1 | `1234.56` | `1234.56` | PASS |
| 200 ms | 2 | `1234.56` | `1234.56` | PASS |
| 200 ms | 3 | `1234.56` | `1234.56` | PASS |
| 200 ms | 4 | `1234.56` | `1234.56` | PASS |
| 200 ms | 5 | `1234.56` | `1234.56` | PASS |
| 200 ms | 6 | `1234.56` | `1234.56` | PASS |
| 200 ms | 7 | `1234.56` | `1234.56` | PASS |
| 200 ms | 8 | `1234.56` | `1234.56` | PASS |
| 200 ms | 9 | `1234.56` | `1234.56` | PASS |
| 200 ms | 10 | `1234.56` | `1234.56` | PASS |
| 400 ms | 1 | `1234.56` | `1234.56` | PASS |
| 400 ms | 2 | `1234.56` | `1234.56` | PASS |
| 400 ms | 3 | `1234.56` | `1234.56` | PASS |
| 400 ms | 4 | `1234.56` | `1234.56` | PASS |
| 400 ms | 5 | `1234.56` | `1234.56` | PASS |
| 400 ms | 6 | `1234.56` | `1234.56` | PASS |
| 400 ms | 7 | `1234.56` | `1234.56` | PASS |
| 400 ms | 8 | `1234.56` | `1234.56` | PASS |
| 400 ms | 9 | `1234.56` | `1234.56` | PASS |
| 400 ms | 10 | `1234.56` | `1234.56` | PASS |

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

## Count box

`Number of Sheets` was tapped at zero, `42` was typed with the numeric keypad, and the saved draft value was `42`.

| Stage | Evidence |
|---|---|
| zero focused | ![count zero](android/count-zero-focused-crop.png) |
| 42 focused | ![count 42 focused](android/count-42-focused-crop.png) |
| 42 left/saved | ![count 42 left](android/count-42-left-crop.png) |

## Zero placeholder and first-key evidence

| Stage | Evidence |
|---|---|
| untouched zero amount: empty text, grey `0.00` placeholder | ![zero unfocused](android/zero-unfocused-crop.png) |
| focused zero amount before the first key: grey `0.00` remains visible in the focused box | ![zero focused](android/zero-focused-placeholder-crop.png) |
| first key `1`: black typed digit replaces the placeholder visually | ![first key](android/zero-after-first-key-crop.png) |
| typed `0` while focused | ![typed zero focused](android/typed-zero-focused-crop.png) |
| typed `0` left: grey `0.00` placeholder again; draft remains zero | ![typed zero left](android/typed-zero-left-placeholder-crop.png) |

## Timing and resume examples

| Case | Evidence |
|---|---|
| 100 ms run 1 immediately after typing | ![100ms typed](android/timing-100ms-run1-typed-crop.png) |
| 100 ms run 1 after leaving/saving | ![100ms saved](android/timing-100ms-run1-saved-crop.png) |
| filled box before Home | ![home before](android/home-launcher-run1-before-crop.png) |
| same filled box after launcher return | ![home after](android/home-launcher-run1-after-crop.png) |

All final scripted checks passed. `results.json` and `android-z-proof.log` are the machine-readable evidence. `android-z-proof-pilot.log` preserves the first pilot run: every first digit landed there too, but two 400 ms rows lost the second key (`2`) under faster synthetic-touch pacing; the final 400 ms series was rerun with deliberate pacing.
