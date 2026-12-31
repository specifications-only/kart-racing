---
id: racing.vehicle
domain: racing
depends_on: [world.queries, contracts.simulation]
produces: [rigid chassis, suspension, drivetrain and tire response]
---

# A tunable three-dimensional kart

Drive one rigid sprung body on four independently supported wheels. Every driver shares the same control limits. The machine pitches under braking, loads the outside tires in a bend, rolls down a bank, clears a crest and lands on the actual surface. A short contact ripples through the suspension and steering. The presentation can exaggerate bodywork flex and driver motion within the original silhouette. It cannot change the simulated tire locations, visibility-critical collision bounds or input authority.

## Reference body

|Quantity|Baseline|
|---|---|
|Mass including driver|160 kg|
|Principal moments in body axes right, up, local +Z|40, 50, 26 kg·m²|
|Overall length, width, visible height|1.70, 1.15, 1.05 m|
|Wheel mount centers at mass-center height|right offsets ±0.445 m, forward offsets ±0.57 m|
|Wheelbase and track|1.14 m and 0.89 m|
|Tire radius and width|0.20 m and 0.20 m|
|Minimum, unloaded, maximum suspension length|0.09, 0.21924, 0.26 m|
|Per-wheel spring stiffness|10000 N/m|
|Compression and rebound damping|900 and 1050 N·s/m|
|Maximum compressive load per wheel|2400 N|
|Gravity|9.81 m/s² downward|
|Steering travel rate|3.6 rad/s toward requested wheel angle|
|Ordinary speed safety ceiling|38 m/s horizontal under propulsion, with collision exception review|

On a flat surface at rest center height 0.38 m, a vertical ray has length 0.38 m, suspension length 0.18 m and compression 0.03924 m. Each wheel supplies 392.4 N. Four loads total 1569.6 N, matching gravity. Verify the neutral configuration independently before testing acceleration. A chassis that rises forever or sinks at this pose has a sign, radius or preload error.

Set wheel order front-left, front-right, rear-left, rear-right. Transform each mount by the body orientation. The reference drive uses all four wheels with equal demand weights for a level ordinary start. Front wheels steer. The rear axle supplies the reduced lateral stiffness during a commanded drift. A moving cosmetic axle, character lean or larger wheel skin uses the same hidden physical configuration.

## Support load

For a ray hit at distance d define wheel length l=clamp(d−0.20,0.09,0.26). The wheel center for display is mount−lU. For contact point p and center x, body point velocity is v+ω×(p−x). Subtract the surface velocity vₛ. With normal n and alignment a=n·U≥0.45, approximate extension speed as the relative velocity projected on n divided by a. Negative indicates compression. Use the compression damper on negative speed and rebound damper otherwise.

Raw normal load is stiffness times (0.21924−l) minus damping times extension speed. Clamp to [0,2400]. No hit implies zero load and the unsupported wheel tends to its maximum visual extension. Never use a stale tire normal to prop the body up. Apply load along n at the road contact point. Keep the actual contact arm for torque. A very deep bottom-out needs chassis collision handling in addition to spring limits. Do not increase load without bound to correct penetration in one frame.

On a paired supported axle compute a stabilizer transfer from the difference of left and right compression. Baseline stiffness 1200 N/m. If left compression exceeds right, increase left load and decrease right by the same positive amount. Clamp the transfer to preserve both nonnegative loads and each maximum. Reverse signs for the opposite condition. With one unsupported wheel disable the transfer. The stabilizer cannot add net normal load on parallel flat contacts.

For an input sample with l=0.15 and extension speed −0.20, the raw supported load is 692.4+180=872.4 N before stabilizer. At that length and rebound speed 0.80 the raw force is negative. The wheel cannot pull downward, so effective load is zero. A contact witness and a positive loaded tire are distinct facts.

## Steering and wheel frames

For nominal powered class speed V and signed body forward speed vF, define ordinary maximum central steer angle as 0.46−0.29×clamp(abs(vF)/V,0,1) radians. Multiply by filtered driver steer in [−1,1], including any published drift adjustment. Move the previous angle toward target by at most 3.6h per step. At high speed the reduced travel encourages earlier setup. No camera rotation modifies steer.

Optionally compute exact front angles for the reference turning geometry. The authoritative release uses the following Ackermann pair. For nonzero central angle δ let radius ρ=1.14/tan(abs(δ)). Inner magnitude is atan(1.14/(ρ−0.445)), outer is atan(1.14/(ρ+0.445)). Give both the sign of δ. For positive δ the right is inside. For near-zero use zero below 10⁻⁸ rad. Rear angles are zero. The maximum permitted central angle remains below the point where ρ reaches the half track.

For each supported wheel project body forward onto its contact plane and normalize to f. Set r=f×n. If projection degenerates discard tire demand and request a stability check. Rotate the tangent axes by positive rightward steer δᵢ to obtain fᵢ=f cosδᵢ+r sinδᵢ and rᵢ=r cosδᵢ−f sinδᵢ. At the contact measure longitudinal speed u and lateral speed w by dotting relative point velocity with fᵢ and rᵢ. Forward traction acts on fᵢ. Lateral damping opposes w. Do not reuse the front wheel frame at the rear.

## Driving and braking

Positive throttle T and brake B are normalized after input policy. A stationary kart in forward mode accelerates toward V. For forward speed s=max(0,vF) the whole-body propulsion demand before grip is mass times T times class acceleration scale times 9.2×max(0,1−(s/V)³) m/s². This rolls off near the target. The class speed is nominal, not guaranteed equilibrium under drag. A supported boost changes the speed reference and acceleration under the maneuver contract. Divide ordinary propulsion demand equally across all four wheels. An unsupported driven wheel loses its share. It cannot transmit force through another tire silently.

At positive forward travel braking demands 15 m/s² times B before traction, with shares 0.30 each front and 0.20 each rear. For a supported wheel direct braking opposite its measured rolling direction. Cap its magnitude by the share of mass times abs(u)/h to avoid crossing zero from braking alone. Near rest apply the brake hold controller. Throttle and brake together suppress propulsion. A held reverse request at rest enters reverse only after 36 consecutive ticks below 0.5 m/s absolute forward speed and without active throttle. Releasing brake exits reverse drive without instantly changing actual velocity. Forward throttle during backward travel brakes toward rest before ordinary propulsion resumes.

Reverse uses the brake axis for requested reverse power after entry, with 4 m/s² nominal acceleration, 6 m/s reference speed and no propulsion boost. Rearward travel keeps the steering geometry. Its yaw response naturally reverses. A reversing kart cannot trigger a forward gate merely because its front points toward the gate. The crossing and route rules use physical directed movement.

Apply mild rolling resistance on loaded wheels opposite u, bounded by 0.018 times normal load and the remaining non-overshoot magnitude at low speed. Use aerodynamic force −0.12‖v‖v in world space. At rest without drive and with supported wheels, permit a parking constraint while the brake is held. Compute tangential force needed to cancel gravity and stop residual relative motion within one step, shared by positive load. Respect the same grip ellipse. A too-steep slope may still slide. Never clamp the whole world velocity to zero on a moving deck.

## Side force and combined grip

For each tire use α=atan2(w,max(abs(u),1.5)). Ordinary commanded lateral force is −Cα with baseline C=3600 N/rad front and 3900 rear. Apply the maneuver multipliers before grip. At very low speed cap the damping contribution by a quarter of mass times abs(w)/h to prevent artificial lateral reversal. A tire moving right produces a leftward force. When a front wheel steers right at positive speed, its measured relative lateral component is initially negative, producing rightward force.

|Surface|Longitudinal coefficient|Lateral coefficient|Additional rolling multiplier|
|---|---:|---:|---:|
|Asphalt|1.55|1.75|1.00|
|Timber|1.36|1.48|1.15|
|Metal|1.31|1.40|1.10|
|Packed|1.25|1.32|1.75|
|Sand|0.80|0.93|6.00|
|Grass|0.92|1.02|4.00|

For normal load L, limits are X=μₓL and Y=μᵧL. Compute longitudinal demand D from engine, braking and rolling, and lateral demand W. For positive limits let q=√((D/X)²+(W/Y)²). Scale both by 1/max(1,q). With either unavailable axis handle that axis as zero and use a one-dimensional clamp on the other. For an unloaded tire both vanish. A kart cannot generate full cornering and maximum braking simultaneously. Surface coefficients apply to the contact patch, not to a global speed override.

At 400 N asphalt load, X=620 and Y=700 N. A requested pair of 620 and 700 N uses q=√2. Result is approximately 438.41 and 494.97 N. The combined normalized demand is one. If the same wheel touches grass the limits fall to 368 and 408. A wheel transitioning to a different material must not change its spring preload solely because the texture changed.

## Body integration

Sum gravity, aerodynamic force, per-wheel support and tire forces, bounded maneuver forces and environmental forces in stable order. For force f at p include torque (p−x)×f. Transform angular velocity and torque into body coordinates. With diagonal inertia I compute angular acceleration I⁻¹(τ−ω×(Iω)). Rotate the resulting acceleration to world space. Apply any published angular damping as a declared torque. Update velocity and angular velocity by h times their accelerations. Use the updated velocities for the proposed movement. Resolve contacts through the collision contract.

Advance rotation by the world angular displacement over each actual motion segment. For rotation-vector length θ use the unit increment with scalar cos(θ/2) and vector axis×sin(θ/2), multiplying on the world side. Near zero use the analytic small-angle limit. Normalize after segment construction and at canonical commit. Do not integrate Euler angles independently or reset pitch and roll to the road normal after each frame.

The wheel angular speed for animation follows measured longitudinal patch speed divided by radius when rolling, with a bounded additional slip cue from saturated drive or braking. An airborne wheel preserves and damps its prior angular speed. Visual spin cannot add body energy. Record per-wheel phase continuously for replay interpolation and keep decorative wheel offsets separate from the contact radius.

Log a diagnostic trace with body pose, wheel hits, spring and damping terms, alignment, patch speeds, grip limits, realized forces, net torque, requested control and saturation. A developer must be able to identify why a kart slid wide on a metal turn or lost authority over a crest without attributing it to the rendering speed.
