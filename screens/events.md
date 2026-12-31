---
id: screens.events
domain: screens
depends_on: [screens.race, world.course, racing.ai, progression.garage]
produces: [cup flow and standings, quick race setup, practice tools, time trials, ghost comparison and results]
---
# Racing events and records

The player's immediate goal can be to finish a first lap, claim the Workshop Cup or understand why a practiced line lost time. Give each event an entry surface that states its scoring rules and a result surface that identifies what was actually achieved. Replaying a finish or reviewing a ghost cannot silently create a fresh competitive result.

## Workshop Cup

```text
WORKSHOP CUP                         Circuit         Sam / Pippa
Stage   Course             Length       Result    Points    Action
  1     Lantern Quay        906 m       2nd          9      [View]
  2     Kiln Steps         1064 m       1st         12      [View]
  3     Kiteworks Ridge    1231 m       Next         —      [Prepare]
  4     Tidal Foundry      1128 m       Upcoming     —      [Preview]
----------------------------------------------------------------------
Cup total 21        Two results confirmed        [Full standings]
[Garage]        [Class and rules]       [Continue to Kiteworks Ridge]
```

Show the four official courses in their fixed stage order. Mark completed, unresolved, next and future starts separately. A locked future stage may still offer a course preview or a separate practice route. A practice session never completes the stage. A newly started cup records class, applicable assists, eligible seats, event release and progression expectations. The setup summary explains which changes would require restarting the series.

A stage ends with the current classification and a short route to full cup standings. Commit points once under the accepted race record. During an outstanding classification show the provisional finish and which update is missing. A button to continue must not commit points again when returning from the menu. If the gameplay contract allows proceeding with provisional information, display dependencies accurately. Otherwise offer inspection, refresh and a safe return to the workshop.

Use the cup's points schedule in the visible rules panel.

|Finish|1|2|3|4|5|6|7|8|DNF|
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|Points|12|9|7|5|4|3|2|1|0|

For eight classified finishers the race distributes 43 points. Four complete stages can distribute 172 when all eight finish each stage. An individual winning every stage earns 48. A display calculation that gives every nonfinisher one point because the grid has eight seats is wrong. Read actual classification and point disposition from the event authority. A provisional place can change before the final record is issued. Keep stage-by-stage evidence for every total.

```text
Cup standings                     [Points | Places | By stage]
Rank   Seat and driver     Quay     Kiln      Ridge     Foundry    Sum
  1    P1 Pippa              9       12          —          —      21
  2    P4 Bo                12        7          —          —      19
  3    P2 Tuck               7        9          —          —      16
[Show all eight]        [Scoring]            [Tie resolution details]
```

An accessible horizontal table can become one expandable row per player on narrow screens. A tied total displays the actual additional ranking evidence from the race authority in the documented order. A lower seat number or a shorter displayed final time is not an assumed tiebreak. A cup trophy screen identifies final place, stage points, actual bronze, silver or gold award where earned, newly confirmed gear stamps and any remaining record processing. A trophy and a competitive finish are separate facts from an appearance unlock.

A player leaving between stages sees the recorded checkpoint, next event and available resume policy. A genuine restart warns which unfinished progress would be superseded. If the player exits while a race outcome is being persisted, reopen its accepted status after recovery. An earlier checkpoint cannot be used to repeat an already credited first win. A failed save provides a retry or safe route without inventing another stage.

## Quick race and competitors

Open Quick Race with the selected course, class and permitted grid settings. Show lap count, active tools, enabled assists, eligible record type and human and computer seat counts. The ordinary grid has eight entrants. Offer 1, 3 or 5 laps, tools enabled or disabled and Apprentice, Crew or Foreman opponents. Use three laps in the default configuration. Keep unavailable combinations visible with a reason. A public online event cannot inherit a local computer setting through a saved menu.

A computer profile summary describes the visible driving challenge using the actual [opponent planner](../racing/ai.md). A preview can explain differences in line choice, reaction or use of tools where supported. Do not imply an invisible physical advantage or a predetermined finishing order. On the starting grid distinguish computer-controlled seats by an accessible badge. A control change during a race should be represented according to the accepted control-ownership record.

A rematch starts a fresh event with the chosen eligible settings. Preview changed assistance, course release or opponent eligibility before starting. A new event clears the previous pickups, cooldowns, held tool, pending trick and penalties. The results from the prior event remain attached to its identity. Back from the rematch preview returns to the same result. The player can switch to the corresponding course in Free Practice without compromising the race record.

## Free practice

Use six named drill cards in the workshop practice selector. Brake Box emphasizes where the kart stops. Slalom emphasizes correct passage of successive markers. Charged Exit surfaces drift grade at release. Loft and Land exposes the accepted airborne trick and landing result. Tool Lane teaches inventory, aim and use. Gate Recovery explains a skipped gate and the return to verified progress. Show the actual objective and success conditions supplied by the active drill. Avoid displaying a pass merely because its demonstration animation ended. Keep a one-action route from the drill result back to a clean attempt.

```text
Practice      Kiln Steps      Circuit          [Controls] [Assists]
Goal          Exiting the lower hook          [Change focus]
[Drive]       [Restart run]     [Review last pass]       [Exit]
Optional aids    Surface labels   Input trace   Brake suggestion
Performance      Entry speed   Minimum speed   Exit speed   Split
Current          19.1 m/s      10.4 m/s        16.2 m/s     +0.31 s
Previous         18.0 m/s      11.1 m/s        17.0 m/s     Reference
```

Begin with the actual selected course and one scoring kart. Choose unrestricted driving or a specific learning focus. A focus changes the tutorial and analysis view only. An unsupported shortcut to a section must not simulate a competitive crossing. Use the course's supported restart and recovery actions. The real physics and surfaces remain active when performance teaching overlays are hidden.

The warm-up route explains the launch, steering, brake and reverse, drift arm, release, trick window, recovery and tool controls where available. A card appears before or after the maneuver so that the player can read without losing sight of the road. Show the active control binding and a way to repeat. A skipped lesson does not award a completed driving objective. A first successful drift can identify the accepted grade and show exactly when the release happened.

Use the authored [course details](../tracks/cup.md) for optional inspection prompts. The examples below are suggested observation tasks and do not require changes to event scoring.

|Location|Prompt|Useful evidence|
|---|---|---|
|Lantern Quay|Compare a clean approach and a later apex near the dry dock|Gate validity, contact history, exit speed and time at the next marker|
|Kiln Steps|Try braking earlier before the hook on the return through the cutting|Entry, minimum and exit speed, steering and time to resume acceleration|
|Kiteworks Ridge|Identify the sharp left at the highest section before committing to the turn|Sight of directional board, braking point, legal route and exit line|
|Tidal Foundry|Follow the permitted road past visually close structures and return to the timing line|Gate order, route evidence, warning state and elapsed time|

A practice inspection can present speed against elapsed time, speed against distance and a simple summary of actual maneuver outcomes. Label the coordinate basis. An elapsed-time trace can continue while a kart is stopped, while a distance trace can show several observations at one location. Do not assign impossible negative section times when the player reversed or left the course. If an analysis requires a continuous valid section, mark an interrupted traversal as incomplete.

A reset creates a fresh attempt. A recent trace may remain as an explicitly chosen reference. Clear the active timer, automatic tutorial prompts and comparison alignment from the previous attempt. Preserve selected display preferences when eligible. A crash followed by a restart cannot leave the old recording playing over a genuinely new run unless the ghost or comparison was deliberately selected.

## Time trial

```text
Time trial        Kiteworks Ridge            Class Circuit
Reference         Personal best              Compatible
Ghost             [Shown] [Hide] [Change reference]
Comparison        Current class / Effective assists     [Inspect]
Best eligible     03:18.470       Recorded under current course
Rules             One kart       No workshop tools
[Back]               [Practice]                     [Start trial]
```

A first-time user sees No eligible record with a clear path to start. Do not populate the comparison field with an invented champion. If the selected ghost is unavailable or incompatible, show its name where allowed, reason and alternatives. A displayed historical record and a valid comparison file are distinct. A missing ghost does not prevent an independent eligible run.

During the trial replace the grid place and tool slot with total time, lap or sector, reference delta and validity. A ghost is an observational overlay. It cannot block a route, move the player, trigger an item, consume a slot or create a multiplayer marker. A quickly approaching ghost must remain visually distinguishable from real traffic. Offer reduced contrast, line-only where supported, marker-only or hidden display without changing physical results.

At a shared progress marker derive the comparison as current crossing time minus reference crossing time under the same admitted basis. For a reference of 42.650 s and a current crossing at 42.470 s, show −0.180 s and Ahead. For a current 42.830 s show +0.180 s and Behind. A reference unavailable at that marker shows No split. Do not substitute an estimated arrival or a value from another route. A zero when rounded can be a near tie. Official comparison uses the authority's unrounded ordering.

A record-ineligibility event displays reason, effect and next actions. An invalid run may continue for practice if allowed. Restart creates a new generation. A changed driving-assist profile may require a new comparison category or a new run. An interface-only change such as enlarging warning text should preserve eligibility under the current rules. Reentering a trial after a pause, disconnect or restore must reflect the actual event policy. Do not claim validity from the absence of an obvious penalty.

## Result contract

```text
FINISH     Lantern Quay       Circuit        Race 1 of 4
P1 Pippa     2nd                 02:49.103       +9 cup points
[Order] [Lap times] [Events] [Progress] [Replay]
Rank  Driver      Finish       Behind leader    Status
 1    Bo          02:48.414          —          Confirmed
 2    Pippa       02:49.103       +0.689        Confirmed
 3    Tuck        02:50.002       +1.588        Confirmed
[Full field]                 [Next course]         [Main workshop]
```

Show the mode, stage where applicable, course, class, player, accepted place, result status and next action before any optional animated sequence. A skip input dismisses celebration but cannot skip saving a result or change the next screen's selected action. For shared seats, keep every local driver's result easy to find. A player selecting Inspect sees their corresponding lap and event record without changing another person's progress.

The full order distinguishes finishers, pending, withdrawn, disconnected and not-finished records according to actual authority. Elapsed time derives from the launch and accepted finish under the published timing model. Present penalties, adjustments or cut debt only where the authority applied them. A raw crossing, corrected time and final rank can be different. Include an explanation for a close finish whose rounded times match. A declared draw or tie uses the official result. A missing time is never displayed as an unbeatable zero.

Gear stamp details show prior balance, newly credited condition, prior achievement, pending check and current available appearances. A completed race can have no new stamps because the associated achievement was already earned. Link directly to [garage progress](garage.md) without automatically equipping a new selection. A record update and an appearance grant can be acknowledged at different times. Reopening the result after restart must use the same receipts.

## Ghost and run inspection

Where supported, inspect by lap, legal progress marker or exact replay time. The full course overview shows recorded route, valid segment boundaries and selected comparison. A graph can align by common distance or elapsed time, with interpolation and excluded portions labeled. A table gives exact crossing observations and supports keyboard selection. A replay can switch between original, overhead and chase views under the camera rules. A paused view identifies the selected recorded tick. A missing playback component reports a summary-only outcome.

A time comparison can highlight where a gain was made and lost. For example a driver 0.18 seconds ahead at the first marker and 0.12 behind at the second lost 0.30 seconds relative to the reference on that interval. The screen can suggest inspecting that interval. It cannot infer a particular control mistake without the relevant observations. A quicker entry followed by lower exit speed may correlate with a slower split. Show measured controls and route state alongside the comparison.

At replay completion offer another look, return to the result, compatible practice or an explicitly new event. No playback action can dispatch a second official finish, apply a live tool or change the recorded entrant controls. Loading a ghost with mismatched course or vehicle release needs a compatible reader and admitted record policy. Otherwise retain the historical result and an invitation to set a fresh compatible time.

## Human checks

Start one cup, lose connection to optional services after the second stage and inspect the current checkpoint. Resume under the same class, complete the four races and verify each point total against the visible finishing order. Reopen the same result and check progress before and after. Try another class in practice and return to the existing records. The earlier compatible best must not be silently reused under a different performance profile.

Drive a trial with no prior record. Repeat using a valid ghost, then hide it during the second lap. Evaluate one ahead and one behind split and attempt a skipped gate. The user must understand current eligibility without interpreting a color. Inspect the wrong-way or recovery evidence, restart and finish a clean run. Remove the corresponding playback file and verify that a remaining valid result is accurately described even when no ghost can be shown.

## Timing evidence and tie explanations

Keep a consistent minutes, two-digit seconds and three-digit milliseconds format for official totals. At 120 Hz the crossing service expresses progress in millionths of a tick. For an integer duration in those units display elapsed milliseconds by dividing by 120000 and dropping the remainder. Sort the original units. An expanded inspection can show the exact margin in crossing units when a visible millisecond cannot express it. Update a spoken stopwatch at chosen landmarks. Avoid a stream of announcements on each change of a millisecond digit.

```text
Time trial      Lantern Quay       Workshop      Three laps
Launch to timing line                            00:00.650
First complete circuit                           00:44.975
Second complete circuit                          00:44.900
Third complete circuit                           00:44.600
Total from launch                                02:15.125
[View first crossing]       [Compare]           [Return]
```

In this fixture the first circuit ends at elapsed 45.625 seconds. The approach is counted exactly once in the total. Show the standing-start interval and the complete first circuit under clear separate headings. Compute totals from official crossing differences, even where adding the displayed parts would produce a different last digit.

For a shared finish, compare crossing units first. An exact tie opens the preceding mandatory gate comparison, working backward within the lap to the first difference. If all entries match, show the starting grid order that decided the place. The explanation must remain reachable after a celebration is skipped. It identifies a finish decision separately from an aggregate cup placing.

A cup comparison can show a driver placing 1, 2, 3 and 4 over four stages beside a rival placing 2, 1, 4 and 3. Each has 33 points. Counts at each place from first through eighth are equal. Highlight the last leg, where the second driver took third and the first took fourth. The second driver wins this comparison. If needed continue backward through earlier legs and finally use original cup grid order. Inspecting the table by stage or sorting a column cannot change this official order.

In ordinary mixed racing, when the first finisher arrives at elapsed 11:40, show twenty seconds remaining for the field. The absolute twelve-minute limit takes precedence over the usual additional 45 seconds. An eligible crossing exactly at the deadline counts. Wait for the accepted final crossing set before replacing a driver's running time with DNF and verified progress. A solo trial ends on the player's own accepted finish.
