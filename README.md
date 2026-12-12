# Boulder Dash: Pleasure Treasure

![Concept art: A digger dives for a gem as boulders tumble through a tunnel carved in gem-studded earth.](docs/concept-art.svg)

A fan-made browser tribute to **Boulder Dash: Pleasure
Treasure**, a Boulder Dash clone demo that survives only as
an installer filename — `BDTPSetup.exe` — in the supplied
audit package. This project is an original work implementing
the genre-standard mechanics the documentation describes; it
contains no original code or assets and is not affiliated
with the original developers.

## Overview

The supplied archive is the thinnest kind of game-factory
package: seven auto-generated documentation files and a
419-byte nested archive containing only `old-games.nfo`. The
documentation itself reports that the original folder held a
single 4 MB installer (`BDTPSetup.exe`) — which is not even
included in this zip — plus the info file. The game was
never run; every gameplay field in the audit docs is
"Unknown."

The one substantive fact recovered is the genre and core
loop, stated in the game-overview document: **"Push boulders
onto gems/enemies while avoiding hazards — genre-standard
Boulder Dash."** From that, this tribute implements the
canonical Boulder Dash ruleset that phrase implies: a grid
cave of dirt, walls, boulders, gems, keys, doors, exits, and
roaming enemies.

Because nothing else survives, all level layouts, enemy
behaviors, item sets, and scoring values are original
inventions consistent with the genre — and the docs and wiki
say so plainly rather than pretending to recover lost data.

## Features

- **Genre-faithful digging** — walk through dirt to clear
  it; walls, closed doors, boulders, and enemies block.
- **Boulder physics** — unsupported rocks fall multiple cells
  per tick, crushing enemies and the player they land on;
  walking into a supported rock pushes it one cell if the
  far side is free.
- **Collectibles & progression** — gems score 50 points,
  crushed foes score the genre-standard 1000, and each cave
  ends at a marked exit (▼).
- **Key, door, exit puzzle** — one cave requires finding the
  key to open all doors before the exit will complete the
  level.
- **Three enemy types** — Butterfly (horizontal-biased
  flutter), Fish (vertical-biased swim), and Slime (slow
  wander) with simple chase-when-near AI.
- **Six authored caves** — hand-designed 11–13-cell maps
  mixing dirt fields, boulder hazards, enemy packs, and the
  key/door finale.
- **Lives & scoring** — three lives, death reloads the
  current cave keeping score, win after cave six.
- **Headless-testable sim** — `tests/smoke.js` runs 26 checks
  under Node covering level data, digging, boulder falls and
  pushes, gem/score, enemy contact and crushing, key/door/
  exit logic, game over, and a 10,800-tick stability run.
- **Zero dependencies** — plain HTML5 canvas and vanilla JS.

## How to play / controls

Open `game/index.html` directly in any modern browser — no
server required.

| Action | Keys |
|---|---|
| Move / dig | Arrow keys or W/A/S/D |
| Start / advance | Enter |
| Quit to title | Escape |

Movement is grid-tick based (~11 ticks per second) for an
authentic retro feel. Reach the glowing exit marker to clear
each cave; grab gems for points; don't let enemies or
falling boulders touch you.

## Getting started

1. Clone or download this repository.
2. Open `game/index.html` in a browser, or run
   `python3 -m http.server` inside `game/` and visit
   `http://localhost:8000`.
3. Press Enter and play.

To verify the simulation without a browser:

```
node game/tests/smoke.js
```

To lint all JavaScript:

```
for f in game/js/*.js game/tests/*.js; do node --check "$f"; done
```

## Game content

Six caves progress from an open dirt field with a few
boulders and butterflies to dense boulder hazards with
mixed enemy packs, ending in a key-and-door puzzle cave.
Each map is 10–13 cells wide and 10 rows tall with wall
borders, periodic dirt, scattered rocks, gems, three enemy
types, one exit, and (in the finale) a key and locked
door. The HUD shows level, score, lives, and gem count.

## Project structure

```
game/            Playable browser game (static site)
  index.html     Entry point
  css/style.css  Page styling
  js/data.js     6 ASCII levels, enemies, scores, tick rate
  js/sim.js      Digging, boulder physics, enemy AI, items
  js/render.js   Canvas renderer: tiles, entities, HUD, screens
  js/game.js     Input shell and animation loop
  tests/smoke.js Headless Node smoke test (26 checks)
wiki/            Documentation wiki (open wiki/index.html)
  01-overview.md … 06-faq.md
docs/            Build plan, playtest notes, known issues
TITLE.txt        Canonical game title
DESCRIPTION.txt  One-line repo description
TOPICS.txt       GitHub topics
LICENSE          MIT license
TODO.md          Future work
BUILD_COMMANDS.txt  Lint/smoke commands used by the build gate
```

## Roadmap / known issues

See `docs/KNOWN_ISSUES.md` and `TODO.md`. Highlights: this
is a genre reconstruction, not a recovered game — the only
evidence is an installer filename and the phrase "genre-
standard Boulder Dash"; there are no original levels, no
documented enemy behaviors, no explosives/magic walls/acid,
no sound, and no highscore persistence.

## Background / history

Boulder Dash itself is one of the most cloned arcade puzzles
of the 1980s — a tile-based cave crawler where the player
digs through dirt, pushes boulders onto gems and enemies,
and collects keys to open doors to the exit. "Pleasure
Treasure" appears to have been a small clone or demake
circulating in the shareware scene, distributed as a single
Windows installer with an `.nfo` info file typical of
scene releases. The audit package that survives describes
only the installer; the installed files were never part of
the archive. This remake honors the genre description in
the docs while being entirely original content.
See `wiki/02-source-and-provenance.md`.

## Credits

- Fan remake, wiki, and documentation: game-factory contributors.
- Source research: the supplied audit documentation set and
  `old-games.nfo`.
- Original game: Boulder Dash: Pleasure Treasure developers
  (unknown; installer-only shareware/demo). Not affiliated
  with this project. Boulder Dash is a trademark of its
  respective owners.

## Disclaimer / no affiliation

This is an unofficial fan project created for documentation
and educational purposes. It is not affiliated with,
endorsed by, or connected to the original developers or to
the Boulder Dash trademark holders. All code, art, and text
in `game/` and `wiki/` are original works inspired by the
genre; no original assets are redistributed.

## License

MIT — see `LICENSE`. The MIT license applies to the original
remake code in this repository only; it does not cover or
relicense any Boulder Dash: Pleasure Treasure material,
none of which is redistributed.
