---
id: screens.garage
domain: screens
depends_on: [screens.home, progression.garage, racing.vehicle]
produces: [driver selection, kart inspection, cosmetic progression, multiplayer readiness]
---
# Mechanics and machines

The garage is the character selection, appearance and readiness screen for Switchyard Rally. It should feel like choosing a teammate in a working island shop. The player's machine remains readable from the race camera. A decorative attachment, coat of paint or driver choice cannot change traction, mass, tool chance or the competitive collision envelope.

## Single-player selection

```text
Workshop Cup / Circuit                 Driver        Kart         Ready
+--------------------------------------------------------------------+
| [Pippa]   [Tuck]   [Mio]    [Dax]    |                              |
|  Otter   Tortoise    Cat    Badger   |    Selected driver and kart  |
|                                      |    [3D inspection bay]       |
| [Uma]     [Rue]    [Bo]     [Kit]    |                              |
| Rabbit   Red panda Puffin   Fox      |  [Rotate] [Front] [Chase]    |
|                                      |  [Lighting] [Still preview]  |
+--------------------------------------------------------------------+
Pippa / Otter              Same handling for every mechanic
Seat A                     Class Circuit       [Review controls]
[Back]                 [Change appearance]                 [Confirm Pippa]
```

The first opening focuses the current eligible mechanic or the first admitted base selection. Hover or focus shows a preview. Selection updates the pending driver. Confirm makes the choice part of the current event setup. Keep previous choice, preview and accepted selection visibly distinct. A person scanning the roster should not change their profile by accident.

Use eight clearly labeled entries in the release order. Each contains the name, original species portrait, a readable silhouette, current seat markers and any supported accessibility description. Show species in text even where a player can recognize the character easily. Do not use appearance as evidence of a performance class. A larger character shares the same physics and route rights as every other mechanic.

|Mechanic|Species|Recognition test in the selector|
|---|---|---|
|Pippa|Otter|The portrait and text remain identifiable beside another rounded face at small scale|
|Tuck|Tortoise|Show enough of the side or rear silhouette to distinguish the shell in the orbit view|
|Mio|Cat|Keep ear shape visible when placing player-number badges|
|Dax|Badger|Preserve identifying facial markings under alternate color profiles|
|Uma|Rabbit|Frame the full ear silhouette in tall and compact previews|
|Rue|Red panda|Use the silhouette and name alongside color cues|
|Bo|Puffin|Retain the bill shape without cropping the profile edge|
|Kit|Fox|Keep the visible distinguishing features clear against workshop lighting|

These are interface framing checks on the approved roster. The character art authority supplies geometry, costume, markings and pose. Frame the selected model using its visible bounds and camera presets. A character with a tall silhouette should not shrink the entire comparison so far that kart details are lost. Offer separate portrait and vehicle framing. Do not change the actual character scale on the starting grid to match an interface tile.

A small roster can become a two-column list with one large inspection area or a single focused card and labeled previous and next actions. In a list view every row has the same identity and current choice. Keep player focus when reflowing. Large text can wrap the species and name without pushing the confirmation button offscreen.

## Inspection bay

Provide a stationary, physically grounded preview of the selected kart and mechanic under the current release's workshop lighting. Use the same asset revisions as the race. The preview can rotate around a fixed object and change among front, side, rear and race-camera reference views. No input in the inspection bay accelerates a real kart, starts a trial, consumes a tool or earns progress.

Show the current inspection mode explicitly. Directional input ordinarily traverses the roster or appearance list. Selecting Rotate gives that surface control of the orbit until Back restores the previous focus. A pointer drag beginning on the kart rotates the preview. Dragging on a neighboring list scrolls that list. Releasing a camera gesture over a selection cannot equip it. A keyboard user can request defined steps or a fixed viewpoint.

An original ten-second presentation loop, if supported by the visual release, stops when the player chooses a still view, enters detailed comparison or requests reduced motion. Motor and workshop effects respect current feedback settings. Silence must leave all required state visible. A low-resource device can display an admitted still of the actual choice with a clear inspection limitation. A wrong placeholder kart cannot be shown as the selected finish.

The driving view sample uses the same course, pose, viewing distance and lighting for both appearances under comparison. Show the steering direction and selected driver marker. A plain contrasting background can isolate visual details. A glare preview can check readability under bright daylight. If final graphics settings differ from the highest-quality showroom, present an option to inspect actual in-race quality.

## Appearance choices

```text
Garage / Pippa              Gear stamps 5       Next milestone 8
[All]   [Equipped]   [Available]   [Locked]   [Return to default]
Current finish          [Approved appearance preview]
Highlighted finish      [Sailcloth trim]               Cosmetic only
[Compare side by side]  [Toggle equipped]  [View from race camera]
Eligibility             Earn 8 gear stamps      3 remaining
[How to earn]                  [Back]                    [Locked]
```

Group the initial inventory by body paint, seat trim, wheel insert and workshop badge. An entry can be available by default, earned through progress, restricted to another profile, pending confirmation, installed but incompatible or missing its asset. Pair a symbol with a plain status label. A locked preview is allowed only when supported by the catalog and cannot be equipped. An unavailable asset should expose an eligible replacement and retain the ownership record where applicable.

A comparison table shows mechanic, applied appearance, visible differences, current eligibility and supported contexts. Keep performance information in a separate class panel. With Workshop selected, the nominal 18 m/s reference appears once for the class. Comparing two finishes does not produce an invented speed delta, acceleration bar or rarity advantage. A change to Circuit updates the class explanation for the entire selection. It cannot affect which profile owns a finish.

A favorite or current preset belongs to the active authorized player. A temporary guest can keep an admitted selection for the session under the progression rules. A guest cannot write to the first player's saved preset. Confirming equipment shows pending save and accepted state separately. If storage fails, explain whether the choice remains for the current setup and provide a retry or return to the prior saved selection. A repeated confirmation after a lost reply resolves the existing request before saving again.

After changing an appearance, compare the actual race silhouette in the compact viewport used for four players. Ensure the applied visual never conceals brake feedback, tool indicators or driver number. Decorative width cannot be communicated as extra physical reach. If a visual variant would compromise race readability, require a configured supported substitute with an explanation. Preserve the user's preferred appearance for contexts where it remains available.

## Gear stamps

The [garage record](../progression/garage.md) displays confirmed gear stamps as cumulative progress. They are never spent. Provide a detail route from each milestone to eligible event and performance conditions. The published milestone thresholds are 2, 4, 8 and 12. The initial catalog awards Sea Glass body paint at two, Brass Spoke wheel inserts at four, Sailcloth seat trim at eight and the Lantern Guild workshop badge at twelve. A threshold reached unlocks eligible appearances once, even if a result is received again or an offline profile reconnects. No payment control or displayed cash price belongs in this flow.

```text
Gear stamp log           Confirmed 5          Next 8
Milestone    2 Earned       4 Earned        8 3 left        12 7 left
Course               Class       Event        Completed       Won
Lantern Quay         Workshop    Quick race   Yes             Yes
Kiln Steps           Workshop    Quick race   Yes             Awaiting
Kiteworks Ridge      Workshop    Time trial   Yes             Ineligible
Lantern Quay         Circuit     Time trial   Yes             Ineligible
[Open receipt]       [Show eligible events]            [Go to garage]
```

A receipt shows the exact qualifying event, course, speed class, confirmed full completion or win and the corresponding progression decision. On the launch release, full completion and victory are available for standard Quick Race including standard local play, Workshop Cup legs and matched racing. Time Trial offers a completion only. Keep its victory column labeled Ineligible even when the personal best improves. Practice, guest sessions, nonstandard rules, private rooms and results with computer substitution do not earn stamps. A player planning an event from How to earn should see the specific eligibility change as soon as a setting makes the event custom. A first eligible full finish and first eligible victory can be distinct achievements. A win can satisfy both on the first attempt if that event qualifies. A later win on the same already credited key cannot add another reward for the same achievement. A higher class is a distinct key only when recognized by the progression authority.

For example, begin at three confirmed stamps. A qualifying new finish with no earlier completion crosses four. The newly unlocked appearance becomes available in the garage. Entering the garage through a different route, reopening the result and connecting again must still show four. Applying that appearance leaves the total at four. A later eligible first win on that same previously completed key can increase the total to five. The next threshold then needs three stamps.

If an event result is awaiting verification, show it separately from the cumulative count. An unconfirmed stamp cannot make a locked appearance eligible. A duplicate result can report Previously credited with its source. A practice completion should report Practice when outside eligible progression. A result earned by a different player cannot enter this profile's log through sharing a controller, signing out during loading or joining the same split-screen event.

After the final threshold, show all currently available milestones achieved and keep the earned log useful. A cosmetic collection can still be browsed and changed. Do not show a negative remaining count or an invented next reward. A reset or account reconciliation presents the actual progression decision and an explanation of any affected saved choice. A missing reward asset must not erase the original confirmed receipt.

## Multiple seats

```text
Local Play     3 drivers                         [Choose display layout]
Player 1       Pippa     Controller 1       Ready          [Change]
Player 2       Tuck      Controller 2       Selecting      [Controls]
Player 3       Kit       Controller 3       Needs input    [Reconnect]
Player 4       Empty                         [Join]
[Seat order]   [Preview screens]       [Back]     [Continue when ready]
```

Each local seat has a stable screen position, a player number, distinct shape, controller indicator, authorized profile or guest label, mechanic, allowed appearance and readiness. A seat's navigation can change only its own candidate. The designated host controls shared class, course and mode choices. In a shared keyboard setup show only supported combinations with unambiguous input routing. A device already in use cannot become a second active controller through repeated join input.

When two players highlight the same mechanic, show both seat markers. Apply the actual roster-sharing policy. If duplicates are allowed, maintain distinct player numbers and approved visual markers in the race. If the current event requires unique assignment, show a live conflict with a return to alternatives. A late confirmation cannot silently remove another player's ready choice. A driver name alone is never sufficient to identify a seat.

The host can inspect a split-screen preview before committing. A three-player configuration must identify the location and use of each region, including any nonplaying section. A player can request a permitted alternate arrangement and verify their marker and HUD. Reordering seats requires explicit agreement where assigned inputs would change. Reevaluate readiness after a device, seat, event or material rule change. A temporary loss of focus must not reassign control to the nearest available device.

For matched online play the local garage represents one authorized seat. A second local controller cannot join a remote grid by pressing the local-play shortcut. A remote participant's public marker and readiness come from the server. A remote profile's unavailable artwork uses a neutral visible fallback under the same event policy. Never expose another person's private catalog history or stamp log.

## Final confirmation and failure states

At the final garage step show current course or cup, class, driver, appearance, selected input and assistance summary. A Change action opens the relevant pane with prior selections intact. A host cannot launch while a required local seat lacks a working input. A remote ready attempt waits for the server's current event revision. A launch refusal returns to the exact missing choice with all other accepted choices preserved where possible.

Test all eight portraits with increased labels, every supported input route and two people selecting the same character. Compare the same kart class across two drivers using identical physical inputs on a controlled surface. A different visual silhouette must not change the reference trajectory. Reconnect after an appearance save, replay a credited event and remove the current appearance resource. The user should see one real achievement, a playable fallback and a clear route back to the preferred equipment once available.
