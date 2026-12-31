---
id: racing.rules
domain: racing
depends_on: [racing.route, racing.items]
produces: [race modes, launch, timing, results and tie handling]
---

# From grid to classification

A race is a sequence of verified active-driving intervals. Its result must remain identical under replay, a change of camera, a split-screen layout change and a delayed results animation. The service can accept a verified result while presentation is unavailable. A local replay browser cannot award additional points by reopening a finish.

## Event setup

Workshop Cup uses Lantern Quay, Kiln Steps, Kiteworks Ridge and Tidal Foundry in that order. A standard cup has eight entrants, three laps per race and all six tools. Choose one speed class at entry. Quick race offers a course, class, supported entrant count, computer difficulty, lap setting among 1,3,5 and tools enabled or disabled. Published standard comparisons use eight entrants and three laps. A custom option is visibly labeled and must not enter an incompatible record board.

Solo practice uses an open-ended session, course selection, optional driving line, checkpoint restart, ghost display where compatible and workshop drills. Ordinary time trial has a solo standing start, three laps, no tools, no physical opponents and no live practice resets. Store approach duration, complete lap durations, sector times and total. A restarted time trial begins a new attempt ID and retains the previous verified best. A ghost can demonstrate an earlier run but cannot influence time, collisions or pickups.

Local split-screen supports two to four people, with remaining ordinary grid positions filled by AI. Private online rooms allow a host to choose permitted race settings. Matched online standard races lock a published rule release. Local profiles and guests must be identified before staging. The launch build separates local multiplayer and online enrollment. A reserved player slot cannot be reused because a local controller is temporarily silent.

## Grid order and countdown

For a first cup or ordinary quick race create the eligible roster and shuffle it with the event's separate grid stream. Use the descending index swap algorithm. For i from n−1 through one draw j uniformly in [0,i] and swap entries i,j. Carry the resulting seat-to-grid map as authoritative evidence. For later cup races use the previous classification order with the earlier finishers closer to the front. Place unclassified entrants at the back ordered by their last verified progress then stable seat.

Time trials always use the same designated first grid pose for the chosen release. Practice can use a separate nominated start. Grid corrections during staging require revalidation and visible reconfirmation before launch. A controller appearing after countdown cannot silently enter another player's seat. A spectator joining mid-race receives no scoring slot.

The authority sets a launch boundary and displays three one-second signals ending at that boundary. Use a 360-tick countdown. Physics poses are fixed and tool interaction disabled. Evaluate launch input under the maneuver contract. At the launch boundary driving begins simultaneously for all slots. A late display does not shift the authority clock. Supply visual and nonvisual cues with the same underlying timing. No music timing determines launch.

## Official clock

For an event with launch tick t₀ define within-step crossing units p=(t−t₀)×1000000+q where q is the normalized millionth fraction of the driven segment's tick. If q=1000000 normalize to the next tick with fraction zero. Convert to seconds by dividing by 120000000. Compare integer p before formatting. A displayed millisecond is the floor of p/120000. Use a consistent minutes, seconds and three-digit fraction display with additional precision available on close finishes. Do not sum rounded individual sectors to obtain official elapsed time.

A racer crosses the launch beam at 0.650 seconds and completes their first full circuit at elapsed 45.625. The first complete lap duration is 44.975 seconds and approach duration 0.650. A final completion at 135.125 seconds is the official total from launch. Display any standing-start split distinctly. An event record must indicate whether a board compares total run or flying lap. A lap invalidated by a recovery can still count for a casual race while remaining ineligible for a clean-lap record.

Each crossing stores the exact previous reference. A split difference compares the same course release, gate, class and compatible start mode. A missing reference gives no delta. Using a different lap's previous gate or an obsolete route revision must not silently create a new personal best. A late correction to accepted crossing evidence updates provisional results and identifies the affected comparison.

## Order and close finishes

Classified finishers sort by exact crossing units ascending. For equal units compare previous mandatory gate crossing units ascending, then preceding gates in reverse order through the current lap, then stable starting grid ordinal. Preserve a visible photo-finish explanation when displayed times coincide. Do not adjust a recorded time to conceal a tie. An actor already finished cannot lose its place because a later tool would otherwise make it slower.

Unfinished active entrants sort by decreasing verified unwrapped progress. At equal measured station prefer the greater verified gate prefix, earlier acceptance of that prefix, then stable starting position. A temporarily recovering racer retains only the last verified recovery position. A player moving backwards can drop in order. A player with an unproven route remains capped behind the next unearned gate. Provisional order must be rebuilt from the same state for all viewers.

When the first entrant finishes, allow the others a further 45 seconds by default in a standard mixed race. A solo time trial ends on its own finish. A private or local extension requires a preset rule and a visible countdown. Apply an absolute ordinary race limit of 12 minutes from launch, with a separately declared practice behavior. If the first finisher arrives inside the final 45 seconds, the earlier absolute limit governs. Evaluate valid motion through the time boundary and do not accept a later fraction.

An entrant crossing at the exact inclusive finish deadline receives credit when the verified trajectory reaches the beam by that instant. If a deadline and timeout transition share a boundary, reduce the preceding interval's terminal crossings before applying timeout. An entrant who does not finish receives DNF with last verified progress and no fabricated finish time. A voluntary retirement and a technical removal have separate reason codes. A race-wide authoritative abort creates no ordinary completion reward.

## Cup scoring

Allocate 12,9,7,5,4,3,2,1 points respectively to classified finishers in positions one through eight. DNF and withdrawn positions earn zero. Eight classified karts award 43 total points. A participant winning all four earns 48. Add each accepted race once by cup ID and leg ordinal. A duplicated final result, local reload or reconnection cannot increase the total.

Order the cup by descending points, greater first-place count, then greater second-place count and so on through eighth place. Break remaining ties by better classification in the most recent leg, then earlier legs in reverse order, then original cup grid position. Place each DNF below classified finishers when comparing a leg. A final cup award requires participation through the accepted cup rules. Award gold to first, silver to second and bronze to third. Preserve a complete classification for everyone else.

For finishes 1,3,2,4 a driver earns 12+7+9+5=33. Another with 2,2,2,4 earns 32. These are individual example sequences and need not coexist on one grid. If one racer has 1,2,3,4 and another 2,1,4,3, both earn 33 and share the same count vector. The second wins the tie on the final leg. Keep every leg and tie-break explanation visible.

## Handoff

After a verified finish, hand the physical body to a noninteractive presentation cruise or hide it safely beyond the finish camera. Preserve finish evidence and prevent late impulses, collection or route changes. Continue live spectating and permit results access when appropriate. The results screen distinguishes provisional, confirmed, interrupted and incompatible records. Only an approved result can drive permanent progression.

A local cup can suspend between legs with its exact release, roster, class, points, accepted result references and next grid. Resume the next unstarted leg. In a live event a restart requires the relevant session decision and a new run identity. No local menu can rewind shared competition. If a result commit fails, retain the final event evidence, show the pending save and offer a safe retry. Replaying the race to recover an already earned result must not be necessary.
