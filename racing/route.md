---
id: racing.route
domain: racing
depends_on: [racing.maneuvers]
produces: [directed gates, legal corridors, recovery and wrong-way detection]
---

# Proving the route

A racer can move backwards, drive on a shoulder, be pushed through a boundary or temporarily leave the ground. Position alone cannot establish a completed lap. Keep continuous physical movement, an ordered gate prefix and the last verified legal route position. Rank and recovery use those facts without silently authorizing a shortcut.

## Initial progress

Let L be the published loop length. The initial unwrapped coordinate is the signed negative grid station. Set completed laps to zero, started=false, expected gate G0 and the initial legal pose to the designated grid position. A forward G0 crossing at launch sets started=true, records the first approach split, switches the expected gate to G1 and earns no lap. Subsequent traversals require G1 through Gn followed by G0. Completing G0 after the full prefix increments completed laps exactly once and starts the next prefix unless the event is complete.

Each accepted gate record includes event, seat, lap ordinal, gate ID, physical edge, crossing tick and fraction, measured position, opening test, preceding route evidence and the next expected identity. Preserve the last accepted gate position and the most recent verified safe anchor separately. A short airborne crossing can be valid even when the gate itself is unsuitable for rescue.

## Opening and rearm

For the released roads use a gate centered on the specified station, normal T and right and up vectors R,N from the road frame. Default lateral opening extends to half width plus the published usable shoulder extent on each side, limited by the physical rail. Default center-height interval relative to the local supporting plane is [−0.05,2.50] m. A tighter course-specific opening must cover all approved trajectories and distinguish decks. Reject crossing through a wall, a wrong-height overpass or an unsupported alternate branch.

Use the oriented segment test in [spatial queries](../world/queries.md). A forward crossing requires increasing signed distance, a legal incoming path and positive velocity component along the gate's direction. A safely driven kart can crawl across a beam. Do not impose a high speed threshold to compensate for duplicate handling. The expected gate must be armed after observing a compatible position at least 0.50 m on its approach side. Record arm state per expected gate. A successful crossing consumes that arm. Later jitter cannot earn another completion.

A reversed crossing produces no positive progress and may update warning evidence. An already earned gate is retained when reversing within the route, but provisional physical progress falls with actual travel. A racer driving the entire loop backwards cannot exploit a previous G1 because the unwrapped route and approach history fail verification. To continue after reversing through several earlier sectors the racer can legally retrace them forward or recover to a safe position authorized by the established prefix. A gate crossed out of order cannot be banked for later use.

For a normal forward tick compute the set of intersected gate openings and sort by actual time then stable gate ID. A long synthetic test motion can cross two gates. Evaluate the second against the prefix after the first. Unrelated gate planes may cross a distant part of the loop. Require the gate's corresponding route segment and actual opening before treating it as an out-of-order crossing.

## Corridor validation

For each driven segment project the vehicle center and its supporting wheel witnesses onto the registered reachable route. Track an unwrapped station that changes continuously across the seam. At the start of a legal lap the normalized approach to G0 carries through to positive station without adding a second lap event. The physical station estimator can decrease during reverse. Never derive completed laps by flooring that estimator.

The legal corridor includes published road and rideable shoulders, supported alternate paths and explicitly approved air envelopes. A body straddling the shoulder edge remains valid while its center follows the approved envelope and no forbidden crossing is present. A wheel on grass affects grip independently. Check intervening trajectory segments against the corridor, including between discrete samples where a chord can clip a sharp bend. A validator may conservatively subdivide until the swept segment's clearance is decisive.

Record route uncertainty at the first invalid segment and freeze credited forward progress at its last proven value. Distinguish a numerical near-edge deviation of up to 0.10 m from a genuine forbidden cut. A minor deviation can clear after a continuous return through the same adjacent boundary within 12 ticks when measured route distance remains plausible and no mandatory gate, wall or forbidden region was bypassed. Preserve the actual path. If a required crossing falls inside unresolved uncertainty, retain its witness and validate the complete sequence before any award.

A forbidden volume, invalid branch switch, crossing a rail through geometry error, unsupported progress jump or return beyond the reachable station interval creates a route violation. Do not award intervening gates or a finish. Require a return to a documented legal witness at or before the violation, or an automatic rescue. A driver can sometimes back up and take the missing turn. Offer direction to the required gate and manual recovery. A numerically impossible crossing in a declared competitive release also generates diagnostic evidence.

For provisional order use completed prefix and a verified within-sector measure. Define the comparable unwrapped station for the current authorized loop, capped strictly below the next unearned gate while approaching it. A racer physically far beyond a missed gate stays behind all racers who have legally earned it. During a voluntary reverse let provisional progress decline below the last earned gate as actual position changes. A seat parked outside the corridor cannot retain newer progress from its illegal excursion.

## Wrong-way and stalled detection

A wrong-way sample needs compatible route evidence, speed magnitude along the road of at least 2 m/s and velocity opposing the route tangent. Use a 60-tick running evidence window. Enter warning when at least 48 samples are wrong-way and current progress is decreasing. Exit after 24 consecutive correct forward samples, after recovery or when the race state no longer needs driving. At very low speed show steering guidance toward the next gate without a flashing direction reversal. A sliding kart facing sideways but moving forward should not receive an erroneous warning.

Track lack of forward progress independently. A 240-tick interval with less than 1 m of accepted forward improvement while significant throttle is requested can offer recovery or obstacle guidance. A player intentionally stopped can remain stopped until the event timeout. Automatic rescue triggers on explicit fall volumes, invalid-route irrecoverability, inverted alignment below U·N=0.15 for 120 ticks with speed under 3 m/s, a supported wedge with 480 ticks of failed drive attempts or an approved out-of-world condition. No automated AI receives a shorter recovery than a human.

## Safe anchors

Compile candidate anchors along each route at intervals no greater than 8 m and immediately after each mandatory gate where the road is suitable. Require four supported wheels, a legal road frame, a clear body and camera envelope, no active drop zone and a forward escape path. Label the gate prefix needed to use each point. Precompute candidate center and offset lanes within legal width. At runtime promote a recent anchor only after the racer actually drove through its authorized station and the prefix is committed.

On recovery select the latest valid anchor no farther forward than the last uncontested position. Favor a safe approach to any missed gate. Filter by release, branch, position, earned prefix and forbidden occupancy. Prefer clear center then alternate lanes in stable order. If every choice is blocked by moving racers, choose a legal non-solid reentry pose under timed protection. An obstructed physical road or invalid mesh requires an earlier verified anchor. The initial grid is the final fallback when no gate has been earned.

A recovery request consumes a fresh control edge after 30 consecutive held ticks by default, with an accessible confirmed alternative. Show progress and allow release before commitment. During a valid recovery, stop competitive motion, clear transient tool attacks on the recovering body and suspend gate and pickup collection. Display the tow phase for 120 ongoing race ticks. The race clock continues. Place the kart on the selected pose with zero angular velocity, solved rest support and 4 m/s forward speed where clear, otherwise zero. A pre-start rescue before the first G0 traversal cannot leap over the line.

For 180 ticks after placement suppress kart-to-kart contact and attacks. Disable collection and item use for the first 60 of those ticks. Continue resolving roadway, rails, supported gate crossings and driving after placement. Require 12 consecutive ticks free of kart overlap before restoring mutual solidity. If overlap remains at the deadline, visibly extend only non-solid contact for up to 120 further ticks, then select another safe lawful location if necessary. Do not permit intentional reentry into an overlapping kart to deliver a forced hit.

Recovery never awards progress along the repositioning path. If forced to return behind a previously earned gate, retain earned history and explicitly require a legal retrace before the next gate. Clear any pending arm that depended on an unverified route. A car rescued after crossing Gn can finish only through a genuine forward G0 crossing. A driver rescued behind Gn cannot bypass the intervening authorized route by teleport. Practice offers immediate non-scoring resets separately.
