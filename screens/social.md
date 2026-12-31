---
id: screens.social
domain: screens
depends_on: [screens.events, online.sessions]
produces: [split-screen operation, room and queue states, network reconciliation, participant safety]
---
# Local crews and online races

Racing together starts by identifying each participant and the input they control. In a living room every person needs a stable part of the screen and an unmistakable player marker. In an online session every person needs to know whether their entry, ready state, start signal and result have actually been accepted. These routes share the same driving view and event records while using different authorities for pause, reassignment and recovery.

## Local enrollment

```text
LOCAL PLAY     2–4 players                        Workshop / Quick Race
Player      Input                 Profile               Driver     Ready
P1          Controller 1          Sam                   Pippa       Yes
P2          Controller 2          Guest                 Dax         Yes
P3          Keyboard              Alex                  Bo          No
P4          [Join with an available device]
-----------------------------------------------------------------------
[Seat order] [Display preview] [Controls] [Change event] [Continue]
```

The initiating user becomes the local setup host. Assign each new joining input to an unoccupied eligible seat. A held join control creates at most one entry. A device already assigned to a seat can operate its own card but cannot add an extra player through key repeat. A new seat explicitly chooses an eligible profile or local guest and enters the [garage](garage.md). The event overview states which actions the host controls and which each player controls independently.

Show supported hardware combinations from the current installation. A keyboard can be treated as an input source only under a mapping that isolates the participating controls. Do not promise four users on a single keyboard when simultaneous input cannot be represented. A participant without a valid input needs replacement, removal before the event or a supported testing path. A player with a controller can navigate setup without requesting keyboard entry for an optional nickname.

A setup change to class, course, lap settings, tool availability, comparison rules or seat order shows the changed values and invalidates affected readiness. A player changing their personal appearance requires only the applicable readiness update. The host sees the exact missing condition per seat. An additional participant joining after the roster locks can prepare for a new event but cannot acquire an active scoring seat without the appropriate event decision.

For two humans in an ordinary eight-kart race show six computer seats. With three humans show five. With four show four. A permitted custom field uses its actual remaining count. An unavailable computer resource does not create a phantom entrant. If the profile enforces an eight-kart standard, explain why the start is blocked and provide setup or installation recovery.

## Shared display

```text
Two players, horizontal             Two players, vertical
+------------------------------+    +--------------+--------------+
| P1      3 / 8       Lap 1/3 |    | P1   Lap 1/3 | P2   Lap 1/3 |
|           Road               |    |    Road      |    Road      |
| Map    Slide I      Tool     |    |              |              |
+------------------------------+    |              |              |
| P2      5 / 8       Lap 1/3 |    |              |              |
|           Road               |    |              |              |
| Map    Slide II     Tool     |    | Tool     3/8 | Tool     5/8 |
+------------------------------+    +--------------+--------------+

Three players                       Four players
+--------------+--------------+     +--------------+--------------+
| P1           | P2           |     | P1           | P2           |
| Active road  | Active road  |     | Active road  | Active road  |
+--------------+--------------+     +--------------+--------------+
| P3           | Shared map   |     | P3           | P4           |
| Active road  | and order    |     | Active road  | Active road  |
+--------------+--------------+     +--------------+--------------+
```

A two-player event offers the admitted horizontal or vertical split, with a preview of player placement before launch. A three-player layout can use the spare quadrant for public race information when supported. A fourth occupant cannot appear to be a driver when that region contains a map. If hardware requires a different supported layout, show it before confirmation. The four-player view has four independent local cameras with an unambiguous border and player marker.

Compute each viewport from shared pixel boundaries. For an odd 1919 by 1079 surface split into quarters with no external padding, a boundary at floor(1919/2)=959 and floor(1079/2)=539 yields widths 959 and 960 and heights 539 and 540. Allocate any divider from a declared border band. A shared edge cannot be simultaneously owned by both active viewports. The input hit-test region uses the same boundary convention. Recompute after a display resize while retaining stable seat order.

The first grid signal presents a conspicuous P1, P2, P3 or P4 marker with the selected driver. Fade to a compact marker after the start. A player looking back, triggering recovery or finishing keeps the same quadrant. A spectator view after an early finish must retain its seat association and identify the new subject. A finished driver's result cannot cover the neighboring driver's final corner.

The local map shows authorized race positions and stable player glyphs. One map for everyone is useful in a spare quadrant. Each active driver still receives directional warnings, held-tool information and relevant lap state in their own region. A danger cue needs a local association such as P3 and a location marker inside P3's view. Shared sound can reinforce the notice but cannot be the only way to learn whose kart is targeted. Remapped control prompts belong to the actual seat's binding profile.

A shared pause requested by a local player follows the local race contract. Show who requested it and whether all driving is frozen. Keep independent display and control settings scoped to the selected owner. Shared restart, retirement and exit actions need a clearly named scope, applicable confirmation and a return path. A player's attempt to change personal controls must not release another player's held boost or change their steering. Resume after all required inputs are neutral and the restart prompt is visible.

## Lost local controller

When a controller disappears, preserve seat, driver, current position and event context. Show the affected marker and an available reconnect path. Use the authorized interruption behavior. If the entire local race can pause safely, label that pause for everyone. If a specific mode continues, explain the actual temporary control policy in the active view. A controller disconnect event cannot constitute a voluntary retirement or transfer ownership to an unassigned player.

Offer reconnect same device, pair an eligible replacement or leave under the event's supported policy. A replacement must be confirmed for the named seat. Require all relevant triggers and action buttons neutral before allowing driving. Reject an attempt to borrow a device already steering another kart. If the device reconnects during a shared menu, continue that menu instead of sending a held input to the race.

## Network entry

```text
Online                                      Profile Sam    [Connection]
[Find a race]      Standard rule set and current compatible releases
[Private room]     Create a room or join an invitation
[Reconnect]        Existing authorized event where available
[Recent events]    Results and unresolved decisions
-----------------------------------------------------------------------
One local participant per online entry        [Return to Local Play]
```

A verified online participant owns the local enrollment. A local split-screen group must leave or suspend its setup before the network path can enroll a single authorized player. Do not submit all enrolled devices as one shared account. A guest without an eligible network identity can return to offline racing. A disabled service must not impersonate a connection, invent a rival or report an online placement.

Connection details show current service reachability, selected region where supported, release compatibility, observed link quality, availability of hosted sessions and a safe diagnostic reference. A poor connection warning describes likely synchronization issues without asserting a specific race result. Configuration and service failures offer eligible next actions. An account eligibility issue is explained privately to its owner. Other drivers see only the public participation state.

## Private room

```text
Private room       Host Sam            [Reveal join details]
Mode Quick Race    Course Kiln Steps    Circuit    3 laps   Tools on
Entrants 4 / 8     Remaining seats follow room rules
Seat     Driver    Participant     Ready            Connection
1        Pippa     Sam             Ready            Connected
2        Rue       River           Reviewing        Connected
3        Bo        Finch           Ready            Connected
4        Kit       Chris           Reconnecting     Reserved
[Change setup]     [Ready]       [Leave]       [Start when eligible]
```

A room creator selects supported event settings and audience. A joining player sees host identity as permitted, actual settings, class, course, access conditions, available seats and the effect of entering. An invalid join token, expired invitation, incompatible version, full room and unavailable service have specific recovery paths without revealing hidden membership. A host can keep sensitive join details masked until deliberately revealed. The game does not send an invitation merely because the host inspected the join panel.

Represent each participant by a stable seat, public name or fallback label, mechanic and actual readiness status. A selected but unconfirmed driver can show Choosing. A host change invalidates stale ready votes against the previous configuration. A late readiness acknowledgment for a superseded setup cannot ready a changed room. A host departure uses the actual service transition. If the room closes, return to the online menu with an explanation. If authority passes to another participant, identify the new host and current settings before enabling host commands.

A room Start request shows pending, accepted or refused state. Preserve the roster and reason on a refusal. A pending departure must not create two simultaneous room memberships. An unavailable connection shows when the last roster was current and suppresses actions requiring current authority. Recovery queries the current room before drawing a launch countdown.

## Standard search and staging

Display the current matched-race profile, effective aids, actual record eligibility and local seat before joining. A submitted ticket has one stable identity. Present Submitting, Searching, Assignment received, Ready check where supported, Staging, Cancel requested and Unknown outcome as distinct. Elapsed time in queue can be measured locally. A predicted wait or count of other entrants requires real service evidence. A retry after a lost response first checks the original operation.

The [session service](../online/sessions.md) controls three separate intervals. In the standard search, the initial 30-second collection window begins after reaching two compatible humans. A lone entrant who has searched for 40 seconds cannot infer that a full field is imminent. Where permitted, display confirmed computer entrants explicitly. A found race starts the separate ready window, ordinarily 20 seconds. Keep this request in view if the driver was inspecting controls. A response pending at local zero shows Checking place until the roster decision resolves. Avoid automatic enrollment through an earlier confirm press.

If a cancellation races assignment, show both known observations while looking up the current decision. A confirmed match can require the player to choose an eligible exit through the assigned session. A confirmed cancellation returns to search setup. A stale assignment cannot launch an already closed ticket. Staging displays the accepted course, player grid, event profile, control assignment and current readiness. A loading animation never establishes that all required participants are ready.

The countdown is tied to the accepted launch. A timing repair can update the visible remaining interval without repeating earlier controls or granting a second launch boost. A race joined after the starting event presents the actual state and the network rules for takeover. No one may enter a fresh scoring kart after a partial race merely because an old Join button remained on the screen.

## Interruptions and results

```text
Network interrupted                      Race continues under room rules
Last confirmed     Lap 2 / 3    Gate reference available
Seat               Reserved for this profile where eligible
Status             Checking accepted state
[Reconnect]       [Details]      [Leave and review consequences]
```

A fresh connection, temporary prediction, delayed confirmation, full resync and closed session are different situations. A warning in the race band expands when a person must act. Keep the near road readable while ordinary driving remains permitted. A local held item, hit or finish can be provisional. Correct the displayed value using authoritative state and withdraw duplicate or disproven effects without altering the server's history.

After 120 consecutive missing simulation ticks, the initial policy can activate a computer substitute. Show that change on the accepted seat only. Distinguish a computer occupying its own grid place from temporary assistance on a human's kart. The latter affects the driver's record eligibility. Open the 30-second reconnect indicator from the service's declared loss boundary. A display that learns of the outage five seconds late must use the remaining time. It cannot restart the window just because the player selected Retry.

A reconnect identifies the original account, event, seat and current compatible release. Recover a complete accepted position and effective controls before relinquishing any automated takeover. The display can enter a controlled vehicle, spectator, final result or no-longer-eligible state. Clear stale steering, trick, drift, tool and recovery inputs at the handoff. A later observer must not accept another person's unused input sequence or newly queued finish claim.

The online menu states that the race continues. An exit control names the event consequence before confirmation. A network failure during exit queries the current session. A remote disconnect cannot become an assumed victory for another entrant. After finish show pending record, confirmed result or explicit interruption. A repeated result after reconnect must not pay a second gear stamp, duplicate a cup entry or overwrite a faster eligible time with an incompatible one.

## Communication and safe participation

Keep optional social interactions separate from steering, tool use, recovery and readiness. A player can hide permitted messages, mute other participants or use platform controls without losing critical start and danger cues. No voice or text communication is required to finish an event. Where conduct reporting is supported, show the intended participant, event, selected category, optional description and approved evidence scope before submission. A report receipt confirms the action only. It never changes rank automatically.

An externally visible replay or results view uses the actual audience projection. Hide join secrets, account contact details, raw network diagnostics and owner-only progress. A stream-friendly setting can use stable local player numbers and permitted aliases. When sharing is unavailable, an inspection of a result should not send any content externally.

## Multi-user acceptance

Run two, three and four local players with different button assignments, alternate text sizes and one muted participant. Disconnect the owner of a held tool during the countdown, recover the correct seat and verify the first fresh action is the only accepted use. Finish early on one screen while a neighbor is racing. Confirm that each can see their relevant information and no display can steal a sibling's input.

Exercise a room edit during readiness, a cancel arriving just after assignment, a disconnect during a slide, a held tool correction and a reconnect after the server accepted a finish. Verify the original participant can find one credible final status and an actionable route back. A player seeing an unresolved case must be able to inspect it without starting another race or claiming a speculative reward.
