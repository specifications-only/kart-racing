---
id: tracks.validation
domain: tracks
depends_on: [tracks.cup, racing.rules, racing.items]
produces: [route measurements, geometric admission tests, playable course acceptance, regression fixtures]
---

# Certifying the cup roads

The [four route tables](cup.md) are the authored input. The [course compiler](../world/course.md) produces physical geometry. The following checks let another team independently calculate expected distances, detect a wrong axis or curve parameterization and decide whether a version is ready to drive. A rendered flyover alone cannot demonstrate that the collision road admits the declared grid, pickup rows, reliable gate detection or stable reentry.

## Reference measurements

Reference inputs use all submitted millimeter controls and the complete cyclic neighborhood. For each cubic integrate from zero through one. Compute a lower bound as chord length and an upper bound as control polygon length. Subdivide at one half until the sum of local uncertainties is under a millimeter for the lap. Split the initial budget evenly among spans, then halve each allocation at each split. The following intervals round the observed numerical bounds outwards to one tenth of a millimeter. An implementation requiring certified arithmetic must also account for floating evaluation error.

|Circuit|Knots|Length bracket m|Largest split depth observed|Gates including start|Sockets|
|---|---:|---|---:|---:|---:|
|Lantern Quay|13|906.1015–906.1022|10|6|12|
|Kiln Steps|16|1063.8456–1063.8463|10|8|15|
|Kiteworks Ridge|18|1231.3131–1231.3137|11|9|18|
|Tidal Foundry|18|1127.9224–1127.9230|10|9|18|

As a separate numerical check, take 512 equal parameter intervals on every span, including the closing chord to the first knot. The polyline lengths should be approximately 906.102, 1063.846, 1231.313 and 1127.922 m respectively, to the displayed precision. A polyline underestimates the curve length. If its value is outside the narrow subdivision bracket, compare its own convergence with a finer polyline before diagnosing the route. Require an independently refined length consistent with the bracket. Record both the approximation method and the actual uncertainty.

For the first Lantern Quay span the world control points are (0,0,0), (0,0,−23.333), (−4.167,−0.167,−48.333) and (0,0,−70). The entry tangent points directly along −Z. At parameter 0.5 the world position is (−1.562625,−0.062625,−35.62475) m. The centerline goes slightly below the origin height before rising. Use the curve itself for that small dip. A flat road decorated with a moving background fails the check even if the minimap looks exact.

The release has 65 distinct knots, 32 unique mandatory gate identities across the four scoped routes and 63 distinct item socket positions. The same G0 identifier used on another track belongs to that track's own revision. A race with items disabled admits none of the socket interactions. It retains identical road intersections. For three complete traversals of Lantern Quay the geometric centerline reference is approximately 2718.31 m. An actual driver's traveled distance differs with grid offset, racing line, slides, jumps and recovery. Distance traveled cannot establish a lap count.

## Differential inspection of turns

For each span differentiate the actual Bézier controls. In east and north map coordinates define horizontal speed per parameter h=√(E′²+N′²), grade H′/h and plan radius h³/|E′N″−N′E″|. Treat a zero curvature numerator as a straight segment if h is nonzero. A zero horizontal speed is an authoring error for these tracks. Evaluate both incident second derivatives at knots because a continuous tangent does not imply continuous curvature.

At 512 samples per span excluding the right endpoint, with the next span supplying its own left endpoint, the following values are useful comparison points. They are sampled diagnostics. They are not lower or upper bounds on the entire continuum.

|Circuit|Smallest sampled plan radius m|Largest sampled absolute grade|Minimum sampled outer-strip forward ratio|
|---|---:|---:|---:|
|Lantern Quay|25.64|0.0338|0.631|
|Kiln Steps|13.97|0.0898|0.365|
|Kiteworks Ridge|12.24|0.0890|0.351|
|Tidal Foundry|13.11|0.0713|0.318|

For the last column, evaluate outer edges E±=C±(W/2+2)R using the banked right vector R and unmodified reference cross section. For each adjacent pair, including the seam, project the edge displacement onto the unit centerline tangent at the later sample and divide by the actual centerline chord length. Take the smaller result over both edges and all pairs. A negative value indicates travel reversing along a sampled strip. A small positive value motivates finer inspection of the inner bend.

An earlier, tighter final yard configuration demonstrates the risk. A turn with a plan radius near 6 m cannot support a simple inward offset exceeding 6 m on a horizontal circular section. In a constant-radius horizontal turn a parallel inner arc at offset d has radius r−d. At d=r the arc collapses. Beyond it the signed direction reverses. A centerline can therefore be regular while its shoulder folds. The submitted routes require examination through the outer attachment at half width plus the full two-meter shoulder.

For admission, bind the actual ring mesh and inspect every adjacent pair of cross sections. Check positive orientation, no crossing of the connector edges, continuous center and compatible normals, legal widths and surface identity at each transition. For every pair of spatially nearby, topologically nonadjacent triangles test actual intersection and minimum vertical clearance. Classify shared vertices and edges using authored adjacency. Do not ignore the entire preceding or following span because it shares a knot with the candidate.

Use interval or conservative subdivision bounds on each smooth strip to test that its differential forward component stays positive, including between sampled positions. At discontinuities of width or bank derivative use one-sided limits. When derivative bounds contain zero, subdivide until resolved or reject as uncertain. Record the tightest location with its course, span, parameter, side and physical offset. A small mesh chord tolerance does not prove the absence of a normal inversion.

## Starting poses and gate sweep

Construct every starting row by wrapping the negative centerline station. Place each chassis using the actual banked frame and road contact. On a straight horizontal cross section a 1.15 m wide kart at lateral ±2 m has an inner clearance of 1.425 m from centerline, leaving 2.85 m between the two nominal bodies. Five meters of row distance minus 1.70 m gives 3.30 m longitudinal separation on a straight. These arithmetic checks are only a first filter. Confirm actual oriented hull separation, all wheel supports and clearance to the first gate for every start pose.

Test a stopped vehicle whose nose projects through the gate before the timed reference point crosses. The race clock and lap guard use the official point. Move the official point from −0.8 m to +0.2 m signed plane distance in a synthetic sweep. The linear crossing fraction is 0.8. Verify the crossing lies inside the lateral and vertical opening on the correct route. Repeat with the same signs on a nearby nonmember road, with reversed direction and with the final point exactly on the plane. The latter case must be consumed only once under the release's boundary convention.

Drive G0 at the start, cross all gates in order and return to G0. Repeat while missing the middle gate, backing through a prior one, jumping over a trigger outside its accepted opening and returning from recovery near G0. A faster time can never repair a missing predecessor. A driver following a legal outside line should still pass the expected gate. Include both extremes of the legal roadway and inspect the gate height at the maximum legitimate hop.

Use a single forward sweep whose segment contains two synthetic ordered gates. Process crossings by time, independently of spatial index traversal order. Reverse the returned candidate list and require the same committed progress. On a tie with an invalidation or force reset, follow the race precedence rule. A respawn at a progress plane must not acquire a gate simply because the presentation drew a line between old and new kart locations.

## Tool location inspection

At a width of 14 m the three centers are at −4.2, 0 and +4.2 m. Their centers are 2.8 m from the nearest drivable edge for the outside lanes. A ground-level kart with center 0.38 m above the local surface directly beneath a socket at 0.65 m has a vertical difference of 0.27 m. With the [combined sphere threshold](../racing/items.md) of 1.13 m and otherwise parallel axes, the maximum horizontal separation for contact is √(1.13²−0.27²), about 1.0973 m. Validate in the banked road frame. A pair of flat map circles can falsely grant a pickup while a kart is above the item.

At every row drive through each socket, pass between two sensors, approach after a rival consumes the nearer one and remain stationary inside the volume across a respawn. Test with the same item body hidden by distance culling and with a low visual quality setting. Collection follows the same swept contact and current generation. A decorative crate cannot award a tool after a player crossed only its screen silhouette.

## Driving signoff

Collect a no-tools lap for every course and class using an authorized test driver. Record speed, requested and applied steer, tire loads, contact materials, support count, yaw, drift state, rescue cause and accepted gate prefix. Plot speed and lateral offset against station. Plot grade and bank below them. At the tightest bend compare intended steering to actual saturation and road clearance. A string of successful teleports and resets does not count as a completed demonstration.

For each difficult section run side-by-side traffic and a single-file group. Confirm that drivers can deliberately yield, stop before a turn, resume and complete a lap. Test all eight starting positions with immediate steering, no input for several seconds and one driver reversing. Confirm a stationary disconnected racer cannot keep the entire event open indefinitely. Verify any recovery target against the current occupied lane, route history and preceding traffic.

Measure visibility from the lowest supported chase camera, highest accessibility camera and all four local viewports. A driver should identify an upcoming sharp turn in time to act at the current speed. Derive a warning distance from approach speed v, selected entry speed u, conservative available braking magnitude b>0 and tested response allowance τ. A starting estimate is vτ+max(0,v²−u²)/(2b). Add measured losses for downhill, grip change, steering demand and response delays. With v=22, u=12, b=10 and τ=0.75 seconds this is 33.5 m before those adjustments. Use measured approach trials to decide the actual board placement.

Require release evidence for all four roads. Store the input revision, numerical bounds, compiled mesh identity, tested trajectories, failed examples, hardware profiles and operator notes. A course that passes length and width checks can still fail driving or readability. Keep it out of competitive rotation until the rejected revision is corrected and checked. A previously accepted course remains available if its rules and assets are still supported.
