---
id: online.protocol
domain: online
depends_on: [racing.ai]
produces: [authoritative ticks, prediction and reconciliation, snapshot recovery]
---

# Network simulation

A session authority owns the accepted timeline. Each connected device sends normalized driver intentions and displays a predicted local kart with interpolated remote racers. The authority alone creates physical outcomes, awards tools and confirms crossing times. A local camera can respond immediately without claiming a future pickup. Release comparisons rely on accepted state, never on the client reporting its own speed, score or preferred finish.

## Time and identity

A session has one ID, authority epoch, release, event, roster, protected seat bindings and monotonically increasing simulation tick. A reconnect acquires a new binding generation for the same permitted slot. A delayed packet from an earlier session, generation or authority cannot control a new racer. An input record contains seat, intended tick, local sequence, normalized controls and the client's last applied authority position. Reject nonfinite fields, illegal combinations outside action contracts and oversized batches before use.

Estimate authority time using periodic request and response observations. Keep recent round-trip time, variation and clock-offset samples. Discard stale and impossible observations. Prefer a robust median over the recent lower-delay samples rather than one anomalous result. Use an explicit limit on correction rate for visual timers. Official decisions never follow the device clock. A high-delay client can see a delayed progress comparison with freshness reported.

Default input lead is six authority ticks. Adjust within an approved range of 3–18 ticks using measured one-way delay, variation margin and recent late input rate. A change of lead must preserve a continuous covered tick range. When increasing lead fill any gap with declared held levels without manufacturing action edges. When decreasing, coalesce future uncommitted samples consistently. Expose the current lead and late sample rate in diagnostics. A room whose actual delay exceeds the supported envelope needs a visible connection warning and a supported leave path.

## Input transport

Sample at 120 Hz. Default network packaging sends every second sample with the previous six unacknowledged samples when useful. Repeated samples contain the same event identity and normalized intent. Use independent channels for latency-sensitive commands and reliable lifecycle instructions where the selected transport supports them. Never allow a delayed cosmetic asset to block an essential state correction.

A command can arrive before the authority begins its intended step. For each seat and tick accept the first valid bound record. A byte-equivalent semantic replay is a duplicate. Two incompatible records for one seat and tick create a diagnostic and retain the first admissible record. Reject commands more than 30 ticks ahead of the authoritative receiving position by default. Reject late commands for already advanced authoritative ticks and report the accepted fallback. Do not rewind confirmed world outcomes for a late input.

At the boundary choose the accepted command or a bounded fallback. For up to six missing ticks preserve steer and pedal levels, allowing an existing drift hold without synthesizing any fresh press. Clear tool, trick and recovery activation edges. From missing tick seven through 24 ease the previous steer and throttle toward zero. Apply a gentle brake while retaining route-safe driving under the connection policy. At 25 missing ticks enter temporary stabilization. An authorized substitute can take control under the [room rules](sessions.md). No missing input extends a release boost, awards a trick or makes a kart intangible.

An acknowledgment states the highest completed authority tick, covered input range, any fallback gaps, last accepted sequence and current binding. Acknowledging a packet is different from confirming a simulation input. A client can discard sent history only after the appropriate authoritative state and replay window are safe. A confirmed crossing can precede delivery of a missing intermediate state packet. Keep result evidence separate from transient motion.

## Snapshot contract

The authority defaults to state delivery at 60 Hz or a declared lower cadence under bandwidth pressure while maintaining 120 Hz simulation. Include event ID, epoch, release, completed tick, state generation, base reference, accepted input coverage, phase and relevant state differences. A full recovery snapshot must cover every datum needed for continued local prediction, including held action state, route prefix, contact and suspension state, drift and tool timers, recovery and field object generations. Private future random draws and unrevealed tools remain authority-owned. Represent them as unresolved public placeholders until disclosure.

For a delta name a retained acknowledged base. A client missing that exact base requests a complete snapshot and never combines deltas by nearest timestamp. Apply additions, replacements, removals and generations atomically. A partial update showing a collected socket and an unawarded pocket from different states is invalid. Deliver a full baseline at join, after recovery and periodically, default every 120 ticks. A client may request an earlier baseline on a gap or incompatibility.

Encode the authoritative precision required by the recipient's role. A spectator can receive coarser motion if it cannot become a competitive replay or local prediction seed. A predicted driver needs exact canonical values for their body and compatible neighboring contacts. Quantized remote motion can differ from authority. Never silently compare a lossy public sample to a full canonical state as a proof of divergence.

## Prediction

Keep at least 240 steps of local command history and predicted states, plus the corresponding external observations. To correct to boundary k, verify the release, generation and complete base, restore the authority projection for k, retire acknowledged inputs and replay valid local intentions from k through the current prediction horizon. Reconstruct remote proxies under the declared policy and preserve authority-owned outcomes. A previously predicted hit on a remote kart is provisional. A player cannot force a collision by repeatedly presenting that prediction as an input.

When k predates available history, replace prediction with a complete baseline and re-establish the local horizon. Do not interpolate through a missed recovery or unknown lap. Discard stale provisional observations by identity. A later input from the wrong generation cannot execute after this replacement. A correction behind the latest applied authority state is retained for diagnostics only unless it supplies an independent durable observation such as a result.

For small position discrepancies below 0.25 m and angular error below five degrees, render a decaying visual offset over up to 100 ms, leaving the corrected physical state active immediately. For larger but unobstructed errors up to 2 m, use a shorter visible correction with camera continuity where safe. Snap on a different route, recovery, invalid interpolation through a barrier, excessive rotation or a larger displacement. A player must not be shown driving through a wall simply to hide a correction. Remote display uses an initial interpolation delay of 12 ticks with bounded adaptation. After 12 ticks without a newer remote sample, stop free extrapolation and show stale state rather than continuing indefinitely.

## Effect reconciliation

Identify a presentation effect by event, source object generation, accepted operation, target and occurrence. A predicted minor tire cue can be provisional. Durable awards, finish classification and public standings require confirmed evidence. A re-simulated local contact with the same identity cannot trigger repeated haptics or duplicate a tool. A discarded provisional effect can fade out. Authority corrections that remove a predicted pocket must explain the lost contest without compensating it with another draw.

For a crossing predicted at tick 5401 but actually accepted at tick 5403, keep the HUD provisional until confirmation. Replace the provisional time with the supported exact fraction. A player who appears to win during local prediction but finishes second at the authority receives the verified order and the permitted close-finish comparison. No leaderboard or progress write can depend on the discarded prediction.

## Authority continuity

The first release uses a designated simulation authority with a declared recovery mechanism. A player serving as a social room organizer is not automatically responsible for authoritative physics. If the organizer leaves, room administration may migrate independently. If the authority disappears, an approved replacement needs a complete trusted checkpoint, accepted command suffix and a strictly newer epoch before proceeding. Otherwise abort with no competitive outcome. Prevent two authorities from committing results for the same event. A partial checkpoint cannot recreate unknown pickup draws or a lost finish.
