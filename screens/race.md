---
id: screens.race
domain: screens
depends_on: [screens.garage, racing.rules, racing.items, racing.vehicle]
produces: [race HUD, maneuver feedback, navigation, warnings, pause and recovery]
---
# The racing view

Design this screen first. A player banking into a turn at speed must read the road, recognize their own kart, judge whether a slide is ready to release and react to a tool warning without losing the exit. A second player in a shared-screen event must receive the same essential information in a fraction of the display. The controls and indicators refer to [actual vehicle state](../racing/vehicle.md) and the race decisions. No visible meter grants a physical effect on its own.

## First playable composition

```text
+------------------------------------------------------------------------+
| 3 / 8    P1  Pippa              LAP 2 / 3                     01:18.274 |
| Gap ahead  +0.42              Lantern Quay                 Last 00:55.100|
|                                                                        |
|                       [Road horizon and next bend]                     |
|                                                                        |
|     [2 Tuck]                              [1 Bo]                       |
|                                                                        |
|               Next turn right                       [Incoming kite]   |
|                                                                        |
| [Route map]                [Driver and kart]          [LB Patch Bell]   |
|   P1  >                    >> Slide II                Ready            |
|                           [I====II==---III]               72 km/h       |
+------------------------------------------------------------------------+
```

The center belongs to the 3D race. Keep the upcoming drivable corridor visible above the kart and preserve a peripheral read of barriers and traffic. Reserve corners for persistent information. Place the held-tool identity and direction near one edge, the route overview on the other and a compact maneuver indicator near the kart. Names, instructional labels and celebratory overlays yield before urgent warnings. A player may switch the sides of the map and tool cluster without changing the direction of world cues.

The position fraction is current classified place over the actual admitted grid. An update from 3/8 to 2/8 reflects a race-state change. Do not change it because a rival crossed the display center, a camera switched or a nearby kart disappeared behind a barrier. A loading, disconnected or provisional classification uses an explicit marker. Show a time gap only when the race service supplies comparable progress evidence. Label whether the value is a deficit to the next competitor or a lead over the following one. A missing comparison cannot become 0.00.

The top center shows the current valid lap and required count. Crossing a painted line without the required gate sequence cannot advance it. A wrong-way or route-cut condition may replace ordinary contextual text, with the lap visible beside it. A named course reminder is useful near the start and during pause. During sustained racing it can contract to the next permitted directional cue. The current session timer belongs to this race. The cup's cumulative points belong in a separate result or pause surface.

## Readable zones

Use a per-viewport layout for single, two-, three- and four-player arrangements. Compute the usable rectangle after platform safe insets, any view borders and configured scale. Measure text with the selected language and actual type size. Size the top and bottom bands from required content. Keep a clear central corridor between them. If an extended name collides with position and lap, shorten the name first, then use the player marker alone. Do not shrink essential text below the supported minimum to keep an optional title.

|Priority|Information|Fallback on a crowded viewport|
|---|---|---|
|Immediate control|Current seat, start signal, recovery state and blocked input|Stable high-contrast marker, explicit short instruction|
|Immediate danger|Wrong direction, missed required route, incoming tool and disabling effect|One urgent primary callout plus distinct edge indicators|
|Decision|Held tool and allowed direction, drift grade, available trick and active boost|Icon, count marks and control glyph near the kart or edge|
|Continuous progress|Place, lap, speed and eligible time|Condensed numbers and units at fixed positions|
|Context|Names, gaps, personal targets, sector data and hints|Show only when meaningful and unobstructed|
|Transient interest|Cosmetic progress and nonessential celebration|Defer to results|

Resolve a label collision against the projected kart, upcoming road, active warning regions and readable boundaries. Try alternate anchor offsets in a fixed order and avoid rapid alternation by retaining an acceptable prior placement. If an opponent label cannot fit, keep its small stable marker or suppress the secondary text. Do not move a warning across two adjacent players' viewports. A compact HUD should use a dedicated arrangement with fewer details.

## Starting grid and launch

```text
P1   Pippa       Lantern Quay      Workshop      3 laps
Starting place 3       8 drivers       Tools enabled
                [3]  [2]  [1]  [GO]
             Wait for the final throttle window
Controls [RT Accelerate] [LT Brake] [RB Drift] [LB Tool]
```

Orient the player to the assigned starting place, direction of travel, mechanic, course, class and event rules. Keep the local seat marker distinguishable across identical or similar remote silhouettes. A late resource or client readiness delay shows Waiting for start with actual status. The countdown follows the accepted event clock. A stalled frame cannot extend the launch window or cause an early start. On late attachment resolve the current countdown state and suppress completed numbers.

Offer synchronized numerals, shape changes, optional effects and a nonflashing progress indicator. The accepted [maneuver rules](../racing/maneuvers.md) determine the launch boost. Their final 24 simulation ticks span 0.2 seconds at 120 Hz. The manual throttle must begin from the eligible low state, cross the required threshold in the allowed interval and meet the other launch conditions. A held early press can produce an ordinary start. The HUD must not imply a stall or an automatic loss.

In training, show the measured crossing and a brief explanation after release such as Early throttle, Brake applied, Ready input or Assisted start. In a race, confirm the accepted launch with a short boost marker or simply enter ordinary driving. A physical boost lasting 42 ticks is 0.35 seconds. The diagnostic can remain longer as historical feedback, visibly distinct from a current active interval. The automatic throttle setting cannot manufacture a manual launch badge.

## Steering, speed and braking

The default screen shows a current speed and visible unit. The class panel describes nominal powered speed separately. Use the release's speedometer source and expose direction of travel. For a signed longitudinal display show the magnitude of v·F with a separate reverse indicator. Use a different labeled ground-speed readout in telemetry where appropriate. Sideways motion can have significant ground speed and a smaller forward component. Never present those quantities as interchangeable.

When using km/h multiply meters per second by 3.6 before display rounding. A forward component of 20 m/s reads 72 km/h. A reverse component of −3 m/s can read R 10.8 km/h in detailed mode. Show the current direction chosen by the vehicle authority, including braking before an eligible transition to reverse. A brake press while traveling forward must not instantly change the direction indicator to reverse. A kart rolling backward and a kart actively selecting reverse can have different state labels.

A training control diagram can display requested steer, effective steer, trigger level, support and surface. An intervention badge indicates actual steering or braking assistance when active. Identify a suggested brake marker as an instruction. Show actual braking separately. Automatic throttle must visibly yield under the conditions specified by the driving rules. A steering direction arrow should use the driver's actual basis, including when looking back. A rear-view camera cannot silently swap the assigned control axes.

## Slide and release

```text
Drift ready       [RB]  Hold into a turn
Hop               [↷]   Right selected
Sliding right     [I=========II====-----III]   Grade II
Release           [>>]  Grade II boost active
Cooling           [..]  Release control to reset
```

A press can produce a hop without a slide. A held control can arm a direction. A supported turn can become an eligible slide. Show a selected side only when the driving state actually locked it. A neutral hop can remain neutral until the allowed direction is chosen. Countersteering changes the line without switching the locked side. A player who presses below the supported speed can receive Need more speed in practice. Avoid repeated messages that cover the road during competitive play.

Show charge from the accepted count of qualifying completed ticks. An always-growing timer that simply follows how long the button remains down would teach the wrong skill. Use three raised marks with explicit numerals and optional distinct feedback cues. The fill can progress continuously by effective charge. A threshold spark must coincide with the accepted grade. A visual afterglow cannot make an interrupted or decaying grade appear available.

|Effective completed ticks|Current release|Duration if accepted|
|---|---|---|
|0 to 59|Building, no powered release|None|
|60 to 149|I|48 ticks, 0.40 s|
|150 to 269|II|84 ticks, 0.70 s|
|270|III|132 ticks, 1.10 s|

At 120 Hz the earliest uninterrupted qualifying durations are 0.50, 1.25 and 2.25 seconds. Hop time, a straight segment and other unqualified intervals do not count toward these examples. A press released with 59 completed qualifying ticks has no boost. After the sixtieth completion, releasing can qualify for grade I. Sample the authoritative count used by the command. Do not upgrade a pending release because the next displayed frame crossed the threshold.

When charge temporarily stops, freeze the fill and optionally show a thin interrupted segment. When charge decays, lower the current available grade as soon as the rule says so. Explain prolonged wall contact, loss of support, wrong route, insufficient speed or canceled control in the optional practice inspector. Recovery or a disabling impact can cancel the state without release. Clearing a charge meter on interruption must not play the success effect. An available toggle-based drift input uses an explicit latched state and the same accepted release semantics.

A boost indicator identifies the current strongest applicable effect and remaining active interval. Several sources can coexist. Show their independent expiration in expanded training telemetry. A grade III effect and a Coil Jet do not create a multiplied speed promise. If the stronger source ends first, show the remaining eligible source with its actual residual time. An effect's expiration does not imply an instant reduction in physical speed.

## Airborne feedback

A restrained prompt can show Trick alongside the active binding when the accepted airborne eligibility allows it. The reference window runs from completed airborne ages 4 through 18 inclusive, subject to takeoff speed, valid trajectory and other checks. The launch routes do not require fabricated stunt ramps. A voluntary hop or eligible natural departure can open the opportunity. A trick cannot be awarded by a permanent held confirmation key carried out of a menu.

On acceptance show Attempted or a distinct in-air symbol. Award the landing boost only after the correct landing evidence. A clean landing grants a reference 30-tick interval, 0.25 seconds. A hard interruption may cancel it. A brief landing indicator can refer to that prior outcome while the actual power marker follows the current duration. Repeated tire contact events must not show several awards for one flight. Avoid full-screen rotation, mandatory flashing or an icon placed over the touchdown point.

A learning overlay can display takeoff speed, elapsed airborne ticks, time of the accepted button edge, first support and landing decision. It should help distinguish an early press from a correctly timed action followed by an invalid landing. A controller vibration or a visual change in the body pose is an optional reinforcement. Keep the same information readable with effects and vibration disabled.

## Tools and threat signals

The player has one held tool. Distinguish empty, pickup pending, revealed, held, use requested, active effect and cooling or unavailable states. A pickup animation cannot select the actual award. Display the accepted item and its action only once identified. A failed or corrected pickup restores the current inventory. An input while the result is pending must obey the real command policy, without a misleading promise of deferred activation.

|Tool|Held display|Action and feedback|
|---|---|---|
|Coil Jet|Coil with forward chevrons|Show the approved propulsion interval after activation and separate it from measured speed|
|Patch Bell|Bell within a protective ring|Show the active protection state and any confirmed interaction or expiration|
|Gum Reel|Reel with a patch behind the kart|Indicate the eligible placement direction and distinguish a placed hazard from held inventory|
|Tin Skipper|Bolt and rebound mark|Display the chosen supported launch direction and observed rebound or hit feedback|
|Draft Fan|Fan with wake arrows|Identify an eligible wake interaction and the actual active pull under the tool rules|
|Signal Kite|Kite with a target marker|Show the permitted next-ahead target or lack of one and an incoming warning to the affected participant|

Read eligibility, targeting, consumption and cooldowns from [tool state](../racing/items.md). A direction selector is available only for tools whose contract supports that orientation. The use control reads the active binding and effective chosen direction. Do not offer a backward Coil Jet or invent an eligible target because a rival happens to appear on the screen. A target outside the current camera can use a peripheral direction cue only where the rule supports it. Retain a text alternative such as Target ahead or Warning from behind.

For a threat, use a unique profile for incoming, blocked, hit and expired outcomes. An incoming kite warning must arrive early enough to use the accepted response window. Use a distinct shape, direction and optional sound or haptic. A prior warning cannot remain indefinitely after the underlying event ends. An active shield badge must not imply blanket immunity. A hit while protected is resolved by the tool authority. A local predictive visual must be reversible until verified.

## Map and route repair

Use a readable projection of the actual course topology. Keep the player's stable marker larger than ordinary rival markers. Show forward direction, start line, valid route context and permitted gate hints. Mark an overpass or close parallel road by its actual branch or height cue where confusion is possible. A kart beneath a route cannot be projected as having advanced along the upper road merely because their plan coordinates overlap.

The player can choose a fixed north-up diagram or a driver-relative rotation under permitted preferences. A fixed diagram keeps the circuit shape stable. A rotating diagram keeps the player's immediate forward direction stable. Make the reference explicit. Both use the same accepted progress. Hide a ghost marker independently of actual competitors. A player with reduced movement can request a fixed orientation and named upcoming section.

A wrong-way warning, missed route requirement and recovery request have different explanations. Point to the valid direction or required return route under the game's assistance policy. A wrong-way arrow must track the legal course direction and remain understandable while the player is viewing backward. A route violation may require a return or a named penalty. No screen action can validate a skipped gate. A recovery control asks the authority for a legal reset. It never promises a faster position.

On recovery, remove active aim or tool prompts that no longer apply, display the reason and mark when control will return. Show any actual race-time consequence. Reentry feedback follows accepted protection and steering state. A denied request gives a short reason and leaves current driving available. A placement behind the last attempted corner should make sense through the displayed checkpoint history. Keep an optional detailed explanation in pause or after the run.

## Pause and finish

A local pause shows the active event, class, lap, course map, bindings, assists, resume and allowed restart or exit actions. Indicate whether every local driver is paused. A remote menu explicitly states Race continues and shows the current authority behavior. Require a neutral boundary before restoring actions that could immediately consume a tool. Cancelling a menu must not trigger a second recovery or a stunt.

Crossing the finish line starts a final-result transition only when the race authority accepts the final legal crossing. Keep current order and time provisional while decisions are outstanding. Repeated presentation of the line crossing cannot award a second place, event completion or stamp. Display the assigned post-finish control mode and the route to [results](events.md). For an invalid last crossing, show what remains required and keep the driving view available.

## First design comparison

Evaluate the same second-lap corner in five layouts. Compare a corner-weighted dashboard, a compact instrument strip near the kart, a map-led coaching view, a reduced-information view and a four-player viewport. Keep controlled input, traffic, course, class and authoritative events identical. Have the driver explain place, usable slide grade, held tool, approaching warning and the next legal line. Record missed decisions, moments when text hid an exit and the time needed to regain orientation.

Repeat at 59 and 60 effective slide ticks, with a dropped display frame during the trick window, when a tool pickup is corrected and with the camera held backward at the moment of a route warning. Assess maximum admitted text size and the smallest supported shared display. The player must be able to read the essential state with sound, color and vibration independently removed.

## Timing the tool display

Treat each held tool, outgoing effect and incoming threat as a separate record. The inventory can be empty while its previous effect continues. Preserve a legible warning when a new pickup enters the slot or when the camera turns. The following checks use simulation ticks at 120 Hz. An availability marker must reflect actual remaining ticks even after a presentation stall.

* **Coil Jet.** A successful activation starts 108 ticks of propulsion. A 0.90-second meter can drain beside the speed readout. Recovery ending propulsion clears the meter. A failed request for lack of traction leaves the held coil visible.
* **Patch Bell.** Protection can last three seconds or end at the first qualifying deflection. Show one remaining protection mark and an expiration arc. If a deflection occurs during the first second, replace both with a brief Blocked indication and clear active protection for any later threat.
* **Gum Reel.** A placed patch has a 24-tick arming interval. Give it a separate setting appearance before activation and remove it when consumed or expired at tick age 720. If placement fails near a protected recovery position, explain why the reel remains held.
* **Tin Skipper.** Display forward or rear aim from the mapped control. A longitudinal input below −0.55 selects rear aim. A keyboard user gets an independent rear-use modifier. In inspection show up to two rail reflections and distinguish subsequent retirement from a confirmed rival hit. The projectile's lifetime is bounded at two seconds.
* **Draft Fan.** An active wake link can last 1.50 seconds. Clear the target cue on a confirmed break in eligibility. A motor sound lingering at high speed cannot stand in for the wake indicator.
* **Signal Kite.** Warn the target for 72 ticks before pursuit. The following 300-tick maximum pursuit is a separate state. Avoid presenting the initial 0.60 seconds as an exact countdown to impact. End the threat on confirmed retirement even if the predicted path would still reach the kart.

Test repeated use while the personal 30-tick cooldown is active. A held input cannot silently launch a second item when that quarter second expires. Require a fresh edge. Check this with one player facing backward and a second local player receiving an unrelated warning in the neighboring viewport.
