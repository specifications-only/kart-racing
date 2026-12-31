---
id: world.course
domain: world
depends_on: [contracts.model]
produces: [track schema, route frames, swept road and trigger coordinates]
---

# Course representation and compilation

A course is a physical road through a full three-dimensional scene. The driving mesh, mandatory gates, timing distances, camera guides, AI targets and recovery poses share one frozen authored route release. Decorative meshes may use different detail levels. A visible bridge railing needs its own collision definition. A painted stripe cannot silently change grip or count as a finish.

## Route records

|Object|Required fields|
|---|---|
|Course|stable ID, revision, origin, units, lap start, ordered spine, branch graph, default laps, bounds, grid slots, signature vistas and release references|
|Knot|stable ID, center position, full drivable width, signed bank, surface, roadside classification and allowed junctions|
|Span|start and end knot IDs, two explicit inner cubic controls, direction, route edge, surface partitions and continuity classification|
|Cross section|width, shoulder extents, vertical profile, barriers, safe boundary, optional drains or support breaks|
|Road triangle|source span and parameter interval, side, deck, surface, feature IDs, contact policy and supported neighboring faces|
|Gate|ID, expected predecessor, anchor, opening polygon, local frame, permitted direction, permitted deck and route membership|
|Zone|stable ID, longitudinal interval, lateral range, elevation envelope, eligible direction and behavior|
|Junction|entry, permitted outgoing edges, branch-specific observations, merge, comparable station interval and recovery targets|
|Object|archetype, anchor frame, transform, collision and trigger geometry, allowed dynamic path and clearance|
|Recovery anchor|route, gate prefix, valid direction, lane, height, usable envelope and fallback order|

The four [Workshop Cup courses](../tracks/cup.md) are closed main loops. A main loop indexes knots cyclically without duplicating the final knot. Start is station zero. Gate G0 is the common start and finish, followed by G1 through Gn in driving order. A main-loop crossing is legal only with the ordered gate prefix. Additional branch support cannot change the meaning of an already published loop.

## Frozen curves

For knot positions Kᵢ in meters after millimeter submission, the default centered Hermite tangent is Mᵢ=(Kᵢ₊₁−Kᵢ₋₁)/2. Convert the outgoing cubic to controls P₀=Kᵢ, P₁=Kᵢ+Mᵢ/3, P₂=Kᵢ₊₁−Mᵢ₊₁/3, P₃=Kᵢ₊₁. Quantize submitted inner controls once to integral millimeters. A release stores explicit controls or the exact equivalent generation rule with rounding and any overrides. All consumers use the resulting controls. A tangent edit, reorder or change of parameterization requires a new release.

For parameter u in [0,1] and v=1−u, evaluate

```
C(u)  = v³P₀ + 3v²uP₁ + 3vu²P₂ + u³P₃
C′(u) = 3[v²(P₁−P₀) + 2vu(P₂−P₁) + u²(P₃−P₂)]
C″(u) = 6[v(P₂−2P₁+P₀) + u(P₃−2P₂+P₁)]
```

Reject collapsed spans, repeated adjacent knots, vanishing horizontal derivatives and patrol routes with invalid endpoint connectivity. Smooth joins require aligned incoming and outgoing tangent directions within the declared millimeter rounding tolerance. Inspect transitions by tangent direction as well as position. Adjacent spans with different parameter speed can still meet smoothly in world space.

Define T=C′/‖C′‖, horizontal right R₀=normalize(T×Y), upward N₀=R₀×T with Y=(0,1,0). With signed bank β, define R=R₀cosβ+N₀sinβ and N=N₀cosβ−R₀sinβ. At zero pitch and bank and initial forward −Z, these produce +X and +Y. Positive lateral offset moves right. A positive bank raises the right side. Interpolate bank and full width linearly by u between source knots. Surface polygons use explicit interval boundaries and are not blended by this interpolation.

Map a road coordinate with signed lateral offset d and normal height z to C(u)+dR(u)+zN(u), plus any approved cross-section profile along N. The drivable road extends to ±width/2. A shoulder is outside that range unless explicitly included in the racing corridor. Define grade as C′ᵧ/√(C′ₓ²+C′𝓏²). Compute plan curvature from x and z derivatives with sign chosen positive for a rightward turn, (C′ₓC″𝓏−C′𝓏C″ₓ)/(C′ₓ²+C′𝓏²)^(3/2). Straight sections have zero curvature and unbounded plan radius.

## Physical station

Define arc station s(u) as cumulative three-dimensional centerline length, integrating ‖C′‖. Never equate a percentage of cubic parameter to a percentage of length. The authoring reference uses recursive midpoint de Casteljau subdivision. Each subcurve's endpoint chord is a lower length bound and its control polygon sum an upper bound. Split initially at span boundaries, then split any segment whose local bound interval exceeds its allocated tolerance. Allocate one millimeter total uncertainty per course by initial span count and proportionally halve a span's tolerance at each split. Stop at a maximum depth of 24 and reject unresolved cases. Store midpoint estimates, error bounds and ordered prefix values without rounding each length to millimeters.

For a station request wrap a loop station modulo positive loop length L. Preserve an unwrapped lap coordinate separately. Binary-search the prefix table for the enclosing interval, then solve remaining length monotonically by bisection using the same bounded integration on the partial curve. Stop when the candidate bracket length is under 0.5 mm or the configured depth is exhausted. Return parameter, station and supporting interval. At a shared station select the following span with u=0, except where an explicit end sample is required. A negative station is a useful grid reference before the line.

Build a release station table for runtime use. Include every knot, gate, trigger boundary, branch endpoint and surface transition. Store station at sufficiently fine precision to retain positive interval widths. At runtime use bounded interpolation with a validated maximum position error of 2 mm in gameplay areas. A publication must include the authoritative sampled values so platforms cannot derive different gate positions from visually indistinguishable splines.

## Sweeping the road

Sample the left edge, center, right edge, shoulder and rail attachment profiles at the same ordered parameters. Split wherever the center or edge deviates from its linear chord by more than the contact tolerance, neighboring road normals change too rapidly or a gameplay feature begins. Default upper bounds are 1 m longitudinal edge length, 5 mm chord deviation at tested and certified extrema and two degrees of normal change per cell. Validate the actual swept profile with conservative subdivision or interval bounds. A midpoint alone can miss a symmetric inflection.

Connect adjacent sample rows with identically oriented triangles. Select a deterministic diagonal per cell and normalize all top normals upward relative to N. Ring endpoints share vertices. Avoid overlapping top surfaces, inconsistent diagonal ownership or cracks between detail levels. At a change between smooth surfaces keep positions continuous and preserve distinct material attributes. At a launch lip or authored gap, terminate support explicitly. Collision uses the frozen gameplay mesh independent of visible tessellation.

Validate rail offsets and inner turn geometry. For a planar constant-width turn of radius 12.24 m and width 12 m, the nominal inner boundary radius is 6.24 m before shoulders. A positive centerline turning radius alone does not ensure the full sweep stays regular. Reject inverted cross sections, intersecting normals that fold the playable road, overlapping lane edges without approved deck separation and any branch that cannot physically reach its merge.

## Grid, tracks and markers

Default grid rows have centers at s=−5,−10,−15,−20 m. Odd positions use d=−2 m and even positions d=+2 m. Orient the chassis to the road frame at the actual spawn sample. Solve rest suspension and validate every wheel and hull. Players start behind G0 with the first legal forward G0 crossing opening the lap sequence. It earns no completed lap. The official race clock starts on the launch signal. A race can therefore have a short approach interval separate from its complete flying laps.

A trigger placed at a station records its exact world frame, lateral limits, allowed vertical interval, eligible road identity and direction. A tool socket can attach above the road without changing contact. A gate plane is perpendicular to the local centerline tangent. Its opening extends only over the registered lane and approved vertical clearance. A crossing under an overpass, a camera intersection or a tow from a recovery never enters a gate. Gate spacing and safe anchor distances must be validated at every class speed.

## Alternative paths

An optional fork and merge lie between consecutive mandatory gates. Each branch has its own geometry, local station, entry guard, route ID and finite path to the same next mandatory gate. A junction commitment follows physical crossing of the registered entry. A lateral jump between branches without an authored connection invalidates direct progress. Normalize within a branch of length b from comparable main stations a to c by a+(c−a)×sBranch/b for provisional ordering. Record physical traveled distance independently. A short route does not receive an extra gate or lap.

Require positive branch length, unique outgoing IDs, a finite acyclic branch subgraph between anchors and equivalent mandatory gate obligations. Place any route-specific optional challenge outside the common prefix logic. A recovery anchor on a branch must preserve chosen branch and earned prefix or return to a verified earlier anchor without forward progress. A route containing repeated geometry needs explicit edge identity even if two centerlines share world points.
