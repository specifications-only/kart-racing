---
id: contracts.model
domain: contracts
depends_on: []
produces: [units and state, immutable release, simulation records]
---

# The race as a finite simulation

Eight island mechanics run a workshop rally across four linked venues. A player chooses a driver and machine appearance, practices a line, learns to load the tires in a slide, collects workshop tools and competes for a cup. Skill comes from reading three-dimensional roads, carrying speed through banks, timing releases, selecting safe paths and making tactical decisions. An unset network service, profile or decorative resource must never substitute a precomputed racing result.

The headless core consumes an immutable event definition, initial state, ordered driver commands and authoritative decisions. It emits a next state and an ordered effect list. No draw call, sound event, camera sample, frame duration, vibration, local wall clock or remote service query participates in the transition. A replay reader and automated test runner can use the same transition without a renderer.

## Coordinates and precision

Use a right-handed world with +Y up, +X right and forward −Z at heading zero. Positive steering and displayed yaw turn to the right. Horizontal forward at yaw ψ is (sin ψ,0,−cos ψ). Right is (cos ψ,0,sin ψ). A positive displayed yaw corresponds to a negative mathematical rotation about +Y. A positive road bank raises the right edge. Use full three-dimensional vectors for position, velocity, contact, inertia, progress and collision. Never project the entire race onto a flat driving plane.

For an oriented kart use right R, up U and forward F with R=F×U, U=R×F. The proper rotation matrix has columns R,U,−F. Store orientation as a unit rotation with one canonical sign or an equivalent representation. Angular velocity is a world-space right-hand vector. The displayed turn rate is −ω·U. Positive local forward speed is v·F. Rightward displacement is positive on R. Angles in calculations are radians. Inspector and authoring angles may use degrees with explicit conversion.

Use meters, seconds, kilograms, newtons and radians. The simulation frequency is exactly 120 ticks per second with h=1/120. Every step consumes a whole tick. Store durations and effect deadlines in integer ticks. A duration of d ticks starting at t covers [t,t+d). Timestamp a within-step event by integer tick and a normalized fraction represented in millionths. A contact at the end of one step and the start of the next is one occurrence under its feature identity. Never compute an official time by summing individually rounded display frames.

The reference uses at least 15 significant decimal digits for unrounded dynamic calculations. Submitted road positions and control points use integral millimeters. Grouped state commits quantize dynamic positions to 10⁻⁶ m, linear velocity to 10⁻⁶ m/s, angular velocity to 10⁻⁷ rad/s and orientation components to 10⁻⁹ before normalized reconstruction. Round halves to nearest even. Normalize the orientation sign by selecting the first nonzero component in scalar-first order positive. Collapse negative zero. Reject nonfinite values. Retain integer resources, tick identifiers, segment indices and random draw counters exactly.

A state release declares numeric evaluation order, supported transcendental accuracy, root tolerances and any reference tables. Cross-client prediction can diverge within or beyond presentation tolerances. An authoritative competitive record requires simulation under the approved release or a verified equivalent replay. Quantization alone does not establish identical results on every machine. Preserve authoritative checkpoints for repair and playback. A mismatching build cannot claim deterministic compatibility by comparing only a rounded lap time.

## Records

|Record|Canonical content|
|---|---|
|Release|physics and input versions, course manifests, tuning, tool tables, AI policy, scoring, number rules and compatible replay readers|
|Event|event ID, mode, course release, weather presentation, class, rules, grid, seed, assists, authoritative role and ranked eligibility|
|Seat|stable slot, local controller or remote session, driver, appearance, selected controls, assist choices, input sequence and connection state|
|Kart|center of mass, orientation, linear and angular velocities, previous accepted pose, wheel states, control filters, drive direction and recovery state|
|Wheel|mount, steering angle, support hit, suspension length and force, rolling speed, contact patch, grip demand and surface|
|Route|edge and progress projection, last legal station, branch choice, mandatory gate cursor, lap, wrong-way monitor, checkpoint and cut debt|
|Tool state|held tool, pending reveal, target, cooldowns, active protection, field objects, replenishment counters and resolved hit history|
|AI|difficulty, legal observations, chosen branch and lane, horizon, risk policy, reaction queue and controller memory|
|Race|phase, tick, launch instant, entrant order, accepted crossings, finish records, classification and outstanding reviews|
|Cup|ordered starts, locked event settings, committed race IDs, points and tie statistics|
|Profile|owner ID, local preferences, eligible achievements, earned appearance rights, best time records and accepted result IDs|
|Snapshot|event and release, state position, required predecessors, complete state or declared delta, evidence and prediction acknowledgments|

Use stable numeric slot order independent of connection arrival or screen position. Each physical body, tool, barrier, course object and observation has an event-scoped key. Reusing a disappeared object requires a new generation. A pickup slot can respawn under its own next generation without creating a second simultaneous winner. An event in a restarted practice uses a fresh run identity. Cumulative profile benefits name the original eligible event and rule release.

## Modes and baseline

Support practice, quick race, a four-course cup, time trial, local races for two to four participants and online private or matched races. A standard race has eight grid slots, three laps and fills permitted empty slots with computer-controlled drivers. Time trial and solo practice have one scoring kart. Ghosts are never physical entrants. Mixed local and remote control in one event is outside the initial matchmaking contract. Use explicit local seats and guest handling. A disabled online connection leaves offline play accessible.

|Class|Nominal powered speed on level asphalt|Acceleration scale|Suggested player|
|---|---:|---:|---|
|Workshop|18 m/s|0.90|Learning a line and building an initial drift|
|Circuit|22 m/s|1.00|Default competitive handling|
|Expert|26 m/s|1.08|Longer brake planning and sharper release timing|

Nominal speed is the ordinary flat-road control target. Slopes, impacts, drag, tools and limits change actual speed. All mechanics and paint schemes share a single competitive physical envelope, mass and steering limits. A new visual component cannot change the collision hull, road clearance or trigger reach. The tuning release and event mode determine comparability.

## Deterministic variation

Select a 32-bit unsigned event seed once at event creation. For each independent stream assign a stable positive stream number in the manifest. Initialize state to (seed+2654435761×stream) modulo 2³². Advance by x′=(1664525x+1013904223) modulo 2³² and use x′. This generator governs gameplay variation only. It is not a trust mechanism. Record stream state and draw count in checkpoints. Use separate streams for each AI driver and each seat's pickup awards. Camera shakes and decorative particles cannot consume those streams.

To choose uniformly in integer range [0,n) with 1≤n≤65536, let L=floor(2³²/n)×n. Draw until x′<L and use x′ modulo n. The generator has a full period under the chosen modulus, multiplier and increment. A safety guard should detect a corrupted implementation that cannot complete a draw. The reference may bound the scan by 65536 because fewer than 65536 distinct values are rejected and the full cycle cannot repeat during that interval. Define table ordering explicitly for every consumer. Do not rely on collection iteration order.
