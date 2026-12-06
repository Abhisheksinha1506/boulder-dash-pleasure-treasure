# Build Plan — Boulder Dash: Pleasure Treasure

## Source material

- `Documentation/*.docx` ×7 — auto-generated audits; nearly
  every field "Unknown" (nothing was run).
- `boulder-dash-pleasure-treasure-original-documents.zip` —
  only `old-games.nfo` (1.6 KB ASCII).
- The docs reference `BDTPSetup.exe` (4 MB installer) but it
  is NOT in this archive — installer-only survivor per the
  recovery doc.

## Gold facts

- "Boulder Dash: Pleasure Treasure" — a Boulder Dash clone
  demo; genre-standard play: push boulders onto gems/enemies
  while avoiding hazards.
- Everything else (levels, enemies, items, controls, scoring)
  is undocumented.

## Approach

Original canvas Boulder Dash tribute, vanilla JS, zero deps:
tile grid with dirt digging, boulder fall/push physics,
gem/key/door/exit progression, three enemy AIs (butterfly/
fish/slime), 6 authored caves, lives/score. 26 smoke checks.
