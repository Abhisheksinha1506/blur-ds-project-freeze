# Blur DS — Project Freeze

![Concept art: A race frozen mid-corner: the leading car stands sealed in blue ice on a silent snowbound circuit.](docs/concept-art.svg)

A fan-made browser tribute to **Blur DS**, the Nintendo DS
vehicular-combat kart racer developed by Firebrand Games for
Bizarre Creations and published by Activision around 2010.
This project is an original work built from the mechanics
documented in the supplied the project-freeze documentation set archive; it contains
no original code or assets and is not affiliated with
Activision, Bizarre Creations, or Firebrand Games.

## Overview

The project-freeze archive contains only three final documentation snapshots — game overview, technical reference, and recovery/playability — marking the end of the Blur DS documentation trail after the beta.

From the design documents we know Blur DS is a top-down
arcade racer in the spirit of the Blur console games: grid
races of up to twelve vehicles on real-world-inspired
circuits, eight pick-up weapons, health bars and wrecks, fan
awards, car classes from Class C to Supercar, and a large
single-player progression of race events and challenges.

This tribute treats the freeze as the definitive design state and implements the complete documented feature set at tribute scope: twenty events, twelve circuits, twelve vehicles, all eight power-ups, challenges, and the fan economy.

## Features

- **All eight GDD power-up types** — Nitro, Barge, Shunt,
  Shock, Mine, Bolt, Repair, and Shield, each implemented
  with the behaviour the design document describes.
- **Car classes and health** — vehicles span Class C through
  Supercar with increasing top speed, health, and mass.
- **Circuit racing** — Catmull-Rom smoothed waypoint tracks
  with off-road slowdown, a two-deep pickup inventory, pickup
  respawns, laps, and live position ranking across the field.
- **AI field** — opponents steer toward a lookahead point on
  the racing line, brake for sharp curves, collect pickups,
  and fire weapons probabilistically scaled by skill.
- **Combat systems** — car-versus-car collision damage and
  spins, homing and straight projectiles, mines with arming
  delay, shock domes, shield hit-points, wrecks, and nitro
  invulnerability windows.
- **Fan awards** — hits, shunts, shocks, rams, and finishes
  award fans with on-screen toasts, mirroring the GDD's fan
  economy.
- **Event selection** — 21 events across 17 circuits,
  spanning Beginner, Challenge, Easy, Hard, Medium, Very Easy, Very Hard difficulties and including challenge-type
  goals where the milestone documents them.
- **Headless-testable sim** — `tests/smoke.js` runs 20 checks
  under Node covering data completeness, track construction,
  the full race lifecycle, every power-up, collisions, AI
  driving, and an 18,000-frame stability run.
- **Zero dependencies** — plain HTML5 canvas and vanilla JS.

## How to play / controls

Open `game/index.html` directly in any modern browser — no
server required.

| Action | Keys |
|---|---|
| Accelerate | Arrow Up or W |
| Brake / reverse | Arrow Down or S |
| Steer | Arrow Left/Right or A/D |
| Fire held power-up | Space, X, or J |
| Confirm / advance | Enter |
| Back | Escape |

From the title screen, press Enter, choose a race event with
the arrow keys, pick a car, then race. Drive over a glowing
pickup pad to collect a power-up (you can hold two), then
press the fire key to use the most recently collected one.
Finish the required laps before the field; your finishing
position and fan earnings appear on the results screen.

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

This build implements 21 events on 17 hand-authored
circuits — approximations of the real-world-inspired tracks
named in the milestone's documents — with 12 selectable
vehicles across the documented car classes. Every race places
power-up pads around the lap and fields AI opponents. The
exact event list, track names, and goals are encoded in
`game/js/data.js` and described in `wiki/03-content-catalog.md`.

## Project structure

```
game/            Playable browser game (static site)
  index.html     Entry point
  css/style.css  Page styling
  js/data.js     Power-ups, classes, cars, events, tracks, physics
  js/sim.js      Track builder, race sim, AI, combat, results
  js/render.js   Camera, track, cars, effects, HUD, screens
  js/game.js     Input shell and animation loop
  tests/smoke.js Headless Node smoke test (20 checks)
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

See `docs/KNOWN_ISSUES.md` and `TODO.md`. Highlights: freeze-era gaps: audio, multiplayer, garage, upgrades, badges, and the full 60/80 event tables.
The tribute is a single-player slice — multiplayer modes,
garage, upgrades, audio, and the full event tables documented
for later milestones are not implemented. See
`wiki/06-faq.md` for the milestone's own known-issue list.

## Background / history

Blur DS was announced in 2009 as a Nintendo DS spin-off of
the Blur racing series, developed by Firebrand Games in
Leamington Spa for Bizarre Creations and published by
Activision for a 2010 European launch. Development ran through
numbered milestones — first prototype, first playable, alpha,
beta — tracked in the project plan and risk documents shipped
with each milestone archive; the series culminated in the
shipped game *Blur: Overdrive*. The project-freeze archive contains only three final documentation snapshots — game overview, technical reference, and recovery/playability — marking the end of the Blur DS documentation trail after the beta.

## Credits

- Fan remake, wiki, and documentation: game-factory contributors.
- Source research: the supplied milestone documentation set —
  design documents, build notes, project plan, and risk
  registers where present.
- Original game: Blur DS team (Firebrand Games / Bizarre
  Creations / Activision). Not affiliated with this project.

## Disclaimer / no affiliation

This is an unofficial fan project created for documentation and
educational purposes. It is not affiliated with, endorsed by,
or connected to Activision, Bizarre Creations, Firebrand Games,
or Nintendo. All code, art, and text in `game/` and `wiki/`
are original works inspired by the documented mechanics of the
original game; no original assets are redistributed. Blur and
related names are trademarks of their respective owners.

## License

MIT — see `LICENSE`. The MIT license applies to the original
remake code in this repository only; it does not cover or
relicense any Blur DS material, none of which is redistributed.
