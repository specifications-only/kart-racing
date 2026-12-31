---
id: contracts.simulation
domain: contracts
depends_on: [contracts.model]
produces: [fixed tick, ordering, ports, command stream]
---

# Fixed tick and execution ports

An event starts with a compiled course, sealed release, seat table and deterministic initial state. A step reads state Sₜ at boundary t and accepts exactly one normalized command per participating slot for [t,t+1). It produces Sₜ₊₁ plus observations. A spectator can see an interpolated state later. A record adjudicator always uses the accepted state trajectory.

## Time accumulation

Represent elapsed device duration by integer nanoseconds where available. Add 120 times each elapsed interval to an accumulator whose one-tick denominator is 1,000,000,000. While the accumulator covers a full tick, subtract the denominator and advance once. This avoids accumulating a rounded 8,333,333 ns step. After a catch-up batch the rendering fraction is the remaining accumulator divided by the denominator only when no complete ticks remain.

Permit up to eight normal catch-up steps per presentation service. If time remains, suppress expensive drawing and service another simulation batch. Never advance the race clock by unexecuted ticks. A local event interrupted by a device suspension enters an explicit paused state and discards elapsed suspension time. A competitive online client losing a substantial interval requests a current authority snapshot and marks local prediction unavailable until caught up. The server continues its own fixed timeline. A host that cannot meet its required schedule records an interruption and applies the session disposition. It cannot give one driver a slower physics step.

Rendering interpolates completed positions and uses the shortest continuous rotation between compatible snapshots. A teleport, rescue, scene replacement or perspective change breaks interpolation. Camera smoothing uses its own presentation history. Repeated scene draws before the next step cannot fire new audio, particle or reward events.

One elapsed second divided into 60 frame callbacks or 144 frame callbacks produces exactly 120 steps if integer durations sum to 1,000,000,000. A 7 ms callback followed by a 10 ms callback covers two ticks with residual 40,000,000 accumulator units. The remaining fraction is 0.04. Compare this with one 17 ms callback. Test several minutes of irregular callbacks to detect cumulative drift.

## Ports

|Port|Input|Output and restrictions|
|---|---|---|
|Catalog|release and product scope|compatible event definitions, immutable assets and release diagnostics|
|Course compiler|knots, route graph, cross sections, triggers and environment|validated collision and query data, exact release and diagnostics|
|Driver input|seat, device events, action map, sample boundary|quantized axes and action edges with input sequence|
|Event creation|accepted event definition, seed, roster and compiled course|initial world, spawn and standings|
|Advance|prior state, tick commands, due world decisions|next complete state and stable observation list|
|Query|state, audience, selected seat, diagnostic mode|allowed HUD, replay, view and placement facts|
|Snapshot|event identity, state position, requested base|complete state or a recoverable declared delta|
|Restore|authorized state and compatible release|validated world or explicit incompatibility|
|Result|accepted final records and eligibility evidence|durable classification, profile work and replay references|
|Transport|session, seat binding, packet and network sample|admitted commands, acknowledgments and recovery requests|
|Persistence|profile owner, expected revision, logical effect key|committed receipt or conflict and recovery path|

No port can inject a desired rank, collision impulse or pickup result from a user interface. Debug placement and recorded input injection are restricted to isolated noncompetitive sessions, explicitly excluded from profile awards. A preview of a course should use the same compiled geometry queries as a live race.

## Tick order

1. Apply already authorized phase and session changes effective at this boundary. Expire half-open effects, process due respawns and publish changed obstacle poses for the step. An accepted result cannot reenter racing through a late input.
2. Resolve one command per seat. Convert action levels to edges once against prior accepted levels. Run due AI decisions from the same opening observation. Apply assists, phase restrictions and an approved recovery decision. A seat entering automatic recovery cannot use a tool on that tick.
3. Process eligible tool uses in stable slot order against the opening target facts. Install immediate shields and propulsion effects before new field contacts. Consume the held slot only when execution is legal. Advance drift and launch control from the opening contact state.
4. Sample wheel support, compute loads, motor and tire demands, gravity, damping and known external forces from a coherent world. Integrate velocities and predict body trajectories. Resolve impacts and support constraints under the common solver. Record continuous trajectory segments, including before and after collision velocity changes.
5. Query legal route progress, trigger intersections and tool interactions on actual driven segments. Discontinuous recovery moves never produce crossings. Sort equal-time observations by the policy below. New rewards and post-contact handling modifiers become available at the next step unless a same-step exclusive claim resolves an existing effect.
6. Update lap and finish records, off-course monitors, pocket awards, pending tool states, AI history and event phase. Recompute the provisional order. Finalize canonical numeric state once. Only then expose observations, snapshot deltas and permitted profile work.

Events at equal quantized time sort first by category, then target object key, initiating slot and occurrence ID. Apply invalid-route and terminal safety markers before gate credit. Process ordered gates and finish before tool contact, then pickups and decorative triggers. A racer already classified at that fraction cannot acquire a new pickup or be stripped of the recorded finish by an equal-time hit. An earlier accepted effect can change later steps but cannot rewrite the already solved physical trajectory of this tick.

A new field object instantiated at the opening boundary may contact another kart in that step if its arming rule allows it. A previously held tool is spent before a same-step pickup decision. A newly awarded tool cannot be used by a stale button press. Resolve all tie-breaking on the authority. Record exact reasons for rejected actions in diagnostics without requiring one visible response per suppressed repeated button.

## Input sampling

A command stores event, seat, sequence, intended tick, steer in integer [−127,127], throttle and brake in [0,255], longitudinal aim in [−127,127] and action levels for drift, use, trick, look back, recover and pause. Convert axes to normalized fractions once. An input event arriving exactly on a sample boundary belongs to the next interval under the device adapter contract. Retain rising and falling edges for short taps occurring between samples. A complete press and release before one step yields one activation and ends unheld.

Apply radial stick dead zone 0.12 by default. For vector magnitude m, map to zero for m≤0.12, otherwise multiply its unit direction by min(1,(m−0.12)/0.88). Quantize axes after calibration and invert only user-selected axes. Digital left and right cancel each other when held simultaneously. Throttle and brake together prioritize brake. Reverse is a guarded drive state. An input adapter cannot request negative throttle to bypass it.

Steering with keyboard reaches full intent in 18 ticks from center and returns to center in 12 ticks by default. Reversing direction returns to zero before building opposite magnitude. Analog input passes directly to the shared steering actuator. Assist smoothing and steering slew remain separate from the keyboard filter. A replay records the normalized post-device command and the selected assist policy so input hardware is unnecessary for faithful playback.

## Lifecycle and interruption

States are configuring, loading, staging, countdown, racing, finishing, classified, returning and aborted. An offline pause is an orthogonal frozen state with remembered return phase. Loading failure offers retry from a validated manifest or a safe return to mode setup. Staging validates every active seat, route and spawn. Countdown locks the prepared roster. Finishing still simulates unfinished entrants. Classification records one immutable order and eligibility decision. Returning has no new race inputs.

On an offline interruption retain the last complete state and restart with a visible short resumption countdown that does not advance race ticks. Clear pending input edges and require fresh activation levels. A controller reassignment updates only the seat binding. An online overlay suppresses local game inputs under the published fallback and never pauses shared time. Recovery must identify whether results were accepted before offering a retry.

## Fault isolation

A detected invalid numeric value, out-of-range body, impossible route reference or damaged snapshot needs a named failure disposition. In a local casual practice the user may restart from a verified checkpoint with loss of timed eligibility. In a competitive event preserve the last verified state, refuse publication of the invalid result and request resynchronization or adjudicated abort. A presentation fault may substitute a supported original low-detail visual, but must never alter the physics hull or collision state.
