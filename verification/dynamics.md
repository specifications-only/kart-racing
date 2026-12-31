---
id: verification.dynamics
domain: verification
depends_on: [contracts.invariants, tracks.validation]
produces: [physics reference calculations, solver comparisons, telemetry fixtures]
---

# Dynamics reference laboratory

Use an isolated noncompetitive event with explicit synthetic surfaces, deterministic commands and a complete diagnostic trace. This is a specification for independent validation. A solver that returns prewritten fixture values cannot pass. The reference computations must be separate from the production solver. Preserve every unit conversion and source witness that made the comparison meaningful.

## Straight support and pitch

Create a horizontal road with enough margin that no shoulder, gate or obstacle affects the body. Start at height 0.38 m with world-up alignment and zero velocity. The four supports have equal distances, compression and load. Independently calculate static wheel load 160×9.81/4=392.4 N. Dividing by 10000 gives 0.03924 m compression. Adding this to 0.18 m loaded length gives 0.21924 m unloaded spring length. Observe equal loads and a stable centroid over 1200 ticks with no driving input. The permitted equilibrium displacement is 1 mm and permitted residual speed 0.005 m/s for this ideal fixture.

Displace the body upward 10 mm while retaining contact and no initial velocity. Each support loses 100 N under the reference stiffness. Total spring force is 1169.6 N. Gravity exceeds support by 400 N. Initial vertical acceleration is −2.5 m/s². Before other effects the first semi-implicit step gives vertical speed −1/48 m/s and a center displacement of −1/5760 m. Check the sign and magnitude before the next damping evaluation. A second scenario at 10 mm downward displacement must begin with the opposite acceleration.

Set the center at 0.35 m above the surface and moving downward at 0.20 m/s. Every wheel's suspension length is 0.15 m and raw support is 872.4 N. At upward speed 0.8 m/s under the same pose the unconstrained result is 692.4−840<0. Require zero applied support. A wheel at full extension over a road too far below needs a miss rather than a negative force. A wheel ray grazing a nearly vertical wall must not support the kart vertically.

Apply balanced longitudinal drive at all four contact points and inspect the pitch response. Forward force below the center accelerates the body forward while transferring support rearward through the resulting orientation. A brake input should produce the opposite transient. Test left and right mirror trajectories and verify equal mean forward travel, swapped wheel loads and opposite signed yaw in the symmetric fixture. Allow the actual numerical release tolerance, then record first divergence for any qualitative difference.

## Tangent frames and friction

For a horizontal −Z road with a 10° bank, the positive right vector is (cos10°,sin10°,0) and upward normal is (−sin10°,cos10°,0). The right boundary at d=5 m lies approximately 0.86824 m higher than the centerline. Gravity projected on positive right is −9.81sin10° m/s². A kart stationary under braking needs a positive lateral tire contribution to counter downhill motion. A model treating this as a flat road will produce the wrong contact direction.

At an asphalt contact with 400 N load, limits are 620 and 700 N. Test demanded pairs (0,0), (310,350), (620,700), (1240,0), (0,−1400) and (−620,700). The first two are unchanged. The diagonal cases reduce both components by √2 with their original signs preserved. Axial overloads saturate at the single-axis bound. Now halve normal load and repeat. A normalized magnitude greater than one beyond the declared numerical tolerance is a defect. A wheel without support has zero grip even when the engine requests power.

In a separate static test measure tire lateral work against relative patch velocity. For a wheel with u=10 and w=1.5 m/s, the commanded front force is −3600 atan2(1.5,10) before combined limiting. Its lateral work rate is negative. Swap the sign of w. The force reverses while the work rate remains nonpositive. Repeat in reverse and near zero rolling speed. The minimum denominator prevents an angular singularity. The speed floor is not a substitute for the final grip and low-speed limits.

## Steering and arc following

A forward chassis at 12 m/s with a constant central angle of 0.10 rad has a no-slip bicycle reference yaw magnitude of 12tan(0.10)/1.14 rad/s. Use it as a geometric comparison after an appropriate low-demand steady state, not as an identity at saturation. The reference steering pair has the larger angle on the inside wheel. For a right turn the right wheel is the inside one. Reversing steer swaps the pair. The initial slew from zero cannot exceed 0.03 rad in a tick.

Test the AI target curvature against a local chord with right displacement 2 m and forward displacement 6 m. The squared chord is 40 m². The predicted curvature 0.1 m⁻¹ gives about 0.11351 rad. Doubling both coordinates halves the curvature. Mirroring the target reverses steering. A target coincident with the rear axle must produce the declared fallback without an invalid value. A following loop lying closer across a wall must not become the selected target.

## Passive impacts

Place two isolated bodies in a level friction-free contact experiment with collinear relative motion. Temporarily isolate the contact solver from motors and gravity using its approved test interface. Masses are equal. At speeds 10 and zero with restitution 0.18, expected normal impulse is 944 N·s and outgoing speeds are 4.1 and 5.9 m/s. Initial kinetic energy is 8000 J. Final kinetic energy is 80×(4.1²+5.9²)=4129.6 J. The difference is 3870.4 J. Repeat with reversed identities. The body labels swap but physical outcome remains equivalent.

Move the contact away from the mass centers. Independently compute the rotational contribution to inverse effective mass. Verify angular impulse equals the cross product of contact arm and impulse. A separating contact must not receive a new restitution impulse. A persistent contact below the resting threshold should not continue to bounce. A continuous sweep against a thin rail at boosted speed must produce a witness before penetration, even when both interval endpoints fall outside the rail geometry.

## Independent integration checks

Compare free-flight center positions to the discrete semi-implicit solution under gravity alone. For step count n, initial vertical speed v₀ and no aerodynamic force in the test isolator, yₙ=y₀+nhv₀−gh²n(n+1)/2. The continuous trajectory differs by gh²n/2. Do not compare against continuous exact motion with zero tolerance and misdiagnose the intentional discretization. Repeat through the ordinary solver with drag and physical landing enabled. The isolated calculation is an oracle for the integrator, not a prediction of the complete ride.

Record every tested state, expected source units, actual value, tolerance, failing feature, relevant release and whether the test used isolation or complete gameplay. Validate full races separately. A mathematical component passing in isolation cannot establish that the product wired it into the player control path.
