---
id: online.sessions
domain: online
depends_on: [online.protocol]
produces: [lobby lifecycle, matchmaking, reconnect, participant safety]
---

# Shared races

Local play depends on no online account. Online play uses a named identity service, approved session transport and participant policies configured by the operator. A rider must be able to try the same machines and courses offline if the service is unavailable. The initial online release supports one active local competitor per connected device, matched races and private rooms. Do not merge an offline guest's achievements into another account.

## Local setup

A local room records seat ordinal, controller binding, active profile or temporary guest, appearance, assist settings, input map and ready state. An input device can control at most one racing seat unless an explicitly supported multi-seat keyboard layout partitions physical bindings. A connected controller is not a person until that person joins. Permit a user to release a slot and keep another person's profile selection unchanged.

Two seats can use stacked or side-by-side viewports under the display policy. Three seats use three separately bounded views with the remaining area reserved for overview or status. Four seats use equal quadrants. A viewpoint change cannot change seat order, physics order or control ownership. On hardware loss pause shared local competition at a complete tick, identify the affected seat and offer reconnection, approved substitute controls or an explicit retirement choice. A reconnect cannot fire stale button edges.

## Private rooms

A private room stores organizer, membership policy, capacity, environment, supported release, event settings, selected course, ready preferences, permitted spectators and expiration. An invitation authorizes an eligible join request within its audience and lifetime. It cannot itself bypass current membership restrictions. A room code is separate from a session controller identity. A user who sees a shared image of a private lobby cannot inherit administrative authority.

|State|Actions and transition|
|---|---|
|Creating|Check service availability, identity and supported release. Return a new room or a clear route back|
|Open|Accept eligible joins and leaves, adjust settings, choose readiness and invite through approved tools|
|Locking|Freeze roster and settings, check releases and capacity, establish authority|
|Loading|Receive required manifests, validate course and participating clients|
|Staging|Confirm bindings, initial snapshot and launch boundary|
|Active|Advance shared timeline, handle disconnect and watch status|
|Results|Read accepted evidence, select rematch, leave or return to room|
|Closing|Stop new joins, release session resources and retain permitted evidence|

A settings change invalidates affected ready acknowledgments. Show the material changes to all participants. A simultaneous last-seat join admits one eligible participant and offers the other an updated capacity result. A failed loading client may retry within the room's declared readiness window. A room cannot start an incompatible release to preserve a countdown. A timed-out participant returns to the appropriate room or selection screen with a visible reason.

Before launch an organizer can cancel or pass room administration to a consenting eligible participant. During racing the organizer has no authority to move another kart, change tool policy, adjust the clock or award a win. A room-level pause is outside ordinary connected competition. If the organizer exits, retain the event under its designated authority and choose the next eligible organizer by prior join order after consent. Where no organizer remains, finish the active event if supported and close afterward.

## Matched races

A matchmaking request binds account, compatible event release, speed class, input and assist comparison category, supported latency regions, eligibility restrictions and search start time. First group by exact compatibility. Then consider observed network quality, waiting time and optional skill band where the service has adequate evidence. Broaden the permitted skill band gradually under the published policy. Never broaden consent, incompatible physics versions, age-related settings or a player's selected mode merely to fill a room.

The initial matched format uses standard three-lap rules. Permit AI backfill when published and visibly label the resulting seats. Wait a configurable initial interval for additional people, default 30 seconds after a minimum of two compatible human racers is reached. A service that cannot meet minimum eligibility offers continued search, a private room or a separate offline race. Do not advertise computer entrants as real connected people.

A found match has a bounded ready window, default 20 seconds. Canceling search while a reservation is being admitted resolves to a single current state. If the participant was already committed to a roster, show the actual withdrawal disposition instead of silently leaving an invisible occupied seat. An accepted match locks competitive settings. A late spectator has read-only access only under the event's audience rules.

## Disconnection

Maintain explicit connected, input gap, stabilizing, substitute, rejoining, withdrawn and completed states by seat. Show a connection degradation cue locally and an unobtrusive indication of an authorized substitute to others. Temporary network interruption cannot restart a lap. At 120 consecutive missing ticks allow the published AI substitute where enabled. Use the current kart state and no hidden extra protection. A seat with no permitted substitute follows the safe retirement procedure. Do not leave an immovable collision obstacle on the race line.

Default reconnect opportunity is 30 seconds of authority time after substantial connection loss. Authenticate the returning identity, resolve current event and seat, invalidate the prior controller generation, synchronize the current baseline and announce the handback boundary. Drain stale action levels. A manual tool press held throughout reconnect must be deliberately rearmed. If the seat already finished, open the result. If the opportunity expired, offer permitted spectating or post-race information without replacing another entrant.

A human race completed with substitute control carries an explicit assisted disposition. The initial release excludes such a result from personal competitive records, completion stamps and first-win rewards. Maintain the event's actual classification for other participants. An intentional exit is labeled retired and does not automatically count as an eligible finished race. If the service loses conclusive result evidence, keep an unresolved status until authority reconciliation or an approved abort. Never convert an unknown result into a personal loss or win through timeout alone.

## Communication and safety

Use approved preset messages and contextual emotes with mute, block and report actions. No open voice or unrestricted chat is required for the initial release. A driver can race without sharing a real name or displaying a private account identifier. Restrict visible names and avatars under the configured platform policy. Apply current audience and block rules to invitations, join discovery, shared results and profile views. A local mute can suppress a message or emote without changing collision behavior.

A report records match identity, relevant time range, reason, subject where known, reporter scope and necessary authorized evidence. A report is an allegation requiring review. It cannot directly alter classification or kick another participant mid-corner. An operator action on a live seat follows the approved withdrawal and result rules with accountability and appeal. Keep raw account evidence out of public replays. A player who declines optional telemetry can still use supported local play.

## Rematch

A rematch proposal displays returning players, suggested course, class, rules and compatible releases. Require deliberate readiness. Create a new event identity and seed. Preserve permitted room membership and selected appearances while clearing previous command queues, tool generations, race standings and launch history. A replayed agreement from the former session cannot accept new terms. If a result is still being reconciled, retain its pending reference independently of the rematch.
