# Research decisions

The source observations are pinned to the inspected code. The published handling values, course layouts, characters, visuals and progression are original design choices for this game. Research checkout paths contain source files only. Do not package sample models, UI, game assets or soundtracks.

|Evidence|Scope|Application and prevented failure|
|---|---|---|
|[Wheel response](research/notes/JoltPhysics.md)|Wheel forces|Use independent longitudinal demand and lateral slip with one shared traction budget so steering cannot create extra grip.|
|[Pure pursuit](research/notes/PythonRobotics.md)|AI steering|Resolve the target on the legal route and use actual target distance for curvature. Prevent a nearby hairpin from skipping a mandatory gate.|
|[Steer response](research/notes/autoware_universe.md)|Driving limits|Rate-limit steering input and give automated drivers the same authority. Predictions cannot request physically impossible cornering.|
|[Fixed clock](research/notes/bevy.md)|Tick scheduling|Retain fractional time. Never scale drift charge or wheel acceleration by rendering frequency.|
|[Convex distance](research/notes/box2d.md)|Contact robustness|Bound contact iterations and handle degeneracy. Keep an independent analytic witness instead of relying on an iteration cap as proof of separation.|
|[Ray suspension](research/notes/bullet3.md)|Contact patch|Track support validity separately from clamped spring length. A missed ray must not produce a wheel force.|
|[Vertical loading](research/notes/chrono.md)|Suspension|Clamp compressive load at zero before computing available grip. An unloaded tire cannot pull the kart toward a landing.|
|[Polygon holes](research/notes/earcut.hpp.md)|Course props|Validate authored pad boundaries and hole clearance before triangulation. A visual top surface must not fill a collision gap.|
|[Camera projection](research/notes/filament.md)|Split view|Recompute projection for each viewport and retain a finite gameplay visibility policy independently of the render far plane.|
|[Save and restore](research/notes/ggpo.md)|Local prediction|Keep complete pre-step states for correction. Replayed effects cannot trigger duplicate pickups, sounds or rewards.|
|[Cubic basis](research/notes/glm.md)|Road curves|Freeze converted controls at publication so a different interpolation convention cannot change progress.|
|[Wheel alignment](research/notes/godot.md)|Road contact|Reject near-sideways supporting normals before load computation. A vertical guardrail cannot become a road.|
|[Closest feature](research/notes/libigl.md)|Surface lookup|Preserve triangle and lane identity alongside the closest point. At a bridge the global nearest surface may be the wrong route.|
|[Local avoidance](research/notes/recastnavigation.md)|Traffic planner|Score predicted conflicts only on compatible decks and choose legal control inputs instead of translating a kart away from traffic.|
|[Track ray query](research/notes/stk-code.md)|Rolling support|Use smooth normals only across designated continuous road triangles and preserve hard launch lips.|
|[Network impairments](research/notes/yojimbo.md)|Online testing|Vary delivery, order, loss and duplication independently from simulation timing. A stable local render does not establish remote agreement.|
|[Neighbor prediction](research/notes/OpenSteer.md)|Overtake planning|Use closest approach to reject risky lane choices. Contacts still resolve through the authoritative body solver.|

## Primary references and tradeoffs

- [Spline choices](research/notes/splines.md) inform frozen road controls. The [curve sampling implementation](research/notes/three-curves.md) shows how to find a position by distance. Rebuild the distance table after changing a control point and check the swept width of each bend.
- [Target-point tracking](research/notes/pursuit.md) gives a transparent steering oracle. The released planner also needs brake planning, branch constraints and bounded reactions.
- [Steering behaviors](research/notes/steering.md) separate lane selection and avoidance from physical movement. The competitor must earn its trajectory with real inputs.
- [Convex separation](research/notes/distance.md) explains closest-feature reasoning. The baseline kart uses a box and rounded features with explicit witness tests. A general convex solver is optional if it meets the same fixtures.
- [Simulation scheduling](research/notes/clock.md) informs fixed-step timing, retained backlog and render interpolation.

A detailed tire model can predict effects outside an arcade game's intended envelope. Here a load-limited force model preserves braking, surface grip and independent wheel support while allowing bounded steering assistance. A purely scripted path follower would not share the player's collision and recovery conditions. An unrestricted physical vehicle can tumble indefinitely after small errors. Use explicit airborne controls, stable contact recovery and a last-valid checkpoint instead.

The multiplayer design uses a race authority and local prediction. A synchronous input barrier would pause everyone during a single driver's network interruption. A fully predicted remote outcome could certify a false item or finish. Reconcile the local prediction to authoritative states and require accepted results before permanent progression.
