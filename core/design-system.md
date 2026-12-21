# FT Design System (v0.1)

Token source of truth: `system/ft-design-tokens.json` (consumed by Qt6
QML themes and mirrored in human docs). Apps must use tokens, not
hard-coded colors/sizes.

## Principles
- Real state only: every value comes from a service API; unavailable
  data is labelled (never faked). Errors carry a recovery action.
- Keyboard-first: logical tab order, visible focus ring (accent token,
  2px), shortcuts documented per dialog. Status never by color alone
  (icon + text label accompany every success/warning/error token).
- Scaling: layouts tested at 100/125/150/175/200%; minimum window
  sizes keep controls unclipped at 1366×768.
- Accessibility: AT-SPI accessible names on all controls; high-contrast
  variant token set; reduced-motion respected (no animated transitions
  when the desktop requests it).

## Tokens (summary; full values in JSON)
- color.background / surface / surface-raised / border
- color.text-primary / text-secondary / text-disabled
- color.accent (FT blue), success (green), warning (amber),
  error (red), info (blue) — each with on-color for text/icon use
- radius.small=6, radius.medium=10, radius.large=16
- spacing xs=4 s=8 m=16 l=24 xl=32
- typography: system UI font stack; scale 11/13/15/18/22 pt display

## Patterns
Standard window chrome (header bar + sidebar nav or tabs), content
max-width for settings forms, destructive actions always in error
token with explicit confirmation naming the target, progress via
indeterminate/determinate bars tied to real backend progress where
the API provides it (otherwise indeterminate + elapsed text).
Empty states: icon, one-line explanation, one primary action.
