# Switchyard Rally

Eight animal mechanics race across an island of working harbors, tile kilns, kite workshops and foundries. Read the rise of a bank, let the rear tires slip, carry a charge through the corner and decide whether to spend a tool before the next supply line. The Workshop Cup connects four original three-dimensional circuits. A single driver can learn a clean lap offline, race a field of rivals, share a couch with friends or enter an online race.

![Pippa and her kart](assets/pippa.png)

[3D starter asset](assets/pippa.glb) · [Workshop Cup course atlas](assets/course-atlas.svg) · [Race display](screens/race.md) · [Build decisions](QUERIES.md) · [Research decisions](comparative.md) · [Acceptance](verification/acceptance.md)

The original static model supplies Pippa, her kart, head pivot and four wheel pivots for downstream rigging. Treat the image as an art reference and the model as a source for the playable asset. Validate placement against the shared physics envelope. The route atlas describes course shape. Drive on the compiled geometry, preserving grade and bank even when the printed map hides them.

## What to build first

Open [the race screen](screens/race.md) alongside [the first course](tracks/cup.md). Explore five distinct visual treatments of the same race moment. Use one approved camera pose following Pippa into a bend on Lantern Quay. A neighboring kart moves into the inside line, a held tool is available and a timing cue is active. Repeat in one quadrant of four-player split screen. Keep all comparisons at actual output size. Show where a driver can still see the apex, read their own cue and distinguish an approaching hazard from decoration. Compare quiet and crowded scenes with reduced motion and without sound before selecting a treatment.

For the first playable exercise load one validated loop and the common machine. Run the same driver commands in free practice and through the headless runner. Inspect wheel loads, chassis orientation, gate crossings and the first completed timed lap. Save and replay the run, compare checkpoint state, then add a second seat and a competing line. Rendering two viewpoints must preserve the driving result. Populate the field and add tools only after an unassisted kart can finish and recover reliably. This is an integration order. Independent contributors can develop the other domains against the published ports.

The complete specification includes original course layouts, character direction, camera behavior, controls, race screens, vehicle and collision dynamics, opponents, tools, progression, network boundaries, accessibility, recovery and release tests. It specifies a game to implement. The source model and atlas alone do not constitute an executable release.

## Global invariants

- One immutable event release governs every participant from grid through results. Presentation quality, cosmetic selections, account tier and service availability confer no handling advantage.
- Time advances at 120 whole ticks per second. A tick commits one coherent state. Repeated presentation, connection repair, replay scrubbing and profile synchronization cannot apply a committed effect twice.
- Forward, up and right are three-dimensional. Every support sample, contact, swept crossing and return placement identifies its physical surface. A projected overlap alone cannot establish contact or route progress.
- Every controller contributes through the same bounded commands. AI may select a line or decide when to brake. It cannot teleport to a waypoint or adjust a rival's grip.
- A legal lap requires ordered evidence. A reset does not earn a gate, a progress estimate does not certify a finish and a predicted finish cannot award a profile fact.
- Each supply socket, tool, protection window and reward has one authoritative lifecycle. Simultaneous requests resolve in the specified order regardless of render or message order.
- A driver can exit or recover from every interactive failure. An interrupted local write preserves the last complete generation. An uncertain competitive outcome stays uncertain until reconciled.
- Road cues remain legible without music, speech, color discrimination or vibration. Each occupied split view exposes its own required information. No screen reader announcement or accessibility choice mutates another seat.

Consult [proof obligations](contracts/invariants.md) for the assumptions and inductive arguments. Use [dynamics oracles](verification/dynamics.md) before subjective tuning. Changes to an authority boundary require updated replay and recovery tests.

## Dependency graph

Each arrow connects a prerequisite to a consumer. The document headers are authoritative. Shared foundations support parallel work on handling, scenery, controls, career and services. The terminal verification chapter joins the complete release.

```mermaid
flowchart TD
  N0["contracts.model"]
  N1["contracts.simulation"]
  N2["screens.home"]
  N3["world.course"]
  N4["tracks.cup"]
  N5["world.queries"]
  N6["racing.vehicle"]
  N7["racing.contacts"]
  N8["racing.maneuvers"]
  N9["racing.items"]
  N10["racing.route"]
  N11["presentation.studio"]
  N12["racing.rules"]
  N13["progression.garage"]
  N14["racing.planner"]
  N15["tracks.validation"]
  N16["screens.garage"]
  N17["racing.ai"]
  N18["screens.race"]
  N19["online.protocol"]
  N20["progression.practice"]
  N21["screens.events"]
  N22["online.sessions"]
  N23["presentation.camera"]
  N24["progression.records"]
  N25["screens.social"]
  N26["presentation.motion"]
  N27["operations.delivery"]
  N28["contracts.invariants"]
  N29["verification.dynamics"]
  N30["verification.acceptance"]
  N0 --> N1
  N0 --> N2
  N0 --> N3
  N3 --> N4
  N3 --> N5
  N5 --> N6
  N1 --> N6
  N6 --> N7
  N7 --> N8
  N8 --> N9
  N8 --> N10
  N4 --> N11
  N6 --> N11
  N9 --> N11
  N10 --> N12
  N9 --> N12
  N12 --> N13
  N12 --> N14
  N4 --> N15
  N12 --> N15
  N9 --> N15
  N2 --> N16
  N13 --> N16
  N6 --> N16
  N14 --> N17
  N16 --> N18
  N12 --> N18
  N9 --> N18
  N6 --> N18
  N17 --> N19
  N13 --> N20
  N17 --> N20
  N18 --> N21
  N3 --> N21
  N17 --> N21
  N13 --> N21
  N19 --> N22
  N11 --> N23
  N10 --> N23
  N19 --> N23
  N13 --> N24
  N22 --> N24
  N21 --> N25
  N22 --> N25
  N23 --> N26
  N8 --> N26
  N9 --> N26
  N20 --> N27
  N24 --> N27
  N27 --> N28
  N28 --> N29
  N15 --> N29
  N29 --> N30
  N25 --> N30
  N26 --> N30
  N23 --> N30
```

## Contract index

Read one document with its prerequisite chain. Raw research stays outside the implementation context. Where an implementation uncovers an ambiguous unit, ordering or eligibility rule, repair the owning contract and its boundary example before changing dependent behavior.

|Contract|Delivers|
|---|---|
|[contracts.model](contracts/model.md)|units and state, immutable release, simulation records|
|[contracts.simulation](contracts/simulation.md)|fixed tick, ordering, ports, command stream|
|[screens.home](screens/home.md)|title flow, event selection, class and course choice, control mapping, accessibility|
|[world.course](world/course.md)|track schema, route frames, swept road and trigger coordinates|
|[tracks.cup](tracks/cup.md)|four original circuit definitions, authored road geometry, gate and grid layouts, course staging|
|[world.queries](world/queries.md)|support probes, route projection, broad phase and volumes|
|[racing.vehicle](racing/vehicle.md)|rigid chassis, suspension, drivetrain and tire response|
|[racing.contacts](racing/contacts.md)|collision detection, impulses, stable contact ordering|
|[racing.maneuvers](racing/maneuvers.md)|drift charge, hop and landing, assistance, speed effects|
|[racing.items](racing/items.md)|tool sockets, awards, field effects and conflict resolution|
|[racing.route](racing/route.md)|directed gates, legal corridors, recovery and wrong-way detection|
|[presentation.studio](presentation/studio.md)|original driver roster, editable kart reference, environment art and lighting, tool silhouettes|
|[racing.rules](racing/rules.md)|race modes, launch, timing, results and tie handling|
|[progression.garage](progression/garage.md)|roster and paint, gear stamps, cup history and profile saves|
|[racing.planner](racing/planner.md)|line candidates, corner speed envelope, anticipated conflicts|
|[tracks.validation](tracks/validation.md)|route measurements, geometric admission tests, playable course acceptance, regression fixtures|
|[screens.garage](screens/garage.md)|driver selection, kart inspection, cosmetic progression, multiplayer readiness|
|[racing.ai](racing/ai.md)|driver controller, tactics, difficulty, AI recovery|
|[screens.race](screens/race.md)|race HUD, maneuver feedback, navigation, warnings, pause and recovery|
|[online.protocol](online/protocol.md)|authoritative ticks, prediction and reconciliation, snapshot recovery|
|[progression.practice](progression/practice.md)|practice drills, coaching and learning paths|
|[screens.events](screens/events.md)|cup flow and standings, quick race setup, practice tools, time trials, ghost comparison and results|
|[online.sessions](online/sessions.md)|lobby lifecycle, matchmaking, reconnect, participant safety|
|[presentation.camera](presentation/camera.md)|3D chase rig, occlusion constraints, split-screen framing, camera recovery|
|[progression.records](progression/records.md)|time trial evidence, replay playback, leaderboards and ghosts|
|[screens.social](screens/social.md)|split-screen operation, room and queue states, network reconciliation, participant safety|
|[presentation.motion](presentation/motion.md)|driver rig, kart animation, effects and tactile timing, spatial sound|
|[operations.delivery](operations/delivery.md)|installation, release and asset validation, persistence, runtime budgets|
|[contracts.invariants](contracts/invariants.md)|state predicates, numerical bounds, liveness and proof obligations|
|[verification.dynamics](verification/dynamics.md)|physics reference calculations, solver comparisons, telemetry fixtures|
|[verification.acceptance](verification/acceptance.md)|headless acceptance, complete races, human checks, release evidence|
