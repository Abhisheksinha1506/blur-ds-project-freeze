# Build Plan — Blur DS — Project Freeze

## Source material

The the project-freeze documentation set archive contains auto-generated
documentation plus (where present) a nested original-documents
zip with the milestone's real paperwork: Game Design Document,
build notes, project plan, risk register, and spreadsheets.

## Milestone facts

The project-freeze archive contains only three final documentation snapshots — game overview, technical reference, and recovery/playability — marking the end of the Blur DS documentation trail after the beta.

## Approach

No usable game code exists in the archive. Per factory rules
an original fan remake of the documented mechanics was built:

1. Extract gold facts (power-ups, classes, events, goals,
   vehicles, circuits) from the milestone documents.
2. Build `game/` — dependency-free top-down canvas racer:
   Catmull-Rom track builder, arcade physics, pickup
   inventory, eight power-ups, AI field, collisions, laps,
   ranking, fan awards, results.
3. Scope the data to this milestone: 21 events, 17
   circuits, 12 vehicles.
4. `tests/smoke.js` — 20 headless Node checks.
5. Wiki + README document provenance and honest scope.
