# Blur DS — Project Freeze — Overview

**Blur DS** was a Nintendo DS vehicular-combat kart racer by
Firebrand Games for Bizarre Creations / Activision (2010,
shipped as *Blur: Overdrive*). This repository documents and
re-implements **the project-freeze documentation set** — the project-freeze archive contains only three final documentation snapshots — game overview, technical reference, and recovery/playability — marking the end of the Blur DS documentation trail after the beta.

## Milestone scope

This tribute treats the freeze as the definitive design state and implements the complete documented feature set at tribute scope: twenty events, twelve circuits, twelve vehicles, all eight power-ups, challenges, and the fan economy.

- 21 events, 17 circuits, 12 vehicles.
- All eight documented power-up types: Barge, Shunt, Bolt,
  Shock, Mine, Repair, Shield, Nitro.
- Classes C / B / A / Supercar with health bars and wrecks.
- Laps, live positions, fan awards, results.

## The remake

`game/` is an original top-down canvas racer — vanilla JS, no
dependencies — implementing the milestone's documented scope.
`tests/smoke.js` runs 20 headless checks under Node.
