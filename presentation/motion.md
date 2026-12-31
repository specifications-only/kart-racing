---
id: presentation.motion
domain: presentation
depends_on: [presentation.camera, racing.maneuvers, racing.items]
produces: [driver rig, kart animation, effects and tactile timing, spatial sound]
---

# Making the kart legible in motion

At a glance the player should see which wheels are carrying weight, how much drift is banked and whether an approaching tool can hurt them. Preserve that information when the sound is muted, the display is shared or a frame spans several simulation ticks. Every racer uses a real articulated three-dimensional assembly. Inspect from the chase rig, a passing vehicle, the rear view and a stationary trackside camera. The same poses must survive all four.

## Pose sampling

Consume the two adjacent completed simulation samples surrounding display time. Select the same timeline and interpolation fraction as the [camera](camera.md) for that seat. Interpolate translation and shortest-arc orientation only inside one continuous movement segment. Interpolate suspension length, steering and accumulated wheel phase separately. Evaluate a discrete change at its effective boundary. Drawing a later sample to smooth a tool opening must never disclose a future award.

Use one hierarchy for each visible racer. Place chassis, seat, steering column, wheel mounts and tool brackets under a rigid vehicle frame. Place pelvis under seat, spine under pelvis, shoulders and neck under upper spine and head under neck. Place the wheel rotation under each steering knuckle. Store the local bind pose including the tire's axle direction. Convert the [reference model](studio.md) to this structure once at import. Preserve material and pivot names for inspection. Apply the vehicle orientation only once along any branch.

For a local correction within the normal blend envelope, displace the complete hierarchy together. Rebuild contact decorations against the new surface. Remove a skid fragment if its corrected endpoints are no longer on that deck. On rescue, replay seek, course reload or seat replacement discard the interpolation pair, clear secondary motion and initialize from the new state. Suppress motion vectors spanning the break. A ghost has its own pose history and cannot drive the live player's controller or environmental reactions.

## Four independent contact patches

Start at the suspension mount in the physical model. Extend along the current suspension axis by that wheel's reported length. At level rest a hub is 0.18 m below the mass center, leaving the tire bottom on the road. Use the reported droop limit during flight. Never cast against decorative paving or move a wheel to match a rendered shadow. A steering rack can visually telescope between its fixed inner socket and the moving knuckle. Align a shock body to those endpoints and vary exposed rod length while keeping both end caps rigid.

In the model's right-handed frame a positive steering command turns toward +X. Apply the negative of each physical front angle around local +Y, then roll about the steered +X axle. Keep rear steering fixed at zero. Both left and right wheels turn with the same physical sign even when the outer hub decoration is mirrored. In a right turn the right front wheel carries the larger steering magnitude. Use the actual pair from [vehicle dynamics](../racing/vehicle.md). A single shared front orientation is visible as a scrub when viewed during a slow tight turn.

Define positive rolling speed as forward along the wheel tangent. For each supported wheel project the velocity of the rigid body at the contact onto this tangent, subtracting surface motion first. Divide by 0.20 m. At steady forward 12 m/s this gives 60 radians per second, so one tick advances the signed visual rotation about +X by −0.50 radian. In reverse the mark travels the opposite way. A colored valve stem provides an unambiguous test. A spinning kart with near-zero center speed can still have four different wheel rates.

Allow a cosmetic slip term up to 12 radians per second in the driven direction for saturated propulsion, scaled by the fraction of requested drive left unsatisfied. During saturated braking reduce the rolling magnitude by at most half by the same method. Use zero extra spin when that demand is absent. Handle zero denominator explicitly. While unloaded, decay the previous rate by exp(−1.6 Δt) with time in seconds. Blend back over four supported ticks after touch. Integrate at tick cadence, retaining full turns across draw samples. Wrap only when evaluating the rotation. At high speed replace narrow moving tread highlights with a broad rough band to avoid apparent backward movement under coarse sampling.

Emit a paired tread ribbon from each loaded rear contact when measured lateral slip speed exceeds 1.2 m/s on markable pavement. Stop below 0.8 m/s, on lost support or on leaving the material. Sample along traveled distance with maximum 0.18 m spacing. Split at discontinuities, deck boundaries and hard normal changes. Project vertices onto the supporting triangles and offset 2 mm along the local normal. Fade over the last two seconds of a six-second life. Ground dust may replace the ribbon on dirt. Neither effect writes to the grip map.

## Seated anatomy and steering

Author seated proportions per driver. Mark hip pivots, shoulder centers, elbows, wrists, palm contacts, thumb clearances, foot rests and the helmet envelope. Keep both hips inside the seat bolsters. Pin the heels to the floor and rotate each foot around the heel to meet pedal travel. Use footrests for characters whose feet cannot reach the common pedal position and add adjustable pedal blocks to their chassis dressing. Changing the visible leg length in a turn is a rig defect.

Drive the steering rim from actual central steering angle scaled by 2.2, limited to ±1.1 radians at the rim. Positive steering moves the top of the rim right as seen from the seat. Place contact targets near nine and three o'clock in rim space, with a per-driver palm offset and grip normal. Rotate fingers around the grip after solving the arm. Check elbow clearance against both side rails and the belly at both steering limits with the torso fully leaned.

For shoulder A and grip B, let d be their distance and e the unit direction from A to B. With upper and lower lengths a and b, the elbow's projection along e is x=(a²−b²+d²)/(2d). Project an outward and slightly downward elbow guide into the perpendicular plane and normalize as p. Place the elbow at A+xe+p√max(0,a²−x²). Keep a previous valid guide in shoulder space through near-parallel frames. At zero separation reuse the rest direction and flag the pose for inspection. Clamp solver distance to the reachable interval with a small bend margin. Correct an unreachable grip first by reducing cosmetic lean, then by adjusting the shoulder within its authored range. A bind configuration that still misses by over 5 mm requires an asset correction.

Compute body lean from the gravity-compensated acceleration in seat coordinates. At rest on a bank keep the default seated pose. Smooth acceleration over a 90 ms time constant. Lean into a sustained bend by up to 11 degrees at 8 m/s² lateral acceleration. Let the upper chest lag under propulsion and move forward under braking by up to 7 degrees at 6 m/s². Distribute rotation across the spine with most twist above the belt. Keep a separate short impact envelope with a maximum 20 mm shoulder displacement. Solve hands again after every additive layer.

Aim the eyes toward the visible road ahead. Cap neck yaw at 24 degrees and pitch at 12 degrees relative to the chest. Allow a brief glance at a visible overtaking kart when safe. Never reveal an unseen pursuer by turning the head toward a hidden target. During look-back keep hands on the rim and limit the glance to a shoulder check. The reverse camera supplies the full view.

Give flexible appendages their own local angular response. For each ear or scarf joint use acceleration ω²(target−angle)−2ζω velocity with ω=20 per second and damping ratio ζ=0.85 as a starting point. Update velocity then angle each simulation sample. Limit deflection to the rig's clearance cone, removing velocity into a stop. Test Uma's long ears against each other, Tuck's chin against his shell and Pippa's muzzle against the wheel. Rigid caps follow the head. Secondary movement can be disabled independently.

## Reading a maneuver

At hop acceptance unload the driver's shoulders by at most 12 mm while the belt keeps the pelvis seated. Use true support history for extension and compression. A failed takeoff must visibly settle within the available suspension stroke. Never add a decorative vertical arc to the chassis. While airborne, show a timing mark only during eligible trick ages 4 through 18. A driver who did not meet the departure speed condition receives no prompt.

An accepted trick straightens the torso, lifts the chin and opens the outside elbow while keeping both grips attached. Rise over eight ticks with a smooth cubic easing curve, hold for up to twelve and settle over twelve. Choose the side from the armed turn or the driver's authored preference. If landing comes early, sample the current pose and blend directly toward seated compression over six ticks. An interrupted flourish does not delay steering. First touch triggers one suspension response. Wait for the maneuver decision before presenting a clean-landing reward. A one-wheel bounce can produce a quiet tire contact without a success signal.

|State observed|Shape on kart|Local feedback|
|---|---|---|
|Slide below threshold|Bare rear fins and contact dust|Unfilled charge marks|
|60 eligible ticks|First fin rises|One solid mark and a dry latch click|
|150 eligible ticks|Second fin rises|Two marks and a double mechanical catch|
|270 eligible ticks|Third fin locks upright|Three marks and a heavier stop|
|Release accepted|Fins fold toward the nozzle|Show the actual release grade|
|Cancellation|Fins return flush|Clear marks without the powered cue|

Reflect charge decay immediately in the mark count. Suppress repeated latch sounds for the same tier within 24 ticks of the previous upward crossing during one slide. A release at the opening of a tick uses the previous completed charge. Do not play the next latch for a threshold that would have been reached later that tick. During overlapping boosts follow the strongest active interval for nozzle extension. When it ends ease the nozzle toward the surviving level without replaying ignition. Retain the source-specific durations in the inspection view.

## Field objects and visibility

Use the [tool decisions](../racing/items.md) as the source of appearance changes. Keep a constant closed cover on the pocket during the 36-tick reveal. Animate a small mechanical shutter without cycling through candidates. For an empty socket in its final 60 unavailable ticks show a flat dashed footprint. A solid crate appears only for the new active generation. A denied use leaves the prop attached.

* Coil Jet opens a spring casing with two telescoping vents. Compress the spring at activation and unwind against the source's remaining interval. Suppress exhaust sheets that would cover an approaching driver in rear view.
* Patch Bell opens its ribs on deployment. Show the protective silhouette immediately, even during unfolding. A consumed bell folds inward at the confirmed contact point. An expired bell closes quietly without a deflection burst.
* Gum Reel lays a disk along the supplied surface frame. Draw a broken circumference during arming and a solid raised tread at activation. Keep its visible radius 0.85 m. The expanded overlap query already accounts for the kart.
* Tin Skipper follows every swept segment, including a reflection and hit within the same tick. Align the rivet axis to travel and rotate the inset cap independently. Stop the trail at each rail witness before beginning the reflected leg.
* Draft Fan spins while coupled. Use a short stream near the intake to indicate the source direction. Remove it on a broken connection. Never draw a beam through an intervening bridge.
* Signal Kite separates the targeted warning from actual pursuit. Give the intended seat a stationary directional marker for the warning period. Show the physical object at its supplied position during pursuit. Remove both on cancellation and suppress any reward sound for an expired chase.

Use opaque silhouettes and surface markings before particles. In four views reserve a separate visibility budget for each seat's immediate hazards. Drop distant dust, sparks, wisps and finally cosmetic tire marks as the budget falls. Never hide an armed patch or replace an approaching projectile with an offscreen effect belonging to another seat.

## Sound, touch and replay

Build original nonmusical sounds from motor whir, gear chatter, rolling contact, wind, spring catches and short material impacts. Crossfade motor load using delivered drive and wheel speed separately. A slipping wheel can spin up while road wind stays low. Roll off the tire layer as load falls and crossfade surface materials over 50 ms. Use relative normal closing speed for impact level and tangential speed for scrape texture. Merge sustained rail contact into one continuous source with a release tail. Do not trigger impact every solver iteration.

For headphones use a single seat listener near the driver's head, oriented with the active view. In shared speakers render each world event once, using the nearest eligible local listener for attenuation and a stable centered image for ambiguous directions. Preserve seat-specific warning arrows and captions in each viewport. Lower ambient machinery during urgent warnings. Give players separate motor, effects and warning levels, a quiet mix and a full mute. Apply a final output limiter with headroom for eight coincident launches.

Send optional rumble only to the bound local controller. Use a short 35 ms low-strength catch for charge, a 70 ms weighted pulse for landing and a bounded textured pulse for a rough verge. Mix overlapping requests by maximum amplitude per motor. Limit sustained vibration and provide intensity and off settings. Clear outputs on disconnect, pause, seat change and focus loss. Never route a missing device's pulse to the next available controller.

Track one-shot events by session, authority epoch, event, completed tick, emitting entity generation and stable observation ordinal. Retain consumed keys through the reconciliation window. Predict continuous motor and steering responses locally. Reserve award reveals, deflections and outcome pulses for accepted observations. A corrected prediction can remove a transient trail without emitting an inverse impact. On silent replay seek rebuild pose and active loops at the destination, marking earlier observations consumed. A deliberate replay pass can play sounds again under a new playback generation. Keep replay vibration off by default.

## Inspection reel

Capture a fixed input sequence at 30, 60 and 120 display frames per second. Compare at common ticks with camera shake disabled. Verify the valve phase after ten ticks at steady 12 m/s is −5 radians relative to start before wrapping. Confirm the inner steering orientation, grip error, grounded ribbon continuity and unsupported wheel decay. Repeat with a reverse roll and a discontinuous rescue.

Force a charge of 149 followed by release, then repeat with 150. Check one and two fins respectively, the correct powered intervals and one ignition each. Seek into an overlapping Coil Jet and verify there is no new ignition. In a four-seat run send the same bell deflection twice across a reconnect, check one shared sound, one contact reaction and no pulse on the other devices. Repeat in quiet, reduced-motion and vibration-off modes. Compare the race state and classification across all presentations.
