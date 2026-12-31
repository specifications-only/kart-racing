---
id: progression.practice
domain: progression
depends_on: [progression.garage, racing.ai]
produces: [practice drills, coaching and learning paths]
---

# Practice and coaching

A player can learn every core driving behavior offline in one short session. The practice mode uses the same road, chassis and handling model as competition. Place temporary colored guides, lane marks, brake zones and moving targets only in a labeled practice layer. None of these marks belongs to the competitive collision release. The player's tutorial history can suggest a next drill without locking them out of ordinary racing.

## Session model

A practice session has a course release, class, driver, local control policy, selected drill, initial pose, allowed route segment, reset anchor, scoring exclusions, assistance and a current attempt. The player can enter free drive, choose a specific gate or select a drill. A reset creates an attempt boundary and clears prior drift charge, tools, flight state, pending inputs and scoring. An optional comparison trace is read-only. A visible count-in lets the player settle controls before measurement begins.

Place drills by verified route criteria. Choose the longest eligible clear interval breaking ties by lowest station and stable edge ID. A flat straight needs low curvature and enough approach and exit clearance. A drift drill needs a consistent-sign bend with an eligible exit. If a chosen course does not have a safe fit, show the compatible recommended course or offer free drive. Do not flatten the actual road or remove a required rail to force a drill into an unsuitable space.

### Brake Box

Approach a marked stopping area with three visible distance bands and an arrival speed window. Begin measurement at the entry marker above 8 m/s. The reference exercise provides at least 35 m of usable stopping distance at Workshop speed. Mark a final 5 m target interval and the usable lateral band. Hold below 0.5 m/s for 60 ticks inside the box without leaving the corridor. A reverse correction can finish practice but is marked as a correction in the summary.

Record entry speed, first meaningful brake request above 0.2, remaining distance, peak deceleration, stopping position and qualifying duration. If the player overshoots, compare actual stopping distance against the constant-deceleration estimate v²/(2a) under the chosen demonstration deceleration. Label the estimate as instructional. A mixed surface, grade or combined turn changes actual stopping behavior. A successful stop by hitting a barrier fails the clean exercise.

### Slalom

Place five practice openings along a broad interval at least 12 m apart. Alternate targets left and right of center by up to 1.5 m while preserving full hull clearance. Each opening has a visible center and permitted lateral band of ±1.1 m. A legal forward crossing earns the next marker. Passing outside the band records a miss and keeps the exercise recoverable through retry or return to the preceding practice checkpoint. The temporary markers do not replace real race gates.

Show steering direction, turn timing and the actual center trace after the attempt. Compare a smoothed control trace with the driver's input only in a diagnostic view. Never change the accepted input while claiming that it came from the player. A controller requiring reduced steering range can use a broader instructional band under a labeled alternate exercise.

### Charged Exit

Select an approach and sustained bend with a clear exit. Ask for a hop, slide in the indicated direction, 60 qualifying ticks and a release while the road opens. Show the selected side, qualifying support, current charge and release grade. A driver failing to build charge should see the dominant reason, such as low speed, loss of support or no sustained turn. A player who reaches a higher grade meets the first target without needing to repeat a slower entry.

Record entry and exit speed, minimum lateral clearance and whether the boost was used in an eligible corridor. A boost straight into the outside rail demonstrates a late line even when the input lesson succeeded. Separate mechanical completion from a clean exit. Allow an immediate replay from the approach, a mirrored instruction where the course permits and a free-drive continuation.

### Loft and Land

Use the ordinary voluntary hop on a clear straight. Require safe takeoff, a deliberate trick edge at airborne age 4 through 18 and a valid landing. Display the input window through a stable timing band, an accessible event cue and an after-action early or late marker. A player can practice with slow presentation in a noncompetitive lesson by adjusting the simulation-to-wall-time relationship, while each simulated step stays at 1/120 s. Record the assistance and exclude the attempt from official timing.

Explain the difference between a body animation and a physical landing. The player receives a launch boost only according to the actual landing rule. A wheel touching first can take several ticks before support stabilizes. Show current loaded-wheel count and road alignment in the optional diagnostic. No artificial jump or hidden roadway impulse is needed.

### Tool Lane

Use a marked training supply that grants a specifically chosen tool after the ordinary reveal interval. Show that the pocket holds one tool, how a failed use preserves it and why a recently held button needs a fresh press. A training AI can drive an ordinary verified path for Draft Fan and Signal Kite practice. A practice opponent does not earn profile stamps or affect public rankings.

Separate trials teach each interaction. Aim a Tin Skipper forward and rearward at visible targets with a safe rail return. Place a Gum Reel and drive around it. Deflect a visibly signaled approach with Patch Bell. Learn the boost on an exit and observe its overlap with a release. Follow a moving wake until the assisted gap closes. Warn of the kite before it arrives. A player can turn off the practice objects and resume the standard free-drive rule immediately after reset.

### Gate Recovery

Start before a sequence of familiar checkpoints. Demonstrate forward crossing, reversing without earning another lap, the wrong-way warning and the recovery control. A practice-only branch can intentionally suppress a checkpoint observation to illustrate a missed gate without modifying the road geometry. Clearly label that demonstration and never present it as an ordinary competitive failure. The main exercise can instead use a stationary start facing the previous gate.

Require the player to return to a legal route, complete the next expected gate and identify the reset anchor. Display last accepted checkpoint, expected direction, temporary protection and the amount of simulated time spent recovering. A reset cannot award progress through its teleport path. Compare the pre-recovery and post-recovery route positions and explain why a return behind a previously reached mark can be necessary.

## Lesson exit and persistence

At completion show achieved mechanics, measured values, reported assist set, strongest observed improvement and a direct route to retry, the next drill or a normal event. Practice mastery is a private learning record independent from gear stamps. An unavailable save lets the player continue the exercise. A lesson left incomplete can resume at a fresh attempt without manufacturing a prior successful measurement.

An accessibility review must complete the same lessons using remapped digital input, a supported hold alternative, reduced motion and status cues independent of color. A player needing additional time can replay visual guidance at their own pace. Do not block normal entry until a lesson succeeds, and never use a tutorial result to modify an opponent's physical performance.
