---
id: racing.planner
domain: racing
depends_on: [racing.rules]
produces: [line candidates, corner speed envelope, anticipated conflicts]
---

# Planning a driveable line

A computer opponent reads the same published road and controls the same four tires as a player. Its planning layer chooses where to drive and how early to slow down. Its actuation layer turns that plan into ordinary driver commands. No code can rotate a competitor directly onto the racing line, restore speed after a collision or teleport it forward to keep a player company.

## Route samples

For each legal main route and compatible branch, construct an ordered station sequence with spacing no greater than 2 m. Insert samples at surface changes, gate positions, narrowings, curve extrema of interest, tool rows and every junction. Preserve the true arc-length increment between consecutive samples. Store center, tangent, right, support normal, signed plan curvature, grade, usable lateral interval, guardrail proximity, surface coefficients, view confidence and next legal routes.

A candidate lane center must keep the vehicle's full projected width and a configurable margin within the intended corridor. Approximate the required lateral half-span for relative heading θ by 0.575 abs(cosθ)+0.85 abs(sinθ). Include steering uncertainty and motion over the next reaction delay. For the ordinary nominal planner add at least 0.30 m on either side. A larger reserve is useful near a rail. A racing line may use the main road only by default. A supported runoff can be a recovery route with an explicit penalty.

At each station form the center lane and offset candidates at normalized lateral positions −0.8,−0.4,0,0.4,0.8 of each side's safe half-width. Insert a candidate at the exact approach to a preferred tool socket only when it satisfies physical clearance. A narrow interval can collapse several candidates. Deduplicate them by actual position before building transitions. A zero-width legal corridor requires a specific single-file policy. A negative clearance is an invalid route, not a prompt to shrink the kart.

The AI is allowed to know the static course. It cannot see a future remote input, the unrevealed content of another racer's pocket, a future random stream or the result of an uncommitted authority correction. Expose current traffic through a declared observation horizon and reaction delay. A tool pickup can be targeted by its visible availability and legal position. The awarded tool is unknown until the ordinary rules reveal it.

## Candidate curves

Select a maneuver horizon between 16 and 50 m, increasing with speed. A desired change from current lateral d₀ to target d₁ over distance H can use a quintic blend p(z)=10z³−15z⁴+6z⁵ for z in [0,1]. Position is d₀+(d₁−d₀)p(z), with zero slope and second derivative at both ends. A kart already moving laterally needs a matched initial derivative or an explicit stabilization segment. One extension adds Hs₀(z−6z³+8z⁴−3z⁵) where s₀ is the measured bounded lateral slope. This term begins with derivative Hs₀ in z and returns to zero position, slope and second derivative at the far end.

Evaluate the candidate in the actual banked world frame and estimate curvature from neighboring samples. For three distinct noncollinear plan points a,b,c, unsigned circumcircle curvature is 2 abs(cross2(b−a,c−a))/(‖b−a‖‖c−b‖‖c−a‖). Use the established turn sign. If a pair coincides reject the candidate or remove the duplicate. A nearly straight configuration uses zero curvature under the numeric tolerance. Evaluate intermediate samples where required to avoid missing a sharp local wiggle.

Reject a candidate if its swept kart leaves the legal corridor, crosses a closed rail, takes a forbidden junction, conflicts with a mandatory gate or requires prohibited steering reversal. Reject unsupported leaps between close parts of a folded track. A late tool incentive cannot outweigh a hard geometric constraint. Preserve at least the current legal lane where feasible. If no legal candidate survives, transition to controlled braking and recovery planning.

## Corner and stopping limits

On a level turn with absolute curvature k and lateral acceleration allowance a, an initial speed limit is √(a/k) for k>0. An ordinary reference uses a=0.85μᵧg before difficulty and safety adjustments. For a 12.24 m asphalt radius with coefficient 1.75 this gives approximately 13.36 m/s. A 26 m/s class target is therefore insufficient guidance at the tightest apex. Slow down before the turn rather than increasing steering indefinitely.

For a banked candidate compute signed rightward lateral acceleration demand at speed v from its actual spatial curvature vector projected onto the road right. Subtract gravity projected onto that direction. With gravity vector G=(0,−9.81,0), tire demand along R is (v²K−G)·R where K is the derivative of the unit path tangent with respect to physical distance. Predicted normal load per unit mass is (v²K−G)·N. A crest with very low or negative predicted support requires an airborne review or a slower line. A useful bank can reduce required lateral tire force. An adverse bank can increase it.

Test candidate speeds from zero to the allowed maximum at 0.5 m/s spacing. Use the highest contiguous feasible speed from the operating interval under the declared safety factors and refine the first unsafe boundary by bisection. Feasibility includes support threshold, available lateral grip, steering limit and current surface. A steep severe bank may make a very slow candidate require correction. If the feasible interval does not include the operating region, mark the line uncertain and use a conservative tested fallback. Do not assume feasibility across disjoint intervals merely because one high speed passes.

For adjacent samples i and j separated by physical distance Δs, the reverse braking pass limits vᵢ to min(localLimitᵢ,√(vⱼ²+2aBrakeΔs)). Use a positive conservative deceleration reduced by downhill gravity and remaining tire capacity. The forward pass limits vⱼ to min(vⱼ,√(vᵢ²+2aDriveΔs)). Use conservative available engine acceleration and slope. A 20 m/s entry braking at 10 m/s² toward 10 m/s requires 15 m under this model. Add reaction travel and controller margin before choosing the brake point.

On a loop initialize all local limits, repeatedly traverse the wrap edge and enforce the constraints until changes are under 0.01 m/s or the iteration budget reaches twice the sample count. Use squared speed and exact nonnegative bounds to avoid an acceleration round-trip increasing an existing cap. With fixed edge allowances, the inequalities on squared speeds are upper-difference constraints with nonnegative weights. Relaxation can only lower caps. A shortest constraint path does not require a positive-cost cycle. If a more elaborate candidate uses speed-dependent allowances, re-evaluate conservatively and qualify by actual driving tests.

## Traffic cost

Predict other racers over a bounded horizon using observed velocity, road direction and capped acceleration uncertainty. For relative displacement p and velocity v, closest approach over [0,T] occurs at clamp(−p·v/(v·v),0,T) for positive squared speed, otherwise at the current separation. Use full 3D distance and deck connectivity. Two karts at identical map coordinates separated vertically by a bridge are not necessarily traffic conflicts. Expand the estimated body by reaction and orientation uncertainty. Re-evaluate after a significant change in motion.

A hard conflict in the next reaction interval requires emergency braking or a physically feasible alternate line. More distant conflicts add cost. Penalize a pass with no safe place to merge, insufficient clearance near a railing, a likely lateral crossing or a narrow gate at shared arrival times. An optional player-facing steering suggestion must not assume another human will yield. Preserve a gap and an escape lane where possible.

For each eligible candidate compare predicted elapsed time, minimum clearance, speed deficit, lateral effort, risk and tool value in a declared scoring unit. A reference score in seconds is travel time plus 0.12 times total absolute steering change in radians plus 0.25 for each predicted close encounter and 0.35 for substantial runoff, minus at most 0.20 for an available desirable pickup. Weighted penalties can vary with difficulty. Break equal scores by preserving the current lane, smaller absolute lateral target then lower candidate ID. Require at least 0.08 seconds expected improvement before changing an otherwise valid committed line. This hysteresis avoids oscillating between nearly equal tool sockets.

## Publication diagnostics

Expose a developer overlay showing sampled curvature, grip, target speed, local braking horizon, steering target, legal lateral band, predicted traffic envelopes, rejected candidates and final score breakdown. A diagnostic replay should reproduce each strategic selection from the exact observed state. It must never depend on subsequent render frames. For every published course compare planned speed against actual stopping and turning under all three classes, including transitions onto timber, metal or packed road and simultaneous approaches to the sharpest gate.
