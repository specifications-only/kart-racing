---
id: operations.delivery
domain: operations
depends_on: [progression.practice, progression.records]
produces: [installation, release and asset validation, persistence, runtime budgets]
---

# Shipping and operating the rally

A complete local installation can host a race, practice, keep a profile and replay a compatible saved run without online services. The online release adds matchmaking, trusted results, sharing and account synchronization only when those services are available and approved. A single offline driver must never be asked to provide service credentials before turning a wheel. An unavailable online mode returns to the same selected course and local settings where possible.

## Release manifest

A game release identifies its gameplay contract, numeric profile, command schema, handling values, supported course versions, tool tables, AI policies, scoring release, profile migrations, replay readers and platform support. A content package includes stable asset IDs, original or licensed provenance, coordinate conversion, bounds, pivots, material roles, accessibility labels, effect classifications, detail levels, collision linkage and fallback behavior. A device-specific rendition is a projection of this release.

Validate dependencies before activating a package. A course needs its entire physical mesh, route hierarchy, grid, gates, surface definitions, recovery placements, item slots, required landmark cues and compatible presentation. A driver needs an approved rig or supported original fallback, safe visibility and the common competition envelope. The formal course revision must change whenever collision, timing, route legality, supported speed or tool placement changes. A new environment palette can share a gameplay revision only if it preserves required information and does not change physical results.

Install into a separate staging generation. Validate asset dimensions, bounded decoding, references, supported schema, positions and all compulsory cues. Keep the current working generation until the replacement is complete. A failed download or missing material keeps the accepted release playable. A new player without any compatible complete release sees repair, retry and diagnostics. Never assemble a race from an old intersection mesh and a new checkpoint file.

An update may be offered while a player is in the garage. Do not replace gameplay data during a current race, replay or saved checkpoint restore. An active room pins the common release for everyone. A later incompatible build joins a different room or installs compatible content before entry. An interrupted update can discard staging bytes under safe storage rules while preserving earned profile facts.

## Runtime budgets

The reference target is a 120 Hz authoritative simulation and a 60 Hz presentation on a declared baseline device with eight active karts. Reduced visual cadence can be supported on additional devices while preserving the same simulation. The four-seat split-screen target must be declared and tested separately. Provide a performance capture for each course at the busiest grid, longest sightline, dense tool interaction and supported maximum viewport count.

At 60 visual frames per second there are about 16.67 ms per frame and normally two physics ticks. An initial target allocates at most 3 ms for each complete eight-kart step at the baseline's 95th percentile, leaving about 10.67 ms per ordinary presentation interval for other work if serialized. A 120 Hz target has 8.33 ms per frame. Actual motion-to-display latency includes deployment-specific scheduling and display buffering. Record it independently. Rendering and simulation may overlap where dependency rules allow.

|Signal|Measure|Action under pressure|
|---|---|---|
|Simulation duration|Median, 95th, 99th and worst tick over a full event|Inspect contact, AI and route query work before changing permissible concurrency|
|Presentation duration|Delivered intervals per viewport layout and device|Adjust permitted visual settings and report visible interruptions|
|Backlog|Whole ticks waiting and oldest input age|Drop optional draws and recover the timeline|
|World complexity|Active contacts, query candidates, field objects and AI branches|Check bounds, failed retirement and dense-case behavior|
|Memory|Resident assets, transient buffers, history windows, peak staging and replay size|Evict reproducible optional data before essential in-flight state|
|Network|Accepted command coverage, latency, variation, loss and correction magnitude|Adjust approved presentation delay and advise the player|
|Persistence|Save latency, available capacity and unsaved result count|Preserve accepted evidence and surface an actionable storage task|

Degrade optional distant decoration, shadow detail, extra reflections, decorative particle density and internal render scale in a published order. Preserve course silhouettes, landing and edge cues, active tool warnings, gate markers, text legibility and every player's viewpoint. A visual fallback cannot change the wheel solver or give opponents lower reaction frequency. A low memory device can request a smaller compatible content rendition. Never replace actual three-dimensional driving with a prerecorded animation or a flat projected shortcut.

Avoid per-tick unbounded collection growth. Slot arrays, active tools, contact caches, pending decisions and replay staging have explicit maximum capacities with visible failure handling. A result or credit cannot be discarded by an exhausted visual effect pool. A vehicle telemetry overlay must be optional and shall not alter the order of force evaluation. Test profiling enabled and disabled against the same command transcript.

## Suspension and crash recovery

At local pause retain the last complete accepted state, controller map, compatible profile references and next action. A resumption can include a short stationary count-in before accepting new controls. A competitive run with an interruption carries its eligibility disposition explicitly. If the application closes while a race is in progress, a supported offline restore must bind the exact original release and save boundary. Otherwise offer the latest committed cup boundary or a new event without inventing an unfinished result.

Use a staged save with source revision, complete record, validation, durable commit and active pointer. A failed write before pointer movement leaves the preceding accepted version. After an uncertain acknowledgment, inspect the current saved event receipt before writing a replacement. A second attempt at the same event cannot earn additional gear stamps or create a second trophy. A profile conflict requires a visible reconciliation of supported event keys, compatible best records and settings. Do not ask a user to choose which earned result to destroy to resolve an unrelated color setting.

Preserve the authority's original race evidence when network publication fails after a local finish display. Reconnect and retrieve by event reference. An unauthenticated local snapshot cannot replace the online authoritative result. If the online authority cannot supply a conclusion, present an unresolved case or an approved cancellation. A lost local picture cannot erase a verified result stored by the service.

## Services

|Task|Trigger and normal cadence|Failure owner|
|---|---|---|
|Compatibility refresh|Entry to online play, room change or published release event|Match service returns a specific update requirement|
|Input and snapshot processing|Per fixed network schedule while connected|Session authority handles fallback or resynchronization|
|Reconnect observation|Active session gaps and explicit return|Session service reports the remaining opportunity and actual seat status|
|Result submission|Accepted classification, then bounded retry at 10 s, 60 s and 5 min while permitted|Result service keeps a pending evidence reference|
|Profile merge|Sign-in, return to menu, explicit sync or accepted result|Profile service preserves both sides pending decision|
|Replay cleanup|After a successful save and when storage falls below configured reserve|Local storage manager removes only approved disposable data|
|Safety and support|Authorized report or operator action|Configured support service retains the minimum required evidence|

Do not synchronize a private profile or share a ghost solely because connectivity returned. Evaluate current settings, platform permissions and the original action. A changed grant invalidates queued publication. A service disabled for a platform must display a compatible local path, never simulated players or made-up global results.

## Diagnostics and privacy

Diagnostic state captures should include event release, tick, course and span, anonymized slot, current controlling mode, active inputs, contact witnesses, recent state corrections and machine timing. A support operator can request a bounded redacted trace under consent. Avoid sending private account names, controller identifiers and raw diagnostic files beyond authorized support needs. An optional performance report must distinguish device, viewport count, sampling duration and missing data.

Collect the minimum service facts required to run a session, protect participants and verify competitive results. Apply approved retention separately to local saves, online results, public ghosts, abuse reports and diagnostic traces. An account removal request must explain which data is local, which is synchronized and which is held under an active support obligation. A new device sign-in cannot silently republish a previously withdrawn ghost.

## Release and rollback

Run all ordinary local modes through packaged content and real controls, then qualified online sessions through the actual approved service environment. Review a clean installation, update from the previous supported release, offline launch, profile conflict, device loss and failed transfer. Validate storage behavior on the smallest supported device. Include a release owner, evidence location, support contact and rollback plan.

A rollback must describe compatibility with profiles and events created under the newer release. Preserve newly earned achievements and unsupported replay files for later recovery. A previous build that cannot understand a new competitive record must not replace it with an empty best time. If a course bug affects competitive integrity, restrict the affected board and publish a corrected gameplay release with separate comparisons. Do not silently rewrite past races using corrected geometry.
