# Changelog

## 1.2.2 — 2026-12-17

- **Fixed: in the browser address bar the first letter stayed unconverted** (`дштлув` → `дlinked`, `фьфящт` → `фamazon`).
  Chrome inline-autocompletes what you type (`дштлув|шт` with the tail selected), and the first Backspace
  removed that suggestion instead of a letter. ShiftSwitch now asks the focused field for a selection right before
  erasing and sends one extra Backspace when there is one (~1–5 ms). Terminals are excluded.
- **Fixed: false conversions under Secure Input.** While an app holds Secure Keyboard Entry, macOS hides keystrokes
  but still reports Shift, so Shift+letter looked like a tap and flipped the layout. Taps are now ignored while
  Secure Input is on, and the word buffer is dropped when it ends.
- Debug log (`debugLog`) now records the autocomplete probe.

## 1.2.1 — 2026-09-29

- Fixed the selection service on localized macOS (the Services menu is “Службы”, “Dienste”…).

## 1.2.0 — 2026-09-29

- Selected text in apps without an accessibility tree (e.g. the ChatGPT desktop app) is converted through the
  “ShiftSwitch: Convert Layout” macOS Service.

## 1.1.1 — 2026-09-29

- After converting a selection the caret stays after the new text; an immediate second tap undoes it.

## 1.1.0 — 2026-09-29

- Tap Shift with text selected to convert the selection.

## 1.0.2 — 2026-09-28

- Keys typed during a conversion are held back and replayed in order (fixed first letters landing in the old layout
  when typing right after the tap).
- Custom menu bar icon; opt-in debug log with timings only.

## 1.0.1 — 2026-09-28

- Fixed a dangling layout-data cache; asks for Input Monitoring, without which keystrokes never reach the app.

## 1.0.0 — 2026-09-28

- First release: tap Shift to retype the last word in the other keyboard layout.
