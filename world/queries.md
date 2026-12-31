---
id: world.queries
domain: world
depends_on: [world.course]
produces: [support probes, route projection, broad phase and volumes]
---

# Finding the surface and route

The kart must distinguish a nearby road from the road beneath its wheels, a bridge over the current deck from a legal junction and an elevated checkpoint marker from the physical gate. Compile separate but correlated spatial data for support, contact, route progress and directed triggers. Keep source IDs throughout. Every geometric query yields either an admissible witness or a named miss. A previous valid contact cannot act as invisible support after a jump.

## Spatial index

Build immutable bounding volumes over support triangles, barrier slabs, rescue volumes, checkpoint openings, tool sockets and query-only decorations. A leaf retains the original category, source IDs, active side, parameter interval, deck, mask and material. Separate movable bodies into a step-local broad phase. Each kinematic obstacle exposes previous and next transform and a conservative swept bound over the entire interval including rotation. A sphere centered at its moving pivot with maximum declared support radius is a safe fallback for large rotation.

One reference index splits an ordered feature set along the axis with greatest center spread, breaking ties X,Y,Z. Sort by center on that axis then feature ID, split by count and recurse to leaves of at most eight features. A zero spread still splits by ID. Nodes store the componentwise union of child bounds enlarged by one millimeter. A target can choose another acceleration scheme if it returns every candidate required by the exact tests. Query order cannot determine priority.

For a ray O+tD and axis interval [a,b], if the corresponding component of D is zero require the origin component inside the closed interval. Otherwise intersect the running ray interval with the sorted pair (a−Oᵢ)/Dᵢ and (b−Oᵢ)/Dᵢ. Reject an empty intersection. An origin on the boundary moving outward can generate a zero-time candidate. The caller decides whether it represents approaching contact. Retain equal-distance candidates through final feature selection.

For moving spheres, enlarge candidate bounds by radius plus numerical margin. For a chassis with half dimensions H and orientation basis A, the world half extent along axis i is Σⱼ abs(Aᵢⱼ)Hⱼ. To cover rotation over a step use the center path enlarged by the maximum corner radius or a proven tighter bound. Include collision travel under all applicable boosts. Never cull using only the previous visible road sections or camera frustum.

## Wheel support

A wheel probe starts at the transformed suspension mount and travels along −U by maximum suspension length plus tire radius and a 2 mm contact margin. Accept only top support triangles and explicitly supported moving decks. For each candidate with normal n require n·U≥0.45 and a nonnegative hit distance within the permitted interval. Reject an approach from underneath the face. Wheel movement relative to a moving deck must use that deck's instantaneous surface velocity.

Intersect a support triangle with its plane, then test the projected barycentric coordinates. For triangle vertices a,b,c let e=b−a, f=c−a and g=hit−a. Set D=(e·e)(f·f)−(e·f)². Reject zero-area faces at compilation. The b weight is ((f·f)(g·e)−(e·f)(g·f))/D and the c weight is ((e·e)(g·f)−(e·f)(g·e))/D. The a weight is one minus those two. Use a common shared-edge tolerance corresponding to at most 0.01 mm in space. Prefer the nearest valid hit, then the source feature with lower stable ID at a tie within that tolerance.

Store hit point, face normal, effective normal, local surface velocity, full ray length, road feature and barycentric witness. A clipped suspension length still records its true witness. Blend only explicitly smooth neighboring normals with compatible surface topology and a maximum thirty-degree dihedral. Interpolate approved per-vertex normals barycentrically and normalize. When the smoothed result fails the support dot threshold or faces away from the valid geometric normal, use the face normal. Hard edges, gaps, launch boundaries and barrier walls cannot acquire fictitious support through smoothing.

The four wheels query independently. Mixed material contact affects each tire. A kart with one wheel on sand and three on asphalt feels asymmetry. A landing where one wheel touches first can generate roll. Do not choose one material for all four wheels based solely on center position. A support hit below a gap on an unrelated lower route may be physically valid if the wheel reaches that deck, while route legality must still consider the missing connection.

## Closest points

For a point p and triangle, the reference closest point is the orthogonal face projection if its barycentric coordinates are nonnegative, otherwise the minimum of the three clamped edge projections. For edge a to b use u=clamp((p−a)·(b−a)/‖b−a‖²,0,1). A collapsed edge has only its endpoint. Return squared distance, closest position and feature type. Resolve duplicate edge witnesses consistently to prevent twice applying a normal response. An independent test may enumerate all faces without the index.

For route station begin with nearest admissible sample chords from the current edge, adjacent legal spans and any permitted junction corridor. Project onto each chord to seed a parameter. Refine the cubic distance by considering endpoints and stationary points of ‖C(u)−p‖². Its derivative is 2(C−p)·C′. A subdivision search with control-hull distance lower bounds may isolate competitive intervals. Stop when unresolved position uncertainty is under 1 mm. A safeguarded Newton proposal uses denominator C′·C′+(C−p)·C″. When small or outside the bracket, retain a bounded subdivision path. One unconstrained Newton iteration cannot establish a global nearest curve.

At runtime a sufficiently dense compiled table plus local segment refinement may replace the full reference under tested position error. Compute lateral d=(p−C)·R and height z=(p−C)·N. Keep route station, edge and observation tick. Compare nearest eligible candidates by actual distance and the preceding route context. At a spatial tie prefer the prior edge, then the expected direction under current velocity, then stable edge and span IDs. On adjacent opposing bends a nearby illegal segment cannot steal the progress cursor.

For ordinary steps restrict unwrapped station candidates to a plausible reachable interval from the prior legal projection. Use a conservative bound of 2.5 times actual center-path length plus 0.10 m per tick, with an additional tested bound where the inner-offset map would exceed this ratio. This is a plausibility guard, not a source of earned progress. A prolonged miss may widen the diagnostic search for a recovery hint, but cannot establish gate credit. A trajectory with no compatible projection enters the route monitor. A return must either reconnect within the same authorized corridor or perform a controlled recovery.

## Surface partition

Preserve the submitted longitudinal intervals as half-open. If a wheel lies on a shared boundary between two pavement strips, select the later strip by station, then the explicitly narrower lateral patch and stable material-zone ID where overlays are permitted. A shoulder begins outside the declared road half-width. A legal decorative marking never changes tire material. A forbidden drop volume is assessed independently from friction.

A support query may need the closest valid top surface among overlapping bounding boxes. For a test with road deck at y=0 and bridge at y=5, a downward ray from y=0.38 cannot hit the bridge top above its origin. The same ray from y=5.38 with valid local reach hits the bridge. A projected top-down minimap cannot replace this witness. Repeat with tilted decks, a wheel at an edge and an overlapping noncollidable sign.

## Trigger intersection

Represent a directed gate with origin q, tangent T, right R, up N and an explicit open interval of accepted traversal directions. For a driven segment p₀,p₁ define signed plane distances a=(p₀−q)·T and b=(p₁−q)·T. A forward candidate requires a<0≤b. Compute local crossing fraction u=−a/(b−a). Evaluate actual d and z at the intersection and check the registered opening and route. A reverse candidate swaps the signs. A start exactly on a plane cannot emit a second crossing. Use a rearm distance in the race rules to reject repeated jitter.

Tool and rescue volume tests use continuous body segments and declared feature shapes. For a moving point and sphere use the relative displacement quadratic and select the earliest admissible fraction, including a defined starting-overlap case. An item pickup and a kart collision have different masks. A shield or invulnerability can change the resulting interaction without changing the geometric witness. Keep source and target generation with the event so a disappearing item cannot be struck by an observation meant for its previous life.
