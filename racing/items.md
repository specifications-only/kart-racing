---
id: racing.items
domain: racing
depends_on: [racing.maneuvers]
produces: [tool sockets, awards, field effects and conflict resolution]
---

# Workshop tools

Every tool is an original mechanical prop made by the island crews. A spool carries a spring motor, an umbrella-like brass bell deflects an incoming hit, a gum roller lays down a sticky tread patch and a kite follows a guide line above the next kart. Preserve readable, distinct silhouettes from every chase camera. Never use a sponsor logo, borrowed character, licensed object or another game's recognizable icon as a substitute.

A racer carries one tool at a time. Practice can expose an explicit training rack under a noncompetitive rule. Time trials suppress every pickup, field effect and tool input. Ordinary quick races and the Workshop Cup use all six tools by default. A custom ruleset can disable them as a group. Any change affecting awards or item physics must be sealed with the event release.

## Socket geometry and respawn

Use the authored [cup rows](../tracks/cup.md). At each row station s compute full width W and place sockets at lateral offsets −0.30W, 0 and +0.30W in that order from the traveler's left. The collectible center is 0.65 m along the road normal from the surface. Its gameplay sensor is a sphere of radius 0.65 m. The kart pickup sensor is a sphere of radius 0.48 m at the mass center. A crossing occurs when their swept center distance first reaches 1.13 m or less. The rotating visual crate has no solid impact.

Each socket stores course release, row ordinal, lane ordinal, generation and next available tick. At event start all declared sockets are available. After an award at tick t, mark only that socket unavailable and restore at boundary t+480 with generation incremented. Two neighbors remain independently usable. Present a pre-respawn cue in the last 60 ticks. An unavailable socket has no contact outcome. A newly available socket requires an outside-to-inside contact for each racer. A kart parked inside its volume cannot farm respawns.

For every eligible approach find the earliest actual contact fraction on driven motion using the common sphere sweep. Require the correct deck, active racing state, legal route, no rescue protection blocking collection and an empty pocket. A racer holding an item can pass through without consuming the socket. A recently spent item can make that racer eligible. Sort by fraction, socket ID and seat ID. Recheck occupancy and eligibility after earlier accepted claims. A failed claim does not consume a draw. No seat can claim two sockets before the first award is resolved.

A granted tool is determined immediately and held behind a 36-tick reveal. Keep the pocket occupied throughout. Show the actual tool at the reveal boundary. An input held before reveal requires release and a fresh press. A recovery preserves a held tool and its original reveal time, except a source explicitly invalidated by event restart. The act of rescue cannot reroll it. At finish discard unused pocket contents without activation.

## Award table

Use provisional order at the opening of the pickup tick. Exclude spectators, ghosts and permanently withdrawn entrants. In a field of size n use the equivalent eight-seat rank 1+floor(7×(rank−1)/max(1,n−1)), capped at eight. A solo noncompetitive training tool mode can override the table explicitly. Group the effective rank and choose by the seat's independent random stream and a draw in [0,100). The order of columns below is canonical.

|Effective rank|Coil Jet|Patch Bell|Gum Reel|Tin Skipper|Draft Fan|Signal Kite|
|---|---:|---:|---:|---:|---:|---:|
|1|18|30|32|20|0|0|
|2–3|22|18|14|24|12|10|
|4–6|26|13|8|18|18|17|
|7–8|35|11|4|10|24|16|

Choose the first cumulative total strictly greater than the draw. For rank one, 17 gives Coil Jet and 18 gives Patch Bell. Draw 99 gives Tin Skipper. Preserve the actual draw number and table revision in the diagnostic replay, while public views disclose only the revealed tool. A rank correction arriving later cannot regenerate the award from the current position. Cosmetic random draws, UI animations and another racer's choice do not affect the seat stream.

## Use commands

Primary use comes from a fresh tool edge. Normalize a back aim when the longitudinal stick is below −0.55 in the action mapping, forward when above 0.55 and neutral otherwise, with the adapter's declared forward-positive convention. Keyboard exposes an assignable rear-use modifier separate from brake. Look-back alone never triggers a tool. Apply a 30-tick personal use cooldown. A denied activation retains the pocket and gives a short reason including no eligible target or temporary restriction.

|Tool|Legal action|Primary duration or lifetime|Counterplay|
|---|---|---|---|
|Coil Jet|Start a powered interval while driving forward|108 ticks|Requires traction and cannot carry through recovery|
|Patch Bell|Deploy one protective deflection|360 ticks or one hit|Wait for expiration or draw the deflection early|
|Gum Reel|Deposit a patch behind on an eligible road|Arms after 24 ticks, expires after 720|Change line, hop clear or use protection|
|Tin Skipper|Launch along the road forward or backward|240 ticks or two rail reflections then next collision|Move laterally or deflect|
|Draft Fan|Couple to a verified moving wake ahead|180 ticks maximum|Break proximity or line of sight|
|Signal Kite|Warn and pursue the next legal racer ahead|72 warning ticks then 300 pursuit ticks|Use protection, outlast or separate across a branch|

### Coil Jet and Patch Bell

The spring motor requests the [powered drive](maneuvers.md) with the published Coil Jet multiplier. It requires at least two loaded wheels and forward drive, with speed above 1 m/s. It starts at the use boundary. If used during an existing boost, the strongest active effect applies and both keep their own end times. An airborne command denied by the load guard leaves the tool available.

The bell deploys at the current boundary before contact observations. A second deployment while active is refused. It neutralizes one eligible Gum Reel, Tin Skipper or Signal Kite hit. Remove that attacking object, clear the bell and emit one deflection observation. It cannot prevent a crash, missed gate, road departure or slowing due to pavement. A bell expiring at tick t is absent for impacts during t. Its exact remaining interval is visible to the owner. Opponents see a recognizable open or closed profile.

### Gum Reel

At use project a point 1.6 m behind the mass center along the kart's rearward direction onto the current compatible road. Require a supported pavement, no overlap with a rescue anchor's protected spawn center, and enough horizontal room for a 0.85 m radius disk. A placement conflict returns a reason with the tool retained. Preserve the selected station and surface frame. The deposit cannot migrate to a different deck when the owner moves.

After arming, test a swept kart center against the disk expanded by 0.45 m laterally with a center height at most 0.53 m above its support plane. A sufficiently high hop clears it. The owner is immune for 90 ticks after placement and can encounter it later. On the first accepted unprotected hit remove the patch and apply a sticky interval of 90 ticks beginning next step. Multiply drive demand by 0.60 and add rolling resistance of up to 2.5 m/s² subject to tire capacity. Do not reverse the kart, lock steering or change gravity. Preserve tactile and visual feedback even if the affected driver was already slowing.

### Tin Skipper

Spawn the rounded rivet at least 1.05 m ahead or behind the owner in the requested tangent direction, 0.42 m above the supported road. Sweep the launch segment against solid barriers and reject an unsupported launch rather than placing it through a wall. Give it radius 0.22 m and road-relative initial speed 31 m/s. Its path moves in the current tangent plane. At each step parallel-project the direction onto the next connected support plane, renormalize and preserve speed except on impact. A missing permitted surface for more than six ticks retires the object. It cannot jump to another deck through a nearest-point query.

A rail normal projected into the support plane reflects incident direction d to d−2(d·n)n. Retain 85% of speed and decrement the two-reflection budget. A third rail hit, speed below 8 m/s, expiry or accepted kart hit retires it. Resolve earliest time within a tick, carrying remaining travel after each reflection. The owner is excluded for the first 24 ticks. A rivet cannot repeatedly hit the same target because the target changed its steering animation.

On contact use the closest rounded chassis witness. An unprotected hit requests a single bounded velocity change opposing current forward motion, magnitude min(3.5,0.30×max(0,vF)) m/s, plus a lateral deflection capped at 0.8 m/s directed away from impact. Apply it once at the next boundary, interrupt drift and show the hit. Do not add forward energy when the victim is in reverse. A suspended or protected kart follows its immunity policy.

### Draft Fan

Select the nearest eligible forward racer on a connected deck within 22 m along the current route, relative lateral offset at most 3 m, positive forward travel and an unobstructed segment between body centers. An active racer behind by a full lap cannot be selected just because their screen rank differs. A target must physically occupy the compatible forward corridor. Reject activation when no such target exists.

During coupling recompute the target's actual route gap each tick. Provide an extra longitudinal acceleration demand of 3.6×clamp((gap−2)/8,0,1) m/s², scaled by throttle and supported drive shares and limited by the shared grip budget. Increase the speed reference to at least 1.12 times base while eligible. Never apply lateral attraction. At a gap of two meters or less the extra demand vanishes. A line-of-sight loss or gap beyond 26 m suspends assistance immediately and retires the coupling after 12 consecutive invalid ticks. Passing the target, recovery, target retirement or an incompatible junction ends it immediately. Do not automatically attach to a new leader.

### Signal Kite

Choose the nearest racer ahead by accepted unwrapped progress on the current lap corridor within 65 m. They must be active, distinct, on a compatible route and outside rescue immunity. A driver in first place cannot target a lapped racer by cycling the array. A launch without an eligible target is refused. Store the target slot and generation. The warning follows only that target. Show the owner the accepted lock and the target a distinct non-color warning with time remaining.

After the warning interval, launch a cloth messenger along the compatible course at 33 m/s in station space. Track the owner's launch station, never the owner's later teleport. Approach the target's lateral location at up to 5 m/s. Keep the display 1.45 m above the road while using a distinct declared catch sensor. A catch requires longitudinal separation at most 0.9 m, lateral separation at most 0.85 m and compatible supported or low-airborne target height up to 0.70 m. Use continuous relative station and lateral motion for the intercept interval. A missed pass retires once the kite is 2 m beyond the target. Avoid invisible hits through alternate decks or route changes.

A catch interrupted by the bell consumes the kite and one protection. Otherwise request 72 ticks with drive demand scaled to 0.70 and a one-time forward reduction min(2.5,0.20×max(0,vF)) m/s at the next boundary. Interrupt drift. The kite cannot remove player steering or relocate them to a previous checkpoint. A target finishing, retiring, recovering or leaving the connected corridor causes retirement with no reassignment.

## Conflicts and safety

An eligible unprotected disabling hit grants 96 ticks of further attack immunity, beginning immediately after resolving the hit in the ordered interaction stage. Keep the primary effect and immunity separately. An attack contacting a now-immune target continues or expires according to its path without consuming another held defense. Two same-time projectiles against a bell resolve by stable object ID. The first is deflected. The second can hit if no other protection applies. A third cannot inflict another penalty during immunity.

Modifiers that reduce drive use the lowest active multiplier. Grip limits and normal load still apply. No gameplay tool changes a gate cursor, participant identity or awarded score directly. Suppress attacks after classification and clear all field objects on restart. Enforce a per-event active field object bound of 128. If capacity is exhausted refuse new placement without consuming the pocket, report the diagnostic and continue existing lifetimes. A fully blocked race at this limit indicates a tuning or cleanup fault requiring investigation.
