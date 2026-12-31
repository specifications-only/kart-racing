---
id: racing.contacts
domain: racing
depends_on: [racing.vehicle]
produces: [collision detection, impulses, stable contact ordering]
---

# Chassis contacts and continuous movement

A kart can touch another vehicle, brush a rail, cross a shoulder or land after a hop. A high-speed sweep must not tunnel through a thin obstacle. A tilted contact must produce appropriate translation and rotation. The same contact history drives bump feedback, AI awareness and recovery assessment. A visual overlap of a hat or exhaust pipe cannot independently cause a collision.

## Reference shapes

Use a rounded rectangular chassis built from a solid box with half extents 0.505 m right, 0.125 m up and 0.780 m longitudinal, enlarged in all directions by a 0.070 m sphere. Its center is the mass center. The plan envelope is 1.15 by 1.70 m. On level pavement the underbody clears the ground by 0.185 m. The driver and decorative upper components fit within the larger visible envelope. A separate clearance envelope includes the visible height for course authoring. No low obstacle can strike the head independently of the body.

Barrier pieces are closed or explicitly one-sided triangular meshes with collision normals pointing toward eligible space. Rails at a bend join continuously with common physical edges. The support road is a two-sided geometric source for distance but permits chassis response only on its designated side unless a separate underside is authored. A tool can have its own spherical mask. Kart body, wheel support, movable obstacle, tool, route gate, pickup, spectator and ghost are separate categories. Ghosts, cameras, spectators and markers have no solid collision.

Filter by event, object generation, configured contact matrix, active status and overlapping swept bounds. A recovering kart can ignore other karts and attacks for a defined interval but continues resolving the road and rail. A finished kart in a noninteractive cruise cannot act as a moving barrier for unfinished entrants. A disconnected seat still under an authorized AI controller remains physically active according to the session rules.

## Distance and witnesses

For two disjoint convex cores compute minimum distance and a closest point on each core. One independent reference enumerates vertex-to-face projections and closest pairs of edges, including degenerate cases. For segment directions u,v and origins a,b minimize ‖a+su−b−tv‖² for s,t in [0,1]. Test the stationary solution from the two normal equations where nonsingular, then all four boundaries with the remaining parameter clamped. Near parallel use the bounded edge cases. Resolve equal distances by stable feature IDs.

For a pair of rounded shapes with radii rA,rB the signed separation outside overlapping cores is coreDistance−rA−rB. The normal n points from A toward B. Contact witnesses are coreA+rA n and coreB−rB n. When the cores intersect, find a separating or minimum penetration axis among normalized face normals and nondegenerate cross products of edges, using both orientations for containment. Include applicable triangle axes and one-sided restrictions. Add the rounded expansion to projection intervals. Orient ties from relative centers or a stable axis rule for coincident centers.

A support-mapping implementation may accelerate the convex distance determination. Require explicit handling of repeated support points, a bounded iteration count and an independently checked fallback when convergence is uncertain. A zero search direction does not establish separation. A convex solver applied to a whole concave hairpin would fill its infield. Query its actual pieces instead.

Group witnesses with near-identical normals and overlapping support into a manifold. Keep the deepest contact and up to three others maximizing spread in the contact plane with stable tie order. Remove redundant shared-edge contacts. A kart brushing two adjacent pieces of the same smooth rail should not receive twice the bounce. Store persistent pair identity and feature IDs for diagnostic continuity. The reference starts each new tick with zero impulse history unless a declared compatible release includes warm-start state in snapshots.

## Time of impact

Advance using the proposed velocities after external forces. Over a remaining duration Δ, bound approach speed by ‖vB−vA‖+‖ωA‖rBoundA+‖ωB‖rBoundB plus any additional declared kinematic path bound. Here rBound covers the furthest support point from the rotating center. For a fixed obstacle its terms vanish. For positive separation g and speed bound V>0 the next possible contact cannot occur earlier than g/V. Test the earliest admissible interval using conservative advancement, evaluating orientation as well as translation.

Use a 0.5 mm contact margin. When g exceeds the margin, advance the query by (g−margin)/V. A zero bound with positive gap excludes contact over the step. If the remaining duration ends earlier, the pair can be excluded. At the margin accept a near contact only under the relevant approach or persistent constraint rules. When numerical resolution is insufficient, subdivide the remaining motion and test conservative interval bounds. A failed search cannot authorize travel through a barrier. A bounded stop with a diagnostic and controlled correction is preferable to clipping through a wall.

Find the earliest contact over all candidates. Advance every active body coherently to that time, gather simultaneous constraints within the declared numerical tolerance and solve. Regenerate affected candidates after velocities change. Continue over the remaining interval. Repeated zero-time contact with no approach belongs to resting constraint handling. Never subtract an arbitrary full tick to leave that state. Bound the number of impact batches to 12 per step. If exceeded, retain the last nonpenetrating pose for the unresolved remainder, remove remaining inward velocities under the active constraints and flag saturation for review. Repeated saturation on ordinary racing lines fails course qualification.

Every traveled segment stores start and end fractions, physical positions, orientations and discontinuity flag. A change in velocity at a collision creates two pieces. A positional correction for penetration is excluded from gate motion. If a support solver places a kart just beyond an unopened gate because of a numerical correction, retain the earlier gate side until a legal crossing or a verified rearm. Do not infer credit from corrected appearance alone.

## Impulse rule

At a contact point p define rA=p−xA and rB=p−xB. Relative point velocity is g=(vB+ωB×rB)−(vA+ωA×rA). With n from A to B, approach requires g·n<0. Define effective inverse mass in unit direction d as

```
K(d) = 1/mA + 1/mB
     + (rA×d)·IA⁻¹(rA×d)
     + (rB×d)·IB⁻¹(rB×d)
```

Use world inverse inertias. Static and prescribed bodies contribute zero inverse terms while their actual surface velocity remains in g. For an isolated approaching impact normal impulse magnitude is −(1+e)(g·n)/K(n). Apply −jn to A and +jn to B with corresponding angular changes via inverse inertia times r×impulse. Never apply restitution to separating pairs. Default restitution is 0.18 kart-to-kart, 0.12 rail and 0.04 underbody. Suppress restitution below 1 m/s approach to prevent resting chatter.

For a manifold store a desired separation speed once from the incoming velocity before iterations. Solve projected increments in stable pair and feature order for eight passes. On each pass compute δ=(desired−currentNormalSpeed)/K(n), set accumulated normal impulse to max(0,old+δ) and apply only the difference. For tangent use two orthogonal directions and the corresponding effective response. Clamp the accumulated tangent impulse vector to length μ times accumulated normal impulse. Default μ is 0.24 for kart contact, 0.18 for a rail and 0.55 underbody. Use a canonical tangent basis when the initial slip is negligible.

Resolve position penetration separately without injecting new kinetic energy. For overlap above 1 mm distribute up to 20 mm correction per pair per pass, proportional to movable inverse mass along the normal. Recompute nearby depth after a correction. Limit to four passes and record unresolved depth. An immovable pair generates an authoring diagnostic. A deeply stuck kart enters recovery rather than receiving an unbounded separation launch.

Two equal 160 kg karts collide centrally along one axis with initial velocities 10 and 0 m/s, restitution 0.18 and no other forces. K=0.0125 kg⁻¹ and j=944 N·s. Resulting velocities are 4.1 and 5.9 m/s. Their combined momentum is unchanged. For an offset collision the rotational terms increase K and reduce the normal impulse. Test mirrored geometry, shared rail seams, stationary overlap and airborne underside contacts. Separate the effects of motor power and stabilizing control before evaluating passive energy conservation.
