---
id: progression.garage
domain: progression
depends_on: [racing.rules]
produces: [roster and paint, gear stamps, cup history and profile saves]
---

# The mechanics' garage

Players choose a mechanic for personality and a kart appearance for visibility. All eight drivers are available from the first local race. All four roads and three classes can be practiced immediately. One driver does not possess better handling than another. The progression loop recognizes learning the roads, finishing events and winning races without selling performance or requiring repeated purchases.

## Roster and silhouettes

|Mechanic|Species|Garage personality and animation cue|
|---|---|---|
|Pippa|Otter|Checks a small bearing, taps the rim and waves with a curved tail behind the seat|
|Tuck|Tortoise|Sets down a broad spanner and leans forward over a shell-shaped seat cushion|
|Mio|Cat|Turns triangular ears toward the workshop signal and adjusts a cuff|
|Dax|Badger|Tightens a front latch and looks up with a broad striped forehead|
|Uma|Rabbit|Folds long ears clear of the roll bar and counts down on a gloved hand|
|Rue|Red panda|Smooths a striped tail under the seat edge and checks the rear trim|
|Bo|Puffin|Tilts a bright beak toward the route board and points with a wing|
|Kit|Fox|Flicks a pointed tail behind the seat and checks the steering alignment|

The release catalog assigns each mechanic a stable ID, localized name, species label, portrait, model, rig, seat attachments, gesture set, accessible description and approved material variants. Derive no physics dimensions from the visual bounds. A taller character must still see the road in chase view and cannot obscure another racer's warning. The display rig clips neither into the steering wheel nor through the supported shell under a normal range of steering and suspension travel.

Duplicate driver choices are permitted. Use a stable seat number and a contrasting geometric badge so two players selecting Pippa remain distinguishable. An opponent's appearance can be replaced with an approved compatible low-detail rendition without changing their identity. A garage preview uses a neutral studio fixture and a road-lighting preview. If a material becomes unreadable on a particular surface offer an alternate trim or outlining mode without changing selection ownership.

## Appearance contract

Four categories are body paint, seat trim, wheel insert and workshop badge. A preset records driver, one approved selection per category, optional user label, display order and release compatibility. Default selections include cream and teal body paint, plain padded seat trim, solid workshop wheel inserts and the basic numbered team badge. Every component supports the common wheel pivots, steer envelope and body sockets. A different insert cannot change wheel radius or contact reach.

|Cumulative gear stamps|Unlocked appearance|Visual treatment|
|---:|---|---|
|2|Sea Glass paint|Cool translucent-looking panels over an opaque structural body with cream borders|
|4|Brass Spoke inserts|Broad warm radial forms that remain readable under low motion blur|
|8|Sailcloth trim|Contrasting woven seat panels and stitched edge bands|
|12|Lantern Guild badge|Original lantern-and-rivet shape with a separate retained seat numeral|

Stamps are cumulative records of earned achievements. They cannot be spent, transferred or converted into purchased currency. A locked appearance can be previewed with a locked indicator and exact remaining achievement count. A saved preset containing an unavailable catalog item preserves its historical selection and identifies the fallback needed for racing. A missing asset cannot revoke a legitimate unlock. Confirming an appearance uses current entitlements and validates every socket. A changed eligibility decision requires comparison before replacing the prior accepted preset.

## Earning rules

Define an achievement key as profile, published achievement family, course identity, speed class and objective. Eligible families are standard quick race, Workshop Cup leg, matched standard race and standard time trial. A standard local race under the same quick-race rules shares its quick-race family. Do not create a new family for each device, lobby, difficulty, visual release or player count. The standard quick format requires eight physical entrants including eligible computer fill, three laps and the ordinary tools. Time trial has no tools and no victory objective.

Grant one stamp for the first eligible verified full completion on a key and another for the first eligible verified victory where a ranked race has competitors. The first run can earn both. A later first win after an earlier completion earns one. A second victory produces no additional stamp. Use the actual race placement, not an overall cup trophy, for the individual course win. A normal assisted-driving preference can earn ordinary completion under its supported event settings. A temporary AI takeover disqualifies the personal award in that event.

Practice, unconfirmed results, DNF, private rooms, retired entries, incompatible releases, development fixtures and unowned guest sessions do not award persistent stamps. Ordinary rescues are part of normal racing and do not erase a legitimate race completion. A time-trial reset creates a new attempt. A prohibited cut, debug move or invalid result cannot establish completion. A clean record has additional criteria under the record contract.

A profile finishing Lantern Quay in Circuit standard quick race for the first time in third earns one. A later win in that same family brings the total to two and unlocks Sea Glass. A first-place Circuit Workshop Cup leg at Lantern Quay earns two more and unlocks Brass Spoke. A repeated cup win on the same course and class does not increase those four. Completing an Expert trial there can add one. A different local profile sharing the same device begins with its own history.

## Cup and result journal

Record an event receipt per profile and event with classification, mode, course release, time, assist category, eligible objectives, reasons for exclusions, previous ownership, newly established keys and resulting unlocked appearances. Keep the event classification independent from save progress. A retry after the result screen closed must recover the same receipt. A reward animation consumes no second entitlement. Present earned items without automatically equipping them.

A Workshop Cup stores the ordered leg receipts, immutable settings and points per seat. A saved cup can resume only at the next uncommitted leg under a compatible release. A player leaving after two legs preserves already committed achievements and may abandon the aggregate cup. An unfinished cup cannot grant a trophy. A new cup uses a new event lineage without erasing best historical placement. A duplicated leg submission with a different result requires investigation before publication.

A solo or local profile can save offline. Save a new complete revision before replacing the active pointer. If storage is full, preserve the verified result and clearly identify what is pending in the current session. A guest may retain appearance choices during the session but cannot write to another person's persistent profile. A user switching accounts during results cannot redirect the original receipt.

## Merge and correction

With authorized profile synchronization merge valid achievement sets by key union. Example two devices both have the same three achievements and each adds one different key. The result is five. An arithmetic total of eight would double the shared history. Select compatible best times using actual valid records. Preserve both divergent presets with a comparison when the same name has independently changed. Resolve settings by explicit field or a documented preference, never by deleting another device's newly verified results.

A correction invalidating an event removes its support for a key only after determining whether another valid result supports it. Preserve a reason, current entitlement projection and authorized review path. A generic sign-out or synchronization outage must not retract local ownership. If a corrected profile no longer qualifies for an equipped appearance, retain the old preset as a historical choice and ask for an eligible replacement before the next restricted use.

## Profile lifecycle

Allow a player to review earned stamps, event history, cup finishes, local bests, equipped parts, controls and accessibility settings without opening online play. A profile can remove a locally stored replay independently from the corresponding verified event fact under the retention policy. A profile removal review separates local data, synchronized records, shared replays and remaining service obligations. Require deliberate confirmation of destructive actions and preserve other local seats.
