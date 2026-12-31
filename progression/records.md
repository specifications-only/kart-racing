---
id: progression.records
domain: progression
depends_on: [progression.garage, online.sessions]
produces: [time trial evidence, replay playback, leaderboards and ghosts]
---

# Records and ghosts

An official result records facts about an accepted event. A replay is a reproducible account of that event under its original release. A ghost is an optional noninteractive projection of a verified trajectory. Deleting a large replay need not remove the small fact that the player once completed a race. A missing or incompatible ghost cannot prevent another time trial.

## Record classes

A board key includes course gameplay release, lap count, speed class, mode, start policy, competitive handling release, assist category and applicable timing policy. A global submission also requires a supported verification environment. Separate complete standing-start time, qualifying flying lap and sector references. Do not compare a short practice segment with an uninterrupted timed lap. A record can be kept locally when no public board exists.

For the initial pure trial class require a standard three-lap standing start, no tool objects, no physical opponents, current route integrity and no active steering or braking assistance. A separate assisted class can accept the specifically declared assist set including automated throttle. Visual accessibility preferences, camera motion reduction, remapping and spectator settings cannot disqualify a record where physical control authority is unchanged. Show the exact classification before launch and when settings change.

An ordinary verified trial completion can remain valid for personal progress while its clean-lap eligibility differs. Exclude from clean comparisons any lap containing a recovery, invalid shortcut, reset, missing replay evidence or unsupported physical correction. A pause under the local rule preserves elapsed simulation time but marks the run as local-only when public rules require uninterrupted timing. A network spectator cannot convert a private trial into a public result automatically.

## Recording

Store a header with event and release identities, course control release, canonical initial state reference, roster, seed, input mapping version, assist policies, class, tool table, numeric profile and start timing. Record normalized command changes per seat with absolute tick or positive run length. For a held command lasting N ticks expand to exactly N ticks with edges derived once. Keep single-tick edge events distinct from repeated levels. Include accepted authority substitutions, phase changes, fallback decisions and all exceptional outcomes that affect replay.

Emit a complete seek checkpoint every 600 ticks by default and at a discontinuity requiring a reliable restart. Include authoritative physics body and wheel state, timers, gate cursor and arm history, lap records, random streams, active tools, unresolved contact state, AI memory, accepted commands through the previous tick and current authority epoch. A presentation-only capture can store fewer fields but cannot serve as an exact replay source. Preserve the distinction in the replay library.

A checkpoint at boundary 1200 covers effects from steps 0 through 1199. Seeking to boundary 1275 requires restoring that checkpoint and running 75 steps starting with command tick 1200. A command already held at boundary 1200 should not create a new rising edge. Test a drift hold, a pending recovery and a tool activation directly across this boundary.

Choose a replay size budget and retention policy before recording. If the full replay cannot be retained, preserve authorized result evidence and a smaller trajectory where permitted. A publicly verifiable attempt requiring a full command transcript becomes ineligible when that transcript is unavailable. Show the reason before deleting the last necessary evidence. A corrupted section reports the affected time range. Never fill missing competitive commands with a guessed ideal trajectory.

## Reconstruction

A viewer loads the exact compatible release, validates record consistency, restores the nearest prior checkpoint and advances to the requested boundary. Replay playback speed changes how quickly presentation consumes recorded ticks. It never increases the physics timestep. Reverse scrubbing can re-seek from earlier checkpoints instead of trying to invert dissipative collision physics. A camera change is local. A replay cannot issue matchmaking commands, enter a pickup contest or create progression.

Compare reconstructed states against authoritative checkpoints. Require exact discrete state and the release's declared numeric equivalence. If a numeric difference affects contact order, lap credit, tool outcome or timing, mark the replay incompatible for authoritative reconstruction. Where allowed, offer a labeled trajectory-only viewer from approved samples. Preserve the actual event release and the reason a live reconstruction is unavailable. A new release with a similar-looking course cannot substitute its geometry silently.

Store replay bookmarks by event identity, boundary tick, optional within-step fraction, subject seat and authorized note text. A replay editor can mark a segment for private comparison without changing accepted command history. Any explicitly edited demonstration must be labeled noncompetitive. It cannot be uploaded as an original verified run.

## Ghost sampling and playback

Generate a ghost from the accepted solo trajectory or an authorized practice reference. A ghost sample includes tick, position, orientation, wheel pose, driver presentation state and continuity marker. Sample frequently enough to meet spatial and angular tolerances, with additional samples immediately before and after sharp turns and discontinuities. The initial implementation stores at least 30 samples per second plus contact and gate evidence. Interpolate only within a continuous segment. Preserve the original time at a pause or reset.

A ghost occupies no collision mask, seat in the timing field, tool socket, target list, AI obstacle or authoritative visibility query. It cannot contribute a draft wake. A player can select translucent body, outline, trajectory ribbon, marker or hidden presentation subject to the approved viewer. The player's own kart and route signs remain legible when the ghost overlaps. A ghost going through the camera should fade without affecting recorded motion.

Compare time at the same verified gate identity or at a supported monotonically increasing route segment. For an arbitrary station within a clean sector identify its first valid forward crossing in the reference and interpolate its time using the recorded path. A reversal, rescue or invalid route can make the comparison ambiguous. Fall back to the most recent common verified gate and label the metric accordingly. Never treat elapsed-time distance from the reference as equivalent to a timing advantage around different lines.

A player reaches a gate at elapsed 23.420 seconds against a compatible reference of 24.100. Define signed delta as current minus reference, here −0.680 seconds. Provide a visible ahead label and a non-color cue. At 45.125 against 44.900 the player is 0.225 behind. A missing sector, different route release or different comparison policy produces an unavailable indication. Do not show zero as a placeholder.

## Personal and shared records

A new eligible result replaces a personal best only on an improvement in exact official units. Equal official units preserve the existing primary record and can retain another replay as an alternate reference. A leaderboard sorts by official units, then supported tie presentation and stable entry ID for deterministic pagination. Show equal performance as tied where the board policy calls for it. A race placement tie-break based on previous gates need not become a public time-trial tiebreak.

A submission names the evidence release and original owner. Require current audience permission, eligible run and a verification receipt. While verification is unavailable preserve local results and queue only an authorized submission. Display pending, accepted, ineligible or review status. A retry of the same accepted record cannot create another placement. A corrected or withdrawn result updates eligible projections and retains a permitted history. A player can keep a local ghost without consenting to expose it to other players.

A public ghost download must contain only the allowed trajectory and appearance references. Exclude private account identifiers, raw device diagnostics, private room data, conversation and unpublished development fields. When a player removes sharing, revoke future access under the service policy. Do not claim already transferred external copies can be recalled without evidence. A blocked player interaction must follow the same audience policy used by the rest of the service.
