---
id: verification.acceptance
domain: verification
depends_on: [verification.dynamics, screens.social, presentation.motion, presentation.camera]
produces: [headless acceptance, complete races, human checks, release evidence]
---

# Acceptance of Switchyard Rally

The finished game must permit someone to drive every published road, steer through an actual three-dimensional turn, race an opponent, finish a cup, save a result and return to play. A camera flythrough, recorded input movie, decorative menu or scripted podium cannot stand in for a playable result. Use the same simulation and command ports as the delivered game. Run both controlled component tests and integrated sessions. Keep every scenario isolated from production profiles and real external communications unless separately authorized.

## Required laboratory

Provide a controlled monotonic clock, authoritative event host, two independent connected client instances, four local seat bindings, permitted controller and keyboard adapters, a replay reader, isolated local profile storage, an observable simulated network with delay and loss controls, and a headless results reader. Keep the numeric reference calculations independent from the implementation. A renderer is required for visual acceptance but cannot be needed to advance headless physics.

Load all four Workshop Cup course releases and all eight mechanic identities. Record actual loaded collision feature counts, socket counts, gate identities and physical lengths. Require positive nonempty geometry, complete controls, actual independent wheel hits, at least one eligible movement on each course and a trace covering full lap transitions. A missing course, disabled physics branch, zero-trace input or absent player model is a failed required fixture. Test-only substitutes cannot be shipped as complete content.

Use a positive control before each failure case. Demonstrate a valid lap before testing a missed gate, a successful tool claim before testing an occupied pocket, and an accepted synchronized record before testing duplicate suppression. Test both action and inaction. A game that always refuses a boost cannot pass by avoiding illegal boosts.

## Determinism and controls

Run an identical canonical command stream at steady 30, 60, 90, 120 and 144 Hz presentation cadences and a deterministic irregular display schedule. Include a rendering stall long enough to trigger the bounded catch-up policy. For every schedule compare accepted simulation ticks, wheel and body states at checkpoints, gate history, tool streams, actual finish units, position order and earned result keys. Require equal discrete events under the same numeric release. Compare time accounting using integer elapsed durations summing to the same reference length.

Deliver a short press and release between sampled simulation boundaries. Confirm one activation, then an unheld state. Hold activation across a replay checkpoint and reconstruct without an extra edge. Run digital steering from neutral to one side and back. Measure the entire 18-tick ramp and 12-tick return. Test opposite digital buttons, simultaneous brake and throttle, calibrated dead zones, controller reassignment and pause entry. A user mapping a new confirmation button cannot remove every escape route from a dialog.

Repeat the countdown with effective throttle presses 25 ticks before launch, 24 ticks before launch and on the final eligible tick. Test an earlier held throttle and a released earlier press. Confirm the published launch result, absence of forward displacement before launch and successful ordinary acceleration after an early start. Seat assignment and countdown graphics must agree with the actual grid.

## Geometry and driving

Execute [course qualification](../tracks/validation.md) and [vehicle reference fixtures](dynamics.md). Independently evaluate cubic extrema, support planes, sampled arc distances, signed lateral coordinates and bank directions. Cross every material boundary in both directions. Keep a support point exactly at a seam, then cross at very low speed. A visual plank change cannot launch a kart. A bridge overhead cannot become the supporting road for a kart below it.

Drive every class over the highest crest and the tightest bend. Save the trace of grounded wheel count, suspension travel, chassis angular rates, available grip, forward speed, braking and target choice. A genuine loss of support must allow free motion and return through measured contact. A landing cannot snap through the road or orient the kart to the next gate by fiat. A kart scraping a curved rail should retain plausible tangential motion and be able to steer away.

Run a pair of head-on and offset collisions, a low-speed pileup, a three-kart pinch and a high-speed approach to a thin rail. Check conservation under the isolated passive assumptions and inspect bounded handling in the complete game. Permute object creation order while preserving stable IDs. No player should gain a different impulse because they rendered first. Record impact budget saturation and reject a published route that repeatedly reaches the safety fallback under ordinary race conditions.

## Slide and flight boundaries

Set up a controlled legal bend and measure confirmed qualifying slide ticks through the ordinary controller. At 59,60,149,150,269 and 270 ticks, release and require powered intervals of 0,48,48,84,84 and 132 ticks respectively. Check expiration at exactly the exclusive endpoint. Begin an overlapping Coil Jet and a shorter trick boost. Verify the active multiplier is the maximum and each source retains its original lifetime. Confirm braking remains possible.

Try drift while reversing, below entry speed, on unsupported wheels, while recovering and during cooldown. Reject each under its actual cause. Enter with positive steer and hold countersteer across the bend. Require the locked side and an opening line rather than an instant sign flip. Test a sustained rail grind, a brief unloaded interval and a prolonged loss of support. Charge cannot increase under a disallowed condition. A disabling hit cannot grant a release reward.

Start a voluntary hop on a clear straight at a supported speed and trigger at airborne ages 3,4,18 and 19. Accept only ages in the declared window. Test one press carried from before takeoff, a second press in the same flight, an invalid landing, first-wheel contact followed by stable support and repeated suspension bounce. A valid landing grants one 30-tick interval. An animation can be disabled or reduced without changing any mechanical outcome.

## Workshop tools

For every award row enumerate all 100 possible selection values and compare the counts with the table. Repeat after changing only decorative settings or an unrelated competitor's random draw history. A given seat's draw sequence must be unchanged. For an equal-time pickup contact by two eligible seats, accept the declared stable winner, consume one generation and advance only its draw stream. Vary the first seat's eligibility and allow the next legal claim. A parked kart cannot recollect by waiting inside a socket.

Test a control press before the 36-tick reveal, a fresh press at reveal, two presses inside one cooldown and a request lacking a valid target. The last case keeps its held item. Check the socket at 479 and 480 ticks after consumption. One restored lane cannot re-enable a consumed neighboring lane. A tool-free trial has no hidden sensors, effects, targets or AI incentives.

Test each item in a successful and failed activation path. Direct the rivet at a wall and verify the reflected normal, retained speed, second reflection and retirement. A gum patch requires support and an appropriate vertical overlap. A high enough jump clears it. A fan behind a rival on the same road cannot target a physically nearby racer on another deck. A kite gives the correct warning before pursuit, does not reassign after retirement and cannot hit an incompatible branch.

Send two same-time attacks against a deployed bell, then a third during the resulting immunity. The first eligible contact consumes the bell. The second can apply the permitted hit and the third cannot add an additional disabling impulse. Repeat at the shield expiration boundary. Save a replay at that boundary and confirm event order is preserved.

## Gate and result scenarios

Use Lantern Quay with six gates including G0. At initialization require k=0 and zero complete laps. A start crossing produces k=1. The first return after G1 through G5 produces k=7 and one complete lap. Three completed laps require k=19. At each gate attempt a reverse pass, jitter across the beam, an out-of-order crossing, a point above the opening and a rescue relocating beyond the plane. None can append the missing legally expected witness.

Start just before an expected gate, cross the gate with a valid directed trajectory in the same tick as a pickup, and cross the finish in a separate fixture coincident with an attack. Verify ordering under the declared interaction priority. A racer whose terminal crossing occurs at the inclusive deadline is classified before timeout. One whose first valid crossing is later receives DNF and no invented finish time. A racer reaching the same displayed millisecond may still occupy a different place by exact units.

Run the complete four-leg cup. Verify points from classified finishers sum to 43 for each all-finish race. Reapply the second result and confirm no duplicate points. Create the declared 33-point tie with equal count vectors and require recent-leg precedence. Retire one entrant and inspect the zero-point result. Save after leg two, close, resume and compare future grids with the uninterrupted event. A canceled final leg cannot create a trophy.

## AI qualification

Execute all four courses in every speed class at every computer difficulty, with at least three distinct known seeds and full eight-seat fields. Include an additional clean-air lap per course and class. Measure valid gates, finish rate, contact distributions, recovery frequency, selected lanes, first braking station at the tightest turn, count of tactical tool uses and any invalid branch proposals. The 4×3×3×3 full-event matrix contains 108 required race scenarios before optional stress cases.

Require each course and class to be finishable under ordinary inputs. No clean-air reference controller may miss a required gate or require scripted repositioning to complete the race. Investigate recurring failures at the same corner even if the winner finishes. Compare held-out player-like traces and intentional slow driving to verify opponents do not acquire unexplained speed or suppress their own progress. Each AI tool use must pass the same authority checks as a human use.

## Session and persistence

Run two-client sessions with ordered delivery, packet duplication, reordered snapshots, intermittent missing commands and a complete gap long enough for substitute control. Restore from a baseline while holding drift. Check drift charge, action edges, visible warnings and provisional correction. Deliver a stale packet after reconnect with the old seat generation. Verify rejection and no lost controls on the current seat. Simulate an organizer leaving and the authority becoming unavailable as distinct incidents.

Check a predicted finish corrected from first to second. An unconfirmed result cannot grant a personal victory. Drop the successful acknowledgment after a profile commit, restart the client and request the same result. Require one receipt. Submit two offline achievement sets with a common key and distinct new keys. Confirm set union. A guest sharing the same controller cannot receive another person's awards. A substitute-completed result stays outside eligible personal progression.

Record a trial, scrub to boundaries before and after a gate, change camera and replay from a checkpoint halfway through a drift. A ghost must never appear in collision candidates or alter another racer's tool stream. A replay under a new incompatible gameplay release shows the permitted historical view or an incompatibility explanation. It cannot manufacture a valid new best time.

## Human checks

- A first-time player starts a race without account creation, identifies the next turn, recovers from driving backwards and finishes a full lap.
- Two local players choose the same mechanic, distinguish their markers, reassign one disconnected controller and resume without trading profiles.
- Four people drive simultaneously with all essential HUD elements visible. Each player can identify their own warning, place and held tool.
- A driver using remapped digital controls and reduced motion can build and release a slide, deploy a defensive tool and leave the results screen.
- A player compares a previous clean lap with a ghost, identifies an incompatible reference and hides the ghost without changing the timed result.
- A connected player observes a correction, disconnect, rejoin and result status without gaining a second seat or losing the ability to return home.

Inspect actual three-dimensional chassis and wheel motion, model proportions, supported surface contact, bank and elevation, screen occlusion, readable silhouettes and independent chase cameras. Verify original art provenance and the absence of unapproved game assets or musical material. Every required tab, interaction, unavailable state and recovery path in [screen navigation](../screens/home.md) must work on the declared targets.

## Release proof and failure review

Keep event IDs, releases, device profiles, command streams, seeds, observations, expected and actual results, performance captures, independent oracles and known uncertainties. Capture the shortest reproducible failure and the first mismatching step. Introduce mutations that skip a gate, issue an extra pickup, reuse a stale control, advance under pause, alter a profile owner, double an award or remove a contact guard. Every mutation must be detected by its intended verification path.

A successful release requires the real playable installation, supported input hardware, actual supported service paths and packaged assets. Automated scenario definitions alone do not constitute execution. Report completed checks, proofs, unverified targets, unsupported modes and remaining issues separately. A developer fixture, a prerecorded demonstration and a sample network transcript cannot substitute for ordinary play.
