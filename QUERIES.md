# Build and deployment decisions

These are the default answers for a first implementation. Record any replacement in the build manifest, identify the affected acceptance checks and keep deployment bindings outside the headless contracts. An unconfigured service leaves the complete local game available. No external spending or publication is assumed.

## What ships first?

Deliver a locally installable desktop game, a dedicated headless executable that can play a recorded race, a content validator, the four original courses, eight selectable mechanics, all required accessible cues and a release verification report. Package a private service build separately for connected acceptance. A disconnected player must be able to launch after installation, select a driver and course, play a full cup, review results and return to the same profile on a later launch.

Use a native C++20 core with a stable versioned boundary to a Godot 4 desktop client as the default engineering choice. Use engine scenes for presentation, input adapters and menus. The headless executable links the same transition code and numerical tables. Keep engine physics callbacks out of competitive state. Pin the exact engine, extension interface, compiler, flags, numeric profile and asset importer revisions before accepting a replay. A different stack can implement these contracts if it passes the same cross-runner tests.

Target Linux x86-64 for the first reproducible reference build. Record the exact operating system, graphics backend, CPU, RAM, GPU, display mode, controller models and driver revisions of the test machine. Measure one 1920 by 1080 view and four 960 by 540 views on that output. Include keyboard and gamepad navigation from cold launch. Verify four independent physical pads before advertising four-seat support. Capture input-to-display latency with the production renderer. An offscreen benchmark alone cannot settle the responsiveness decision.

Keep the formal scope at invariants. Use Lean 4 for an optional machine-checked model of route evidence, effect deadlines, resource conservation and settlement idempotence. Record the mapping from abstract state to executable checkpoints. Mark unproved obligations individually. A proof about exact arithmetic needs separate numerical compatibility evidence for real devices.

## Where does state live?

Use the operating system's private application data directory under SwitchyardRally. Keep versioned local profiles in an embedded transactional database, immutable recordings beneath replays, temporary install generations beneath staging and opt-in diagnostics beneath reports. Store a relative content identifier in a save. Installation paths and controller device handles can change between launches. Keep local profile export distinct from account tokens, diagnostics and network traces. Verify storage exhaustion, denied access, schema downgrade and interrupted migration on a disposable copy.

Default recurring infrastructure cost is zero. Use local processes on loopback for connected development with a real database, object directory and authoritative room runner. Assign separate service identities even on a shared host. Make it possible to terminate the room process without terminating the client or erasing its local profile. Validate a network race between distinct clients using independent profiles and measured delivery impairments.

For an approved external pilot, default to a single regional Linux host on the operator's existing provider with an isolated PostgreSQL database, private S3-compatible object storage for recordings and an in-memory directory for room discovery. Persist outcome evidence before acknowledging settlement. Room directory eviction may require rediscovery. It must never erase durable event results. Take daily encrypted backups and test a restore into an isolated environment before opening enrollment. Confirm the region, operator, recovery window, retention and support channel at release review.

Set RALLY_ORIGIN to the approved HTTPS origin and RALLY_ROOM_ENDPOINT to the authorized game endpoint. Without these values, disable public discovery and explain how to return to local play. Supply an approved domain, certificate management plan and per-month currency ceiling before provisioning. Include compute, traffic, backups, logs and retained recordings in the estimate. Disable new admissions before a forecast breach and preserve ongoing settlement. No domain or billable infrastructure is allocated by this specification.

## Which identity and secrets are required?

Local seats use local profile IDs or temporary guest identities with explicit storage choices. A connected profile uses an approved OpenID Connect issuer with authorization code and PKCE through the system browser. Register the exact redirect URI for each supported desktop build. Use separate issuers or client registrations for test and release. The installed client is public. Store renewable authorization only in the platform credential store. Never embed a confidential service credential in game content.

|Deployment value|Owner and purpose|
|---|---|
|RALLY_OIDC_ISSUER, RALLY_CLIENT_ID, RALLY_REDIRECT_URI|Approved public identity configuration in the client manifest|
|RALLY_AUDIENCE|Expected service audience checked by the account boundary|
|RALLY_DATABASE_URL_FILE|Service-only reference to a restricted database credential|
|RALLY_OBJECT_ENDPOINT, RALLY_OBJECT_BUCKET|Private recording store location for the service|
|RALLY_OBJECT_CREDENTIALS_FILE|Restricted storage identity when a managed service identity is unavailable|
|RALLY_ROOM_IDENTITY_FILE|Dedicated authority credential for room registration and result submission|
|RALLY_RELEASE_KEY_FILE|Isolated release job reference for approved package signing|

Use restricted service mounts under /run/secrets/rally/ for file references. Keep actual values out of examples, fixtures, client manifests, logs, exports, screenshots and source control. Exercise replacement credentials and expired sessions against the test environment. A service without its required identity must remain unavailable and surface its readiness failure to the operator. A driver who cancels browser consent returns to the same local menu without changing profile ownership.

## What data and integrations are real?

The release consumes validated original course geometry and collision, approved art and motion, genuine driver inputs, declared AI commands, authoritative events and actual saved state. Import the supplied GLB with documented units and pivots. Verify the other mechanics and vehicles have production assets with equivalent gameplay clearances. Record source, license, permitted distribution, author, revision and export settings for each asset. Supply original nonmusical effects where required. Exclude music and third-party game assets.

Connected mode uses authenticated account, room, evidence, profile and replay services. No external race feed, map provider, advertising SDK, payment service, social contacts import or inbound webhook is required. Diagnostics stay local unless the operator supplies an approved destination and the player enables the corresponding collection. Define deletion and retention behavior before sharing recordings outside a device.

Production packages must exclude mock responses, synthetic account fixtures, scripted victories, dummy leaderboards, forced tool outcomes, test login bypasses and placeholder result services. Inspect both the final package and runtime routing. An empty account must show an empty history. A lost service must produce the actual degraded state. Built-in AI opponents are ordinary game participants and retain their identity throughout results.

## What demonstrates delivery?

Supply the installer path, executable and validator invocation guide, build manifest, release identifiers, asset inventory, compatibility matrix, performance captures, replay differences and known limitations. Document a clean uninstall that preserves saves by default and a separate confirmed profile deletion path. Record any missing hardware tests as launch limitations.

On a clean machine install from the release package. Block outbound connectivity, create a profile, select Pippa, drive Lantern Quay, save a legal timed lap, reload it and verify the recorded crossing. Run a local shared event through controller loss and recovery. Finish the cup and confirm one durable result after restart. Run the same evidence through the headless executable. Repeat the accessibility review at the smallest supported split view.

For a connected release additionally supply the live URL and region, identity registration evidence, restore report and operating contact. Join two real clients, interrupt one connection, verify the relevant assistance disposition, reconcile the result twice and inspect the single durable outcome. Withdraw access and confirm the local game remains playable. Publish only the modes whose corresponding [acceptance checks](verification/acceptance.md) have passed.
