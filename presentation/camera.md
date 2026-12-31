---
id: presentation.camera
domain: presentation
depends_on: [presentation.studio, racing.route, online.protocol]
produces: [3D chase rig, occlusion constraints, split-screen framing, camera recovery]
---

# Driving cameras

A racer needs to see the kart, the surface it is on and enough of the next bend to choose a line. During a slide the kart can point away from its actual direction of travel. During a jump its body can rotate faster than the player's sense of the horizon. Use the simulated body, the authorized road and the player's viewing preference to construct a separate stable camera for each viewport.

The camera observes motion. It cannot change steering, target acquisition, input quantization, progress, collision, suspension or assistance. Run the same event once with the renderer disconnected and once with all viewports active. The committed gameplay sequence must be identical.

## Per-view state

Retain a local camera identity, target seat, viewport rectangle, selected mode and comfort preferences, presentation time, active continuity generation, previous valid basis, smoothed focus and boom, spring velocities, current lens, occlusion state and previous road reference. A replay director can choose a separate target. Never share one player’s smoothing history, rear-view state or obstruction list with a neighboring viewport.

Consume position C at the mass center, body forward F and up U, velocity v, support state, current legal course frame T,R,N, last verified road membership, recovery phase and presentation correction. The road basis comes from [course geometry](../world/course.md) and the currently associated [route](../racing/route.md). The visually closest strip in a bend may belong to a much later sector. Do not turn the camera toward it to smooth a route error.

|Mode|Starting boom length behind the pivot|Starting eye rise over the pivot|Vertical field angle at ordinary wide aspect|
|---|---:|---:|---:|
|Standard chase|3.8 m|1.55 m|50°|
|Close chase|2.7 m|1.10 m|54°|
|High chase|4.8 m|2.45 m|48°|
|Comfort chase|4.2 m|1.85 m|52°|
|Look back|3.1 m in front of the pivot|1.35 m|55°|

These are user-adjustable starting points for scene calibration. The gameplay camera cannot become a free spectator camera during a competitive run. A garage inspection, replay orbit or track preview uses its own input context and returns to a valid racing preset before control resumes.

## Construct the forward view

Let Y be world up. Use a unit horizon reference H from a normalized weighted blend of Y and the last reliable support normal N. The ordinary chase starts with 75 percent world up and 25 percent road normal. Comfort mode uses world up. If an airborne or inverted body lacks a reliable support reference, retain the last permitted road fraction and decay it toward world up. Never make the camera roll with an inverted kart.

Project a vector a into the horizon plane with a−H(a·H). Let Fₚ be normalized projected body forward. If that projection degenerates, use the last valid heading on this screen, then projected road tangent. Obtain Vₚ from projected velocity only when horizontal speed is sufficient and it is oriented generally forward. At rest or in reverse, body heading remains the stable reference. A parked kart cannot spin the camera because a tiny correction changed the sign of velocity.

For forward motion above 3 m/s blend the projected body forward and travel direction. The initial travel weight rises linearly from zero at 3 m/s to 0.35 at 12 m/s and stays there. During an eligible drift it can rise to 0.55. Require v·F>0 and a valid travel vector. Limit the signed difference from the body heading to 35° in ordinary driving. Use the signed angular difference on the horizon plane, unwrap it around the previous orientation and clamp the angular response. Do not average a pair of angles near opposite sides of the ±180° boundary as ordinary scalars.

At an exact reversal or during a spinout, freeze the previous safe travel contribution briefly, then blend the heading toward the confirmed outgoing direction. The world must remain upright. A player should see the loss of control in the kart's pose, tire motion and loss of speed. A full-speed camera rotation matching a tumbling body would obscure the road and the recovery destination.

For the resulting horizontal heading D, set the nominal pivot A=C+0.24H. Choose eye E=A−bD+hH for boom b and rise h. Start with a short forward look distance j=clamp(0.8+0.09 max(0,v·F),0.8,3.2) meters. Aim toward A+jD with a bounded contribution from a point farther along the current legal route. Begin with the course sample at s+min(14,4+0.40 max(0,v·F)). Obtain the vector to that point relative to the current roadway reference. It contains the upcoming bend and grade, not an instruction to recenter the kart.

Project this preview into lateral and vertical corrections to the nominal focus. Scale the lateral discrepancy by 0.20 and clamp the contribution to ±0.85 m. Scale the vertical change by 0.45 and clamp to ±0.70 m. Choose the sign in the actual road frame. Ensure the preview does not pull the camera out of its current lane abruptly. Disable the contribution when driving the wrong way, when the legal branch is unresolved or when a route reset is pending. Reduce it if the intended focus would be inside scenery.

Look direction is normalize(focus−eye). Derive right as normalize(look×H) and final up as right×look. Preserve a stable prior right axis near vertical alignment. A horizontal heading of −Z with no road correction must put positive X on screen right. The camera's orientation is independent of the driver's animated head. Do not compose an eye wobble with the chassis suspension unless explicitly enabled as a presentation preference.

### Flat-road example

For the default pose C=(0,0.38,0), heading −Z, level support and forward speed 20 m/s, A=(0,0.62,0). The standard eye is (0,2.17,3.8), j=2.6 and focus is (0,0.62,−2.6). The downward angle is atan(1.55/6.4), approximately 13.61°. The projection of the pivot lies below the optical center. At a 50° vertical field it should appear near 66 percent of the screen height from the top. Use the exact reference calculation before adjusting for aspect, obstacles and user preferences.

At speed zero, j=0.8. The kart rises within the frame. A sudden switch between these two cases during acceleration can look like a camera cut. Smooth the changing distance and corrections with the following response and keep the same physical seat target.

## Time response

For each independent scalar camera coordinate with current value x, velocity v, held target g, positive natural rate λ and elapsed display time Δ, the critically damped update uses

```text
d = x − g
c = v + λd
x′ = g + (d + cΔ) exp(−λΔ)
v′ = (v − λcΔ) exp(−λΔ)
```

Use seconds for Δ. Apply the same relation to independent vector components and to continuous unwrapped angles. Suggested starting rates per second are 14 for horizontal aim, 10 for vertical aim, 12 for boom extension and 8 for lens change. With constant g the exact response over one interval agrees with two successive half intervals up to numeric tolerance. At λ=10, x=0, v=0 and g=1, after 0.1 s expect x=1−2/e≈0.264241 and v=10/e≈3.678794. A drag coefficient applied once per display frame fails this comparison across refresh rates.

Use an interpolated target at the actual presentation cursor. A changing target cannot be treated as constant over an arbitrary time jump. Split normal updates at known discontinuities or sample a bounded sequence of recent pose targets. A resumed view after background suspension should initialize from the current valid host state. Do not replay five seconds of catch-up rocking. A paused replay holds the camera still unless the viewer explicitly requests camera motion.

Use a faster constraint for inward obstruction response. If the candidate eye is unsafe, shorten or relocate immediately. A spring is allowed only on the safe side of a hard limit. Set any velocity that would drive the eye back through the constraint to zero. Delay a return to the long boom until the route is clear for a short stable interval, initially 0.12 s. Then extend under the normal spring. Recheck the new path every frame.

## Occlusion and clearance

Author an explicit camera obstruction layer for ground, bridges, supports, walls, fences and any object that can cross a full-screen line of sight. Keep lightweight decorative fabric, particle effects and thin canopy pieces in a separate fade category. The physical road and collision surfaces remain visible and in place. A post hidden from one camera still blocks a physical kart when the game defines a contact there.

For a perspective near plane distance n and half angles a and b, half extents are n tan(a) and n tan(b). A conservative sphere centered at the eye with radius n√(1+tan²(a)+tan²(b)) encloses all four near corners. Add a configurable clearance margin, initially 0.08 m. Sweep this sphere from an elevated pivot clear of the target's own chassis toward the proposed eye. Exclude the target and nonblocking effects. Check adjacent terrain and the underside of any overpass. Recheck along the movement from the prior eye to the proposed eye.

At contact use the farthest safe point before the first obstruction along the boom. Confirm that the target kart, immediate road and primary direction marker can still be seen. For an excessively shortened boom, test a higher close preset followed by a centered compact recovery view. Never relocate through a wall to a camera on another deck. Where no safe racing pose exists, provide a documented camera fault, a conservative local view and a course failure report. An invalid camera cannot itself authorize a shortcut or move the simulated vehicle.

A vehicle behind the player can enter the boom. It must remain a rival with its normal effects. Avoid a full-screen close-up by a short higher view, a local foreground treatment or a near-camera silhouette that preserves its position. Do not remove a rival between the player's kart and the next corner. For a rear attack warning maintain directional readability through a camera change. Test a pursuing kart directly on the camera line during deck entry and a narrow bridge.

### Jump and recovery

At takeoff preserve the previous departure heading and a measured amount of vertical translation. Blend the body height with a bounded prediction of the visible landing area, restricted to the validated route. A visual trick pose must never become the camera's up vector. The player should see the landing and the relationship between road and chassis. Use the last known road frame if airborne projection becomes ambiguous. On landing damp the vertical motion without delaying the visual contact of the wheels with the actual road.

A rescue breaks the presentation trajectory. On the last pre-recovery frame suppress targets that belonged to the invalid pose. At the authoritative placement reset the target, previous position, view orientation and spring velocities together. Rebuild the camera from the new road frame and current vehicle pose. During any visual curtain preserve the approved timing and reentry warnings. A sweeping interpolation across the island can show hidden areas, create severe motion and suggest a driveable shortcut.

## Rear view and local multiplayer

A held rear-view control selects the dedicated front-mounted eye looking backward. Use the current real vehicle heading and maintain a readable road horizon. In a physical backward view, the driver's right naturally appears on the left of the image. If a separately labeled mirror mode is supported, mirror the entire scene projection and directional overlays consistently while keeping text readable. Never change steering, targeting or tool direction solely because the player looked back.

Release returns to the front camera's updated pose. Keep its state advancing while the rear view is visible so the return does not snap to the location where the driver first pressed the control. On device loss or menu capture clear the held state. If a player holds rear view during recovery, reestablish a forward view at the new pose before permitting a fresh rear-view action.

Compute the lens for each actual viewport. With aspect r and vertical angle γ, horizontal field angle is 2atan(r tan(γ/2)). A vertical split can make upcoming bends vanish from a narrow field. Use a minimum horizontal coverage target, initially 62°, and solve for the required vertical angle. Cap vertical widening at 76°. If that limit is insufficient, offer a higher boom or alternate split arrangement. A top-and-bottom split may have ample horizontal coverage but little vertical resolution. Retain readable road depth and move optional instrumentation outside the horizon corridor.

For 1920 by 1080 shared equally across four rectangular seats, each view has 960 by 540 before borders. Keep the geometric aspect, compute its own safe rectangle and use its own lens. A two-column arrangement yields aspect 960/1080 and requires more vertical field for the same horizontal coverage. An unused fourth region in a three-player layout cannot provide an unrestricted rival feed. Follow the selected mode's approved coverage. A neighboring player's look-back or comfort setting cannot change the other three projection matrices.

### Comfort and performance

Disable camera shake, excessive radial blur, automatic look offsets and temporary field widening in the stable preset. An optional ordinary boost effect can widen the field gradually by at most four degrees within the calibrated range. The visible route, warning lead time and speedometer truth remain identical. Use silhouettes, sound and the approved HUD as independent evidence of a boost. Never shift the apparent road geometry to fabricate speed.

Scale performance first through effects and distant scenery. Maintain current physical positions, near-road geometry and essential threats. A reduced internal rendering resolution does not reduce the interface's logical target size. On four-player hardware test different courses visible simultaneously from the four cameras, including opposite views of the same overpass. Track work per viewport and aggregate frame budget. A culling decision for one camera cannot remove support or a warning in another.

## Verification

Exercise the flat-road pose, a bank reversal, the innermost ridge turn, a voluntary hop, a collision spin, a backward start, a correction under a bridge and a recovery beside a wall. Compare the same driver commands and authoritative results with standard, high, comfort and rear view. The physical transcript and gate order must remain unchanged.

Recompute the spring example at 30, 60, 90 and 120 Hz with an exact held target. Repeat with a forced pause and no time advance. Check that the last visible view updates on a real pose change while a paused replay remains stable. Introduce a disappearing obstruction at the exact threshold of a camera transition and verify that the eye remains outside it. Test a low bridge where reaching the requested long boom would place the eye inside a solid support.

Have one player in each split try a different camera, then swap the physical controller bindings through the ordinary seat manager. Local preference and visual authority follow the approved player mapping. Confirm that a restored session starts from current physical and route facts, with no retained attack marker or spring velocity from a former vehicle.
