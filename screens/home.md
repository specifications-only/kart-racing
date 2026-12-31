---
id: screens.home
domain: screens
depends_on: [contracts.model]
produces: [title flow, event selection, class and course choice, control mapping, accessibility]
---
# Switchyard Rally from title screen to starting grid

The player enters an island workshop where small racing crews prepare for the Workshop Cup. The front room should establish that driving, learning the roads and competing are the main activities. A first-time player can choose a driver, an approachable circuit and a supported input device without needing a network account or a previously unlocked appearance.

## Opening and profile selection

```text
+--------------------------------------------------------------------+
| SWITCHYARD RALLY                           [Language] [Accessibility]|
|                                                                    |
|           Workshop doors open onto the start of a busy quay         |
|                                                                    |
|                   [Start]      [Change player]                     |
|                                                                    |
| Controller 1 connected                      Local progress available|
+--------------------------------------------------------------------+
```

Offer a static opening image with the same controls for reduced motion. The first usable frame honors saved display, caption and audio preferences. An initial language or accessibility route precedes account linking. A controller activation assigns menu ownership provisionally to the initiating device. A keyboard user can navigate the same routes. A person who cannot activate the default controls can open an accessible input chooser through the platform's configured alternatives.

Load the installed release, supported course catalog, admitted driver and kart assets, local profiles, saved cup sessions and preferences. Query network availability in a separate task. A missing optional appearance uses an allowed base finish for preview and shows its repair state. An incompatible course or driving release needs a specific message and a return to valid choices. Do not load a visually similar course over an incompatible collision reference. An unavailable online service must leave admitted local play available.

The profile chooser displays a supported local player, guest option, permitted linked identities and persistence status. Each tile shows the current player name, chosen driver portrait, last activity and any saved cup needing attention. A guest sees what will survive closing the game before making progress. A profile linked on several devices can show an unresolved update status. Use the progression authority for accepted awards. Never ask the user to add together competing counts from two old saves.

If a supported session is recoverable, label its actual recovery type. Continuing a completed cup stage means opening the next eligible start. Reconnecting to a server means checking its current event state. A stale local frame cannot resume an active competitive event by itself. A profile without a valid continuation leaves the menu's primary focus on Play. A local restart cannot silently discard an unresolved previous event result.

## Main workshop

```text
SWITCHYARD RALLY       Sam / Pippa      Gear stamps 5      [Settings]
---------------------------------------------------------------------
Continue Workshop Cup       Circuit       Next Kiteworks Ridge   [Open]
---------------------------------------------------------------------
[Workshop Cup]              [Quick Race]            [Time Trial]
Four courses                One race                Chase your best
[Free Practice]             [Local Play]            [Online]
Explore a course            2–4 players             Private or matched
---------------------------------------------------------------------
[Garage]        [Course atlas]       [Records]      [How to drive]
[Change profile]                               [Connection and saves]
```

The large tiles open a bounded mode description and the earliest incomplete setup step. A short route can reuse previously chosen eligible settings after showing them for confirmation. The selected workshop cup carries its own settings. A quick race can use another class without overwriting an in-progress cup. A player choosing Free Practice after a time trial sees the changed eligibility and different controls.

Keep the course atlas and controls available from every appropriate planning route. A highlighted garage item can open an unlock explanation without forcing the player to equip it. A new gear stamp notice shows confirmed progress and dismisses without changing selection. A resume card appears only with a real compatible saved position. A finished event opens its result or records entry instead of offering a nonexistent continuation.

Keyboard and controller focus should travel through a stable layout. Within a row move toward the adjacent control. Between rows choose the closest overlapping control in the same column, then use the nearest center with reading order for ties. A list alternative follows a single sequence. Restore the invoking control after a child screen closes. If an eligibility change removed it, move to a visible explanation and an actionable alternative.

## Event selection

|Mode|What the player chooses|What must be clear before entry|
|---|---|---|
|Workshop Cup|Eligible player, class, driver and kart appearance|Four courses in published order, scoring and continuation rules|
|Quick Race|Course, class, eligible opponents and available house options|Grid size, laps, tools and actual progression eligibility|
|Time Trial|Course, class, eligible aids and optional ghost|Solo timed run, no tools, best-record eligibility and comparison source|
|Free Practice|Course, class, driver and available practice options|Independent run with restart, no implied official time or cup score|
|Local Play|Two through four local seats, shared race choices and split layout|Assigned controllers, profile ownership and event settings|
|Online|Private room or matched search under current service|One eligible local seat, release compatibility and actual service rules|

Use a single-player default grid of eight including the human entrant for ordinary races. A default race lasts three laps. The time trial and individual practice have one scoring kart. Explain when a ghost appears as an overlay. Do not count it toward grid size, assign it a place or give the player an impression that it can physically collide.

A setup screen retains prior compatible selections and explicitly lists any changed ones. For instance, moving from a quick race to a time trial removes tool selection, race opponents and incompatible assist choices. Returning to the prior race setup restores its last confirmed values. Mode changes cannot transfer accumulated drift, a held tool or a previous finish into another event.

## Course atlas and setup

```text
Quick Race     [Driver]   [Class]   [Course]   [Grid]    Review
+-------------------------------------------------------------------+
| [Lantern Quay]    Kiln Steps     Kiteworks Ridge    Tidal Foundry |
|                                                                   |
|  [Plan of selected route]       Lantern Quay                       |
|  Start line                     Introductory    906 m             |
|  Direction arrows               3 laps          Workshop class    |
|  Route landmarks                [Inspection lap] [Driving tips]   |
+-------------------------------------------------------------------+
[Back]       [Compare courses]           [Choose Lantern Quay]
```

Use the [course atlas](../assets/course-atlas.svg) as a visual reference. Render selection and route details from the approved course release. A plan is a navigation aid. It does not determine progress, barriers or collision boundaries. Include a directional start marker, selected preview, route length, approximate difficulty, class, race settings and access to a controlled preview of the actual road. A small diagram can be expanded independently of the summary. A user unable to read the plan can follow an ordered list of named landmarks and coaching hints.

|Course|Length|Player-facing purpose|
|---|---:|---|
|Lantern Quay|906 m|First route for learning steering, a controlled slide and the finish approach|
|Kiln Steps|1064 m|Build confidence in reading changes along the road|
|Kiteworks Ridge|1231 m|Practice sustained control through a longer lap|
|Tidal Foundry|1128 m|Apply practiced lines and tool decisions in the final event|

The comparison mode aligns course cards with a common representation of distance, difficulty and personal records. A normalized route preview labels its scale. A longer route cannot be presented as shorter merely because a preview camera fit it into a smaller tile. Default distance units are meters. Alternate display units do not alter the underlying physical definitions. Mark a missing record with No eligible time and a link to the appropriate trial.

An inspection option opens an admitted preview or the separate practice route. Do not block entry waiting for a fabricated prerecorded lap. If course detail is unavailable, keep the actual count, release status and supported setup paths visible. A decorative carousel can pause when the user focuses text. Course change under assistive reading announces the chosen name, length and default event combination once.

## Speed classes

```text
Driving class                 Nominal speed on level asphalt
[Workshop]   18 m/s           Learn the controls and road
[Circuit]    22 m/s           Carry speed through familiar bends
[Expert]     26 m/s           Shorter planning intervals
[Compare best times]   [Try in practice]   [Confirm class]
```

Describe the displayed speed as a reference powered speed under declared conditions. Temporary propulsion, slopes, collisions and grip can change actual velocity. With km/h selected the values are 64.8, 79.2 and 93.6. A driver selection cannot secretly change the class. A higher speed is not a paid entitlement. A class-specific record belongs to its own compatible release. A locked event class displays its source rule, with a route to another eligible event if needed.

The final setup summary lists mode, class, driver, appearance, event controls, opponent count and relevant eligibility. An online setup shows values negotiated by the service. A local player cannot override them through retained offline settings. A cup retains its authorized stage order. The player can return to the [garage](garage.md) to change eligible appearance without losing the rest of an uncommitted setup.

## Controls and practice bindings

```text
Controls     Device [Controller 1 v]       [Show keyboard]
Steer           Left stick      [Test]      [Dead zone]
Throttle        RT              [Test]      [Curve]
Brake / Reverse LT              [Test]      [Curve]
Drift           RB              [Test]      [Alternatives]
Use tool        LB              Direction through stick
[Show all bindings]      [Reset current device]     [Apply]
```

|Action|Controller default|Keyboard default|
|---|---|---|
|Steer left or right|Left stick horizontal|A or D|
|Accelerate|Right trigger|W|
|Brake and enter reverse when eligible|Left trigger|S|
|Hop or hold a drift|Right shoulder|Shift|
|Use the held tool|Left shoulder with available aim direction|E with current direction controls|
|Look behind|Y|Q|
|Request recovery|X|R|
|Trick in the eligible airborne window|A|Space|
|Confirm in menus|A|Enter|
|Back|B|Escape|
|Pause or open menu|Menu|Escape|

Show effective bindings generated from the current control profile. A keyboard player's tool direction uses the actual control mapping. Explain how simultaneous throttle and tool inputs resolve. A steering preview indicates dead zone, normalized command and any assist contribution separately from the movement of the physical controller. The test surface never consumes an active race input or generates a result.

A binding capture starts from neutral, identifies unsupported controls and detects collisions within the active context. Reject configurations with no usable path to confirmation, return or emergency pause. Menu confirmation and racing trick can share one button because their contexts are disjoint. Require a fresh press after crossing from a menu to driving. A held A used to leave the garage cannot trigger a trick on the first eligible tick.

## Access and display

Offer UI scale, display safe area, reduced motion, camera shake, light intensity, high-contrast racing cues, effect volume, alerts, subtitles or event captions, feedback intensity, alternate inputs and supported driving assists. Preview a full and split-screen layout with realistic long names and a tool warning. A compact setting can suppress nonessential badges. It cannot erase required wrong-way warnings, the current held tool or the recovery state.

Name each driving assist, its actual behavior, availability and its effect on supported leaderboard categories. A user can review an aid before activating it. Separate a high-contrast speed display from physical steering or acceleration assistance. A room restriction may change the active assist profile. Report that change before readiness and preserve the offline preference. Restricted competition cannot quietly turn a user's aid into a hidden physics advantage.

For players who cannot hold a control continuously, expose supported toggle or alternative bindings where the control contract permits equivalent intent. Make the current latched state obvious. Clear active latches at handoff, pause transitions, reconnect and exit until a deliberate resume under the selected policy. Explain supported input limitations before an event, with a direct route to training or alternate controls.

## Loading and errors

Submitting setup creates one event request. Show selected course, driver, class, grid, current loading phase and meaningful progress. A complete local asset load, accepted online assignment and final starting signal are separate. A missing course asset can offer repair or a return to setup. A release conflict offers a compatible mode. A slow service shows contact status and recovery actions with eligibility preserved. An unavailable device asks for a replacement before a local start.

The transition to the [race HUD](race.md) begins with the assigned local seat and confirmed launch phase. Return from setup errors to the original control and retain accepted choices. An interrupted activation followed by relaunch must resolve the existing event identity where recoverable. Do not begin two simultaneous cup stages or count a preview as a completed event.

Verify the title-to-grid route with keyboard only, a single controller, increased text and the network disabled. Change class twice and choose a different appearance. Confirm the correct course, three-lap default, chosen class and actual player marker. Attempt online play while unavailable and return to local practice without losing the active profile.
