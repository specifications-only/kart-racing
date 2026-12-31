---
id: presentation.studio
domain: presentation
depends_on: [tracks.cup, racing.vehicle, racing.items]
produces: [original driver roster, editable kart reference, environment art and lighting, tool silhouettes]
---

# The island workshops

The Workshop Cup is a race between repair crews. An otter in a teal cap has fitted brass headlamps to a short single-seat chassis. A puffin has sewn a folded kite into a shoulder patch. A retired tide gauge at the foundry now carries the finish clock. The world feels built from rounded enamel panels, canvas, painted timber, castings and parts that could plausibly be repaired with the tools in a small shop.

From the chase camera the driver reads three things first. Where does the road go? Which part of the road can the kart use? Is the object ahead another driver, a collectible or an active threat? A workshop detail can reward someone inspecting the garage but must never win attention over one of these questions during a race.

![Pippa in the teal workshop kart](../assets/pippa.png)

The supplied [original kart and driver model](../assets/pippa.glb) is an editable 3D reference for proportion, materials and articulation. The image shows the model under studio light. The asset is a static assembly with named pivot groups. It has no hidden movement, race logic, simulated collision mesh, finished character skeleton or authored animation clips. Use the following production rules to build the racing version.

## Reference asset import

Import in meters with +Y up, +X to the driver's right, forward along −Z. The asset origin is on the ground beneath the vehicle center. The [vehicle simulation](../racing/vehicle.md) uses its mass center. At level rest place the reference origin 0.38 m below that center. Apply the same fixed local conversion when the chassis rotates. Independently move the wheel groups to the simulated hub locations and apply steering and rolling rotations there. Avoid applying the mass-center offset a second time to the wheel hierarchy.

|Reference node|Ground-relative center in the exchange basis|Production use|
|---|---|---|
|FrontLeft|(−0.445,0.200,−0.570)|Left steering and wheel spin pivot|
|FrontRight|(0.445,0.200,−0.570)|Right steering and wheel spin pivot|
|RearLeft|(−0.445,0.200,0.570)|Left driven wheel spin pivot|
|RearRight|(0.445,0.200,0.570)|Right driven wheel spin pivot|
|Head|(0,0.626,0.090)|Pippa's head, ears, whiskers and goggles relative to the neck|

The inspected static envelope is 1.70 m long, 1.15 m wide and approximately 1.045 m high. The rated visible height limit is 1.05 m. The small clearance above Pippa is intentional. Keep the driver inside the approved silhouette when deriving idle and steering poses. Extreme trick gestures require a separate approved transient visual envelope with no effect on collision or pickup sensors.

Check the imported handedness by reading the lettering or supplied garage labels and turning the wheels to the driver's right. The positive-X front group must turn toward positive X when the vehicle faces −Z. The rear spoiler is at positive Z. Render the view from both front quarters and from behind. A reversed Z conversion puts the spoiler above the headlamps in the chase view and can make the right wheel steer against the vehicle.

Material names in the reference include Enamel, Porcelain, Brass, Signal, Ink, Tread and Brushed. The driver adds Coat, Cheek, Whiskers, Eyes and Tint. Group by semantic finish when producing a lower-detail mesh. Never collapse movable wheels into the chassis merely because their materials match. The small decorative fasteners and whiskers can use simplified shapes or texture detail for distance. Keep the original unoptimized source available for regenerating each approved quality tier.

## Form language and crew

Eight mechanics use one shared chassis envelope and driving model. Each driver needs a distinct front portrait, rear silhouette, side profile, reaction and workshop prop. Hues are secondary identifiers. Use an easily read personal mark and roster number on garage cards, seat tags and comparison views. A player's starting position and current rank are different numbers. Do not paint race position permanently onto the vehicle.

|Roster|Mechanic|Identification from behind|Primary material accents|Personal mark|
|---|---|---|---|---|
|01|Pippa, otter|Round low cap with small circular ears and two raised lens rims|Sea green and vermilion|Twin washers|
|02|Tuck, tortoise|Shallow scalloped shell, close helmet and broad collar|Olive and warm ivory|Six-sided socket|
|03|Mio, cat|Two triangular ear covers with a flat seam between them|Deep navy and lemon|Bent carpenter square|
|04|Dax, badger|Wide central helmet stripe with paired dark side panels|Graphite and copper|Striped level|
|05|Uma, rabbit|Two long padded ear sleeves swept backward in parallel|Lilac and charcoal|Looped cable|
|06|Rue, red panda|Rounded side tufts and a banded tail secured behind the seat|Russet and pale blue|Three brush marks|
|07|Bo, puffin|High round crown and short side flippers within the shoulder line|Ink, white and tangerine|Folded sail|
|08|Kit, fox|Narrow swept ear tips flanking a tall center seam|Coral and dark turquoise|Split pennant|

**Pippa.** Use the model's broad muzzle and tiny whiskers, teal kerchief, orange work suit and white gloves. A pair of brass-rimmed lenses sits on the cap, leaving both eyes readable. The garage action is to polish one lens with the back of a glove and check the steering linkage. The cap and goggles move with the head. Keep the seat back below the neck pivot so Pippa can glance to either side.

**Tuck.** Fit the shell directly into a recessed backrest. The curved shell plates echo a hand-built tool drawer with a hexagonal center panel. The head extends forward slightly at speed and draws in during hard braking without disappearing. Use a slow double-check of the belt buckle as the selection pose. The shell does not act as a shield. The actual Patch Bell has its own distinct deployable appearance.

**Mio.** Shape the ear covers as short triangular folds in a navy head wrap. Use a contrasting yellow front panel and a small square badge on one glove. A quick ear flick precedes a glance toward the nearest rival. Keep the tail tucked alongside the seat and outside the rear axle. Avoid loose parts trailing across the race number.

**Dax.** Build a compact square jaw and dark rounded ears just beyond the stripe. Wide shoulders emphasize the mechanic's deliberateness. A short copper ruler stored behind the seat remains flush with the shell. During selection Dax checks whether the steering wheel is straight and nods. The design should read clearly as a different character even when all the painted panels use the same team color.

**Uma.** The two ears fold backward above the seat rather than standing a full head above the other racers. Keep separate roots, a firm first joint and a damped outer joint. They can lag slightly under a quick turn but cannot whip through the spoiler or cover a rear warning. The garage action tightens a strap around the ear sleeves. Neither ear is a collision sensor.

**Rue.** A white cheek surround and two distinct forehead spots frame the face. Give the red coat large solid color regions that remain readable at speed. The tail wraps into a padded recess behind the driver, with broad cream and rust bands visible from the rear quarter. In the garage Rue adjusts a brush roll and looks at the paint swatch on the current kart.

**Bo.** A bright beak projects forward below eye level and stays above the steering rim throughout the head range. Use flipper-like sleeves with short articulated glove cuffs so the hands stay on the wheel. The rear profile is a clean black oval with a white lower band. A selection pose folds a small paper sail, then stores it before the start.

**Kit.** Separate Kit's ears with a visible center seam and a backward lean, contrasting with Mio's upright shapes. Use a tapered muzzle and a short chin guard. The scarf ends are tucked into the collar. The selection pose tests a small canvas wind indicator clipped to the garage bench. Do not bring the indicator onto the circuit as a false Signal Kite.

Each entry can adopt a shared workshop paint scheme. Preserve facial patterns, silhouette-specific seams and personal marks through recoloring. For duplicate characters use a local seat badge or outline, a legible name and distinct assigned numerals. Avoid turning a player's color preference into a hidden advantage through camouflage. Test duplicates in front of both bright metal and dark tunnel scenery.

## Kart assembly

Use the same short hood, four exposed tires, broad side bumpers and rear motor silhouette across equivalent cosmetic bodies. The steering column must lead into the chassis. Visible suspension pieces should reach their pivots through full travel. Mount decorative exhausts behind the seat and below the spoiler so bursts cannot cover the next direction marker. Add underbody detail for occasional airborne and recovery views. Keep the underside opaque.

The wheels have a 0.20 m radius and 0.20 m nominal width. A bright ring on the rim helps the player read wheel rotation. Do not use a dense repeating spoke pattern that appears to spin backward at ordinary racing speed. At high angular velocity blend narrow details toward their angular average while retaining longitudinal displacement of a few broad accents. A stopped wheel must become sharp again.

The seat and driver share the sprung body motion. Give the steering rim a visual pivot independently of front wheel yaw. Mount the rear-view indicator, if present, on a short rigid bracket. Cosmetic variants can alter the grille, paint stripe, cab upholstery and tool rack. They must preserve the approved contact geometry, chassis origin, field of view, wheel centers, tool launch positions and all advertised appearance limits.

For the production pass validate the front corner clearance while steering at maximum lock, the tire-to-pod gap with full suspension compression, the helmet's rearward path at a banking transition and the glove path through a steering reversal. The supplied model is a reference pose. Resolve any intersections by revising visual geometry or skinning, without moving the simulated axles or changing grip.

## Course identity and scenery

Use the original [route atlas](../assets/course-atlas.svg) and [course placement contract](../tracks/cup.md). Each road has a background silhouette visible before the first major turn, a unique sequence of material changes and a landmark near the last braking point. Direction indicators stay consistent across the cup so a player can use the first course to learn the rest.

|Road|Horizon|Near-field rhythm|Finish approach|
|---|---|---|---|
|Lantern Quay|Low roofs, tide clock, harbor crane|Rounded bollards and canvas awnings|Stacked boats and a narrow timing tower|
|Kiln Steps|Stepped roofs and fluted kiln crowns|Fired tile bands, exposed stair landings|Conveyor overhead and ceramic fins|
|Kiteworks Ridge|Triangular fabric sails across a valley|Alternating fence heights and timber braces|Long warehouse roof and low field walls|
|Tidal Foundry|Circular casting yard and tidal dial|Iron brackets, vent strips and blue deck plates|Open gantry, tide gauge and flood markers|

Build scenery in three spatial layers. The playable strip and immediate corridor use stable physical scale and verified clearance. The workshop yards beyond the rail can use limited moving machinery and spectator motion. The distant island and harbor provide the horizon. Use real depth and terrain parallax. A billboard is acceptable for a tiny distant silhouette when it remains plausible across all player cameras. A single flat background should never be warped to mimic a road climbing under the kart.

Road contacts have a stable visual mapping. Asphalt uses a warm charcoal grain, timber has staggered transverse boards, metal uses long ribbed plates, packed ground has irregular compressed bands, sand has soft wind ripples and grass has broad clumps outside the seam. Use shape and reflectance as well as color. The graphic boundary follows the physical surface transition. At large viewing distances fade microtexture before fading the material difference itself.

Directional boards share a high-contrast chevron and a thick mounting profile. Braking posts use a decreasing count of bars. A closed maintenance path has a solid cross-board and a visibly continuous boundary. A decorative arch cannot span a forbidden exit in a way that looks like an official gate. Background lights do not pulse in the same sequence as the countdown. Keep reflections and mist low near the racing line.

## Workshop tools

The [tool rules](../racing/items.md) govern award, availability, targeting, impact and expiry. The item rack shows a clear icon derived from each physical prop, with a matching stationary silhouette and short accessible name. The world presentation uses the same recognizable outline. Preserve the distinction between an uncollected neutral socket and the actual tool a rival is using.

|Tool|Prop|Active indication|End indication|
|---|---|---|---|
|Coil Jet|Open spring in a short cylinder|Spring unwinds along two short rear jets|Nozzle closes and the visible trail ends|
|Patch Bell|Ribbed brass bell on a folding bracket|Bell opens into a faceted canopy with an unobstructed center|Canopy folds or breaks into a few brief brass sparks on consumption|
|Gum Reel|Roller with a visible trailing ribbon|Strip laid on the road has a dotted unarmed boundary, then solid tread teeth|Strip retracts into a short curl|
|Tin Skipper|Short rotating bolt with a large faceted head|Readable forward travel and visible contact burst on each actual rebound|A final impact collapses the rotating outline|
|Draft Fan|Three broad blades in an oval cage|Air stream from the selected wake curls into the front intake|Intake shuts when the coupling ends|
|Signal Kite|Diamond fabric body with two short bent tails|Target warning and kite approach remain spatially distinct|Kite folds on resolution or drifts away harmlessly at expiration|

A neutral socket is a hollow, rounded workshop crate with a cutout wrench shape and a central soft light. Keep its presentation centered at the declared sensor position. If the crate rocks, limit the motion to the sensor envelope. An unavailable row member leaves a dim lane marker where permitted. An upcoming respawn can show the brief advance signal defined by the tool contract. No crate appears claimable until the actual generation is live.

## Lighting and accessibility

Light the island with a broad high sun, soft ambient sky and contact shading below the chassis. The vehicle needs a readable edge against every road. Keep clear-sky highlights below the point where a white glove merges with a rail. A brass fitting should exhibit a colored reflection, enamel a light neutral reflection, canvas a broad diffuse return and tires a low grazing sheen. Decode color textures for linear lighting and tone-map once per viewport. Avoid auto-exposure pumping when the camera passes under a gantry.

Each gate, obstacle boundary, targeted effect and active road marking has a secondary shape cue. A reduced sensory mode removes decorative confetti, repetitive motion and heavy trails. It retains the physical silhouette, direction, attack timing and approved response choices. The art test set includes a monochrome view, an unusually bright display simulation, a low-resolution quarter-screen and a high-contrast assist view. A design that communicates the next turn only through hue fails even if its single-player screenshot is attractive.

Group meshes by distance and update frequency. At the nearest level retain hand contact, driver profile, wheel centers, steering response and principal material breaks. At middle distance collapse small fittings and facial details. At long distance keep the character silhouette, moving tires, body outline and active threat state. Use hysteresis at level boundaries and align all versions to the same pivot. A rival cannot disappear because it dropped out of the high-detail budget. If the exact skin fails, use a compatible neutral chassis with the correct player identity and display the fallback in the garage.
