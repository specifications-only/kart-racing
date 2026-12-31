---
id: racing.maneuvers
domain: racing
depends_on: [racing.contacts]
produces: [drift charge, hop and landing, assistance, speed effects]
---

# Learning to carry speed

The primary skill is to choose entry speed, briefly unweight the chassis, settle into a controlled slide and release stored acceleration on a safe exit. The same inputs apply to every character. Provide clear charge information through the HUD and kart response. An inaccessible color difference, camera tilt or hidden engine timing cannot be the only cue.

## Launch

During the final countdown sample throttle continuously. A fresh press crossing 0.7 inside the last 24 ticks before launch, held through the signal without brake or an earlier continuous high-throttle interval in the last 60 ticks, grants a 42-tick launch boost. Require a fresh low state below 0.2 before arming. An early held throttle yields an ordinary start. Do not stall a novice or move the kart before the signal. A mistimed press can still request ordinary throttle on the first racing tick.

For an assisted start initially suppress any boost eligibility tied to synthetic throttle. A manually timed press can qualify if the selected assist rules explicitly retain that feature. Show timing practice through a visible countdown and a post-start diagnostic. A replay must contain the pre-launch sample history needed to reproduce the decision. A start at tick zero can use countdown-local negative offsets without placing any official racing duration before zero.

## Drift state

|State|Entry|Exit|
|---|---|---|
|Ready|No active hop or slide, cooldown clear|Accepted drift press or ordinary driving|
|Hop|Eligible grounded press|Landing, cancellation or safety recovery|
|Armed|Desired direction selected during the hop|First stable contact with drift held|
|Slide|Sufficient support and speed|Release, interruption or timeout|
|Cooling|Stored charge spent or invalidated|Return to ready after required cooldown and button reset|

An eligible hop requires at least three positively loaded wheels, approved drivable surface beneath the center, forward speed at least 5 m/s, upright alignment U·N≥0.75 and no active rescue or disabling impact. Require at least 90 ticks since the preceding accepted hop. A press while ineligible can buffer for up to six ticks while held. It cannot survive recovery or a phase change. Reject repeated rising edges while the same hop is active.

On acceptance add 2.1 m/s along the normalized load-weighted support normal relative to the road, limiting the resulting upward component to 2.7 m/s. Do not reduce an already greater upward speed. The launch is a single center-of-mass impulse under the ability rule. Do not set the vehicle's height. Suspension unloading, gravity and actual road intersections determine the flight. Record the original ground frame, steering side, takeoff speed and tick. A light tap can hop without initiating a slide.

Select right for steer ≥0.30 or left for ≤−0.30 on the accepted hop or while armed before landing. Lock the first chosen side. A neutral hop remains neutral until a qualifying steer sample. On the first landing with at least two loaded wheels in the accepted corridor, enter slide when drift remains held, the side is set and forward speed is at least 5 m/s. Otherwise return to ordinary driving. A launch unable to clear the road can still settle into the slide after a bounded 12-tick support grace. An airborne interval exceeding 96 ticks cancels drift arming.

## Slide control

Let s be the locked sign, a normalized steering request and b=s×a. Map central steering intent during a slide to s×clamp(0.52+0.48b,0.04,1). A driver steering into the bend tightens the line. Countersteering opens it without switching drift side. Multiply the ordinary travel cap by 1.12 and clamp the absolute angle to 0.50 radians. Preserve actuator slew. Change rear lateral stiffness to 62% of ordinary and rear lateral grip to 78%. Retain normal load dependence and longitudinal braking demand.

Use a bounded yaw-rate helper to keep the slide readable. Compute the nominal signed rate r₀=u tan(δ)/1.14 for current forward speed u and central angle δ. Cap the requested magnitude to min(1.85,1.15μg/max(u,4)) using mean loaded lateral coefficient μ and g=9.81. Let target be the signed clamped rate. Apply torque about −U with signed magnitude clamp(95×(target−actual),−85,85) N·m scaled by the fraction of wheels carrying load. This helper affects angular motion only. It cannot translate a kart into the ideal line or guarantee a corner.

At each completed eligible slide tick require at least two positive loads, forward speed ≥5 m/s, correct route, center on eligible pavement and a turn toward the selected side with signed yaw rate at least 0.15 rad/s. Increase charge by one integer tick up to 270. Early slide entry may therefore spend several ticks before meaningful charge. A half-turn in place, a wall grind or holding a button along a straight cannot earn a full release. Disable accrual when touching a rail with sustained pressure. After 12 consecutive unqualified ticks decay charge by two per further tick. After 60 consecutive unqualified ticks cancel the slide. A loss of support shorter than 18 ticks can retain the slide without accrual. A longer airborne interruption cancels it.

|Eligible charge at release|Grade|Requested powered interval|
|---|---|---:|
|0–59|None|0 ticks|
|60–149|One|48 ticks|
|150–269|Two|84 ticks|
|270|Three|132 ticks|

A release edge at the opening of a tick uses charge accumulated through the previous completed tick. An interruption caused by a disabling impact, recovery, reverse selection, prohibited cut or event completion resets the state with no release boost. Begin a new drift only after button reset and the hop cooldown. Use distinct count marks and visual intensity for each tier. A player must be able to release one tick below and at each threshold and see different results.

## Trick and landing

A voluntary hop or genuine crest departure can open a trick opportunity. Define airborne age as the number of consecutive completed ticks with no loaded wheels since the last supported driving state. Accept a fresh trick press at ages 4 through 18 inclusive when the kart had forward speed at least 7 m/s at departure, is on a legal trajectory and is outside recovery. Permit one accepted trick per flight. A held button before departure does not qualify. A visible timing cue must be available without strobing or camera roll.

An accepted trick requests a bounded character animation without forcing a full physical chassis flip. Maintain the chassis orientation under its actual angular dynamics. At first landing inspect support alignment, route, impact and elapsed flight. If at least two wheels recover contact within six ticks of first touch with U·N≥0.70, forward speed at least 4 m/s and no disabling impact, grant 30 ticks of landing boost once. Otherwise show the missed landing and return to control. Repeated suspension chatter cannot create a second award. A new eligible flight requires at least 18 consecutive stable supported ticks after the previous landing.

A natural airborne segment follows gravity and the collision solver. Apply bounded angular stabilization toward the last valid support up followed by the best nearby legal landing normal. Use torque proportional to U×N with gain 140 N·m and damping 24 N·m per rad/s on angular velocity orthogonal to N, capped at 120 N·m. Allow pilot yaw torque up to 20 N·m with steering. No airborne tire force, steering teleport or hidden lift is permitted. A presentation-specific trick flourish must not move collision witnesses.

## Propulsion effects

Represent a powered interval as source, inclusive start and exclusive end tick. A launch, drift release, clean trick or Coil Jet can overlap. Use the greatest active speed multiplier, never multiply sources. Launch and trick use 1.10, grade one 1.12, grade two 1.18, grade three 1.25, Coil Jet 1.28. Each interval retains its own expiration. A weaker effect still active after a stronger one expires resumes with its original remaining time. A repeated activation of the same source keeps the later absolute ending time, without adding the previous unused duration.

During an active effect, replace V with the powered reference and add up to 7 m/s² of motor acceleration demand scaled by throttle, contact drive shares and max(0,1−(s/Vpowered)⁴). All tire limits still apply. On effect expiry retain actual velocity. Drag, rolling, braking and subsequent control bring the kart back toward ordinary speed. A tool never instantaneously erases reverse or sets a guaranteed absolute speed. A disabling recovery cancels powered intervals. Apply the 38 m/s horizontal safety limit only to excess propulsion-induced acceleration, retaining vertical velocity and treating exceptional impact overspeed as diagnostic evidence.

## Assists

Available independent assists include automatic throttle during active forward racing, steering softening near an edge, suggested braking and optional actual braking. Automatic throttle yields to brake, reverse, menu loss and recovery. Steering help predicts the center's lateral position 0.35 s ahead in the current permitted corridor. Begin correction when predicted clearance to a drivable edge falls below 1.0 m. Add at most 0.25 normalized steer toward the interior, tapering to zero at the threshold and never crossing into an unapproved branch.

Brake assistance uses the upcoming legal speed envelope and requests only the braking amount through normal tire forces. Driver brake can exceed that request. A braking suggestion changes only the HUD. Offer full remapping, drift hold or toggle and configurable steering sensitivity. Record the explicit effective assist set at event creation. A player-changing setting in an eligible solo trial requires a fresh run where the comparison class changes. Reduced motion, high contrast and control remapping without added mechanical help do not change performance class.
