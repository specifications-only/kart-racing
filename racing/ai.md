---
id: racing.ai
domain: racing
depends_on: [racing.planner]
produces: [driver controller, tactics, difficulty, AI recovery]
---

# Computer-controlled mechanics

A planning result is an intention. The controller still has to follow the selected lane through the actual chassis dynamics, recover after a bump and decide when a tool is worth using. Store the controller memory and every pending command in the replayable event state. The controller may consume a dedicated random stream for bounded tactical variation. It cannot draw from the tool award stream.

## Driver policy

|Difficulty|Decision interval|Reaction delay|Ordinary target speed fraction|Minimum traffic margin|
|---|---:|---:|---:|---:|
|Apprentice|18 ticks|24 ticks|0.82|0.85 m|
|Crew|12 ticks|12 ticks|0.93|0.55 m|
|Foreman|6 ticks|6 ticks|1.00|0.35 m|

These are initial policy values. Difficulty changes observation cadence, line choice, caution and tactical judgment. It cannot alter power, collision mass, jump height, tool statistics, off-road grip, drift thresholds, launch timing or recovery privileges. The player can select speed class independently. A Workshop-class Foreman still obeys the 18 m/s nominal drive target. A slow human cannot cause a distant opponent to stop, and a leading human cannot trigger hidden extra acceleration for the field.

At each decision boundary sample the legal observer projection and select the strategic lane, target speed, drift plan and tool posture. Queue the result for activation after the declared reaction delay. Between decisions hold the prior strategy but run the local continuous steering and drive controller each tick. A severe physical contact or immediate support loss can invalidate an unsafe action through the same mechanical guards as human input. Such invalidation cannot reveal future threats to the planner.

For a difficulty variation, select bounded changes at named sector entries through each controller's stream. An apprentice might leave an additional 0.25 m clearance, start braking slightly earlier or choose the center line over an advanced outside setup. Variations may never demand deliberate collisions, conspicuous arbitrary stopping or driving through walls. Log draw reason and actual selected option.

## Tracking controller

Use the rear axle midpoint Q=x−0.57F and the current supported heading. Select a forward target at path arc distance L=clamp(3.4+0.38×abs(vF),3.4,14) m along the chosen lane. Reduce lookahead moderately through sharp bends under the approved controller policy. A target must follow the committed branch and upcoming gate sequence. A projected point behind the kart requires heading recovery or a closer valid point. Do not seek the spatially nearest point on a different return lane.

Project target minus Q into the local support plane. Let x be the rightward coordinate and z the forward coordinate. For x²+z² above 0.01 and z positive, the curvature request is 2x/(x²+z²). The central steer angle is atan(1.14×curvature). Divide by the current actuator range and clamp to normalized command limits. At x=2,z=6 curvature is 0.10 m⁻¹ and steer is atan(0.114), about 0.11351 rad. A centered target gives zero. A mirrored target negates the result. A zero-distance or rear-facing target never creates a divide-by-zero steering jump.

A drift controller must account for the mapping between physical stick and locked side. Invert the eligible part of the slide's normalized turn function when requesting a precise bend. Release if the required curvature changes sign, the exit is clear or the risk of an outer rail exceeds the safety margin. A delayed drift press can fail on a bump. Observe actual maneuver state and continue ordinary steering if the planned drift never armed.

For forward speed error e=target−actual use proportional acceleration request 2.0e plus the predicted grade and drag compensation within the permitted range. For positive requested acceleration map the fraction to throttle using the available drive curve with a minimum denominator of 0.5 m/s². For a negative request use brake magnitude up to the tire-aware limit. Reduce throttle first within a small dead band of 0.25 m/s to avoid repeated full pedal alternation. Suppress reverse selection during ordinary braking by releasing the brake at rest unless a recovery maneuver explicitly needs it.

A driver who cannot reach the requested speed because of grip or motor limits must accept the realized trajectory. The next planner observation can adjust. Never close an error by writing velocity directly. During a flight use the same bounded air-control input and choose a valid trick edge under the ordinary window. No AI can trigger a trick before the flight would be observable.

## Passing and defending

Maintain a short-lived intent record for follow, prepare pass, pass left, pass right, yield, stabilize or recover. While following, target a gap based on reaction time, speed, braking capability and legal passing room. A faster driver considering a pass must predict both the overlap and the completion corridor. A slower driver ahead can choose a normal racing line without yielding a prescribed lane. A defender may maintain a chosen lawful trajectory but cannot repeatedly react across the full road to block a player.

Commit a pass when the maneuver has a valid lane advantage and enough time to clear the conflict. Reassess on new traffic, changing grip or tool threats. If a rival already overlaps a flank, retain clearance or reduce speed. Do not merge across the rival's predicted hull. A squeeze at a narrow bridge can require backing out and following. An AI that always abandons every pass because of one distant conflict should expose its predicted time margin for tuning.

A landing or rescue ahead creates a temporary uncertainty corridor. An opponent's brief reentry immunity must not be mistaken for a permanent empty lane. Plan to be clear before solidity returns. A parked driver can be passed within ordinary legal bounds. Repeated inability to progress enters the shared stalled logic.

## Tool tactics

- Coil Jet is useful on a straight or exit with spare traction. Compare predicted terminal speed against the next braking point. Avoid spending it in reverse or when airborne.
- Patch Bell can answer a visible warning, an approaching rivet or a likely unavoidable obstacle. A driver can mistime the response because of the declared reaction delay. It cannot preempt an unseen future draw.
- Gum Reel requires a supported drop and a plausible following opponent. Avoid dropping directly into an already protected empty branch. A tactical delay can trade defense against access to the next socket.
- Tin Skipper uses current line of sight and an estimated interception. For constant target velocity w and relative position p, solve ‖p+wt‖²=s²t² for the earliest positive t within lifetime. Reject a shot outside the available forward or backward launch direction. The projectile cannot turn toward a computed intercept after launch.
- Draft Fan needs an eligible forward wake and a safe closing lane. It cannot be activated on a rival across a bridge.
- Signal Kite needs an eligible active rival and enough pursuit time. A driver can observe the target's currently visible protection, never its future choices.

Record the tactical reason, observed threat and intended use tick. A denied action retains the ordinary tool. The next AI decision must release and repress rather than repeatedly submitting the same edge. An AI holding an unsuitable tool may still take a safe use opportunity to free the pocket, but cannot discard by editing state.

## Recovery and fairness evidence

A misaligned opponent first reduces speed and aims for an allowed route point. If blocked while nearly stationary, allow a short guarded reverse maneuver after the standard reverse-entry delay, then stop and resume forward alignment. Test the retreat corridor against nearby traffic and rails. If recovery is unsafe or the vehicle remains wedged, issue the same sustained manual rescue request available to a player. Respect the same lost time and immunity. The AI receives no forward checkpoint beyond its earned progress.

When an online player temporarily disconnects and a permitted substitute takes over, initialize the controller from the current pose, current pocket and actual route history. Do not rebuild the kart from a nominal line point. Clear old pending action edges. On return hand back at an announced boundary with no free boost or instant wheel recentering. Label the substitution in the race and result evidence.

Qualify each difficulty across all four tracks, three classes, grid positions, empty-road and congested starts, tool-on and tool-off events and several fixed seeds. Record completion, route violations, rescue count, contact rate, useful passes, braking deficits and control saturation. Test mirrored traffic fixtures. Review repeated corner failures before tuning broad difficulty percentages. Any unexplained acceleration without a corresponding contact, drive or maneuver event is a release blocker.
