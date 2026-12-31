---
id: tracks.cup
domain: tracks
depends_on: [world.course]
produces: [four original circuit definitions, authored road geometry, gate and grid layouts, course staging]
---

# Workshop Cup

Four crews on an island repair their own delivery roads and race on them at the end of the shift. Lantern Quay teaches a clean corner exit. Kiln Steps makes the driver choose when to brake over a crest. Kiteworks Ridge rewards joining bends without an extra steering correction. Tidal Foundry asks the driver to change lines while managing a stored tool. The roads have different elevations, corner spacing, widths, approaches and landmarks. Each has a continuous drivable main line. A first result requires no knowledge of hidden cuts, timing tricks or collectible objects.

![Workshop Cup routes, start diamonds, ordered gates and height profiles](../assets/course-atlas.svg)

The atlas has a consistent north orientation and a separate fit per panel. Profiles use the same vertical scale across panels. Use the [course contract](../world/course.md) to compile the full roads. The diagram illustrates the submitted centerlines. Its stroke width is a map treatment. It cannot serve as a collision surface, minimap hit region or distance scale.

## Source interpretation

The following tables supply one complete source per circuit. Each row defines an authored knot with east and north displacement in meters, height in meters, full road width in meters and bank in degrees. Convert east E, north N and height H to world point (E,H,−N). A positive bank lifts the right side when moving forward. Indices wrap around the closed loop. G0 sits at knot zero, faces along the initial direction of travel and counts as finish only under the ordinary lap guards. All other gates use increasing centerline station. No launch track has an alternate gate order.

For consecutive knots Pᵢ and Pᵢ₊₁ produce a cubic Bézier with controls

```text
B0 = Pᵢ
B1 = Pᵢ   + (Pᵢ₊₁ − Pᵢ₋₁) / 6
B2 = Pᵢ₊₁ − (Pᵢ₊₂ − Pᵢ)   / 6
B3 = Pᵢ₊₁
```

Perform that conversion in exact units before rounding each control coordinate to the nearest millimeter. The tables contain integer meters, so no sixth in this conversion produces a half-millimeter tie. Submit the controls themselves. Interpolate full width and bank linearly by the local cubic parameter t, without applying the position smoothing formula to either scalar. A centered tangent at a knot is shared by both incident spans. At a closed seam use cyclic neighbors. Do not duplicate the first knot inside the cyclic input.

The positions are deliberate uniform centered differences. A curve library configured for centripetal intervals by default will produce a different road. Use explicit controls or the identical coefficient rule. The [parameterization note](../research/notes/splines.md) explains the tradeoff. All release checks apply to the frozen millimeter controls, including any derivative jump induced by quantization in imported revisions.

Reference stations use three-dimensional length, measured on the submitted cubics. Approximate readings in the tables are for independent checks. Place a gate using its specified integer distance along the compiled road, even when the displayed knot rounds to nearly the same station. A gate at 136 m on a rising section is not necessarily 136 m from the origin in either map coordinate.

Each race starts on the two-column grid at signed stations −5, −10, −15 and −20 meters, with −2 meters lateral for odd places and +2 for even places. Wrap negative station into the previous geometric circuit for pose only. A grid pose cannot count as a completed sector or lap. Align each chassis to the local road at its own row. Do not use one flat plane covering the entire grid. Grid cells, timing beams and sponsor decorations must preserve the unobstructed view into the first sector.

## Geometry tables

### Lantern Quay

Reference length 906.10 m. Gate stations in meters, in order from G0, are 0, 142, 290, 438, 588, 745.

|Knot|East|North|Height|Width|Bank °|Approximate station m|
|---:|---:|---:|---:|---:|---:|---:|
|0|0|0|0|16|0|0.00|
|1|0|70|0|16|0|70.15|
|2|25|130|1|16|-4|136.20|
|3|90|155|3|15|-3|206.97|
|4|152|140|5|14|-3|271.66|
|5|205|93|6|14|-4|343.17|
|6|222|30|5|15|-4|409.61|
|7|190|-25|3|15|-3|473.87|
|8|156|-82|1|15|3|540.40|
|9|141|-153|0|15|-5|613.85|
|10|73|-180|0|16|-5|689.02|
|11|15|-145|0|16|-5|758.85|
|12|0|-70|0|16|0|836.05|

### Kiln Steps

Reference length 1063.85 m. Gate stations in meters, in order from G0, are 0, 129, 264, 384, 506, 630, 761, 904.

|Knot|East|North|Height|Width|Bank °|Approximate station m|
|---:|---:|---:|---:|---:|---:|---:|
|0|0|0|0|15|0|0.00|
|1|0|64|1|15|0|64.13|
|2|21|124|6|14|-6|128.81|
|3|82|150|11|14|-6|196.77|
|4|144|125|15|13|-5|264.42|
|5|201|140|19|13|5|324.13|
|6|254|116|20|13|-6|383.81|
|7|260|58|17|14|-7|444.11|
|8|214|19|14|14|-7|505.79|
|9|148|10|10|14|4|573.11|
|10|121|-37|7|14|6|629.98|
|11|161|-89|6|14|6|696.51|
|12|155|-151|3|15|-7|760.84|
|13|91|-181|0|15|-4|833.34|
|14|28|-154|0|15|-5|903.83|
|15|0|-78|0|15|0|985.68|

### Kiteworks Ridge

Reference length 1231.31 m. Gate stations in meters, in order from G0, are 0, 136, 278, 411, 540, 678, 808, 941, 1077.

|Knot|East|North|Height|Width|Bank °|Approximate station m|
|---:|---:|---:|---:|---:|---:|---:|
|0|0|0|0|14|0|0.00|
|1|0|68|2|14|0|68.28|
|2|-31|127|7|13|5|135.82|
|3|-5|184|12|14|-8|200.82|
|4|68|201|18|14|-5|277.76|
|5|113|153|22|12|-8|345.73|
|6|111|89|24|12|5|410.89|
|7|165|62|27|12|8|474.02|
|8|211|107|25|12|8|539.77|
|9|270|87|21|13|-8|604.84|
|10|278|17|16|13|-6|677.69|
|11|222|-13|13|13|-5|742.47|
|12|180|-61|10|12|6|807.60|
|13|205|-120|8|12|5|873.04|
|14|168|-174|5|13|-7|940.80|
|15|100|-167|2|14|-6|1010.33|
|16|39|-143|0|14|1|1076.72|
|17|0|-75|0|14|0|1155.97|

### Tidal Foundry

Reference length 1127.92 m. Gate stations in meters, in order from G0, are 0, 135, 270, 405, 529, 655, 786, 917, 1020.

|Knot|East|North|Height|Width|Bank °|Approximate station m|
|---:|---:|---:|---:|---:|---:|---:|
|0|0|0|0|14|0|0.00|
|1|0|72|0|14|0|72.40|
|2|40|118|1|13|-8|135.19|
|3|105|110|3|13|-6|201.67|
|4|159|151|7|14|7|270.47|
|5|229|141|12|14|-7|342.89|
|6|255|87|14|12|-9|405.44|
|7|210|46|14|12|-9|467.91|
|8|151|35|12|12|7|528.73|
|9|130|-18|9|12|9|588.55|
|10|186|-52|6|13|7|655.09|
|11|240|-91|3|13|-6|722.70|
|12|227|-150|1|12|-9|785.58|
|13|169|-168|0|12|-6|848.65|
|14|122|-120|0|13|-6|916.60|
|15|78|-90|0|13|7|970.34|
|16|30|-97|0|14|-7|1019.78|
|17|0|-55|0|14|0|1072.63|

## Shared dressing and gameplay layers

All station ranges below are half-open meter intervals. Outside a declared surface patch use asphalt. Lateral zero follows the centerline. A named full-width patch covers the road between its drivable boundaries. A signed side band is measured in meters from the indicated edge inward. Shoulder treatments are outside the regular drivable width. A visual seam between materials must have no physical step unless an authored collision feature specifies one. Do not bake road markings into the contact classifier.

At a supply row place three independent item pickup locations at signed offsets −0.30W, 0 and +0.30W using local full width W at that station. Apply the common item contract for availability and eligibility. The row's identity consists of course revision, row ordinal and lane ordinal. Expose the same silhouettes on every course. Tool-free modes suppress both pickup volumes and presentation. An inactive row cannot behave as an invisible bump.

Use the following authored placements. These courses require no mandatory launch ramp. Elevation follows the cubic. A road roller, plank seam or printed chevron has no additional vertical impulse. A later ramp variant requires its own course revision and landing sweep.

|Course|Full-width surface intervals|Pickup rows in meters|Visible shoulder treatment|
|---|---|---|---|
|Lantern Quay|Timber 192–255 and 435–500|80, 318, 546, 812|Packed apron beyond the left edge on 115–220. Sand on the outer beach at 390–535.|
|Kiln Steps|Packed 208–298 and 505–590. Metal 765–817.|85, 282, 464, 704, 943|Sand outside the kiln yard at 240–315. Packed runoff on the left at 715–790.|
|Kiteworks Ridge|Timber 212–280 and 548–617. Metal 915–990.|95, 308, 569, 779, 1019, 1188|Grass outside the valley bend at 100–185. Packed service aprons at 430–510 and 835–895.|
|Tidal Foundry|Metal 178–250 and 552–632. Timber 753–820.|92, 259, 449, 678, 871, 1053|Sand outside the apron at 226–288. Packed maintenance strips at 480–530 and 920–992.|

Where the physical envelope allows, provide a two-meter rideable shoulder with the listed material. Default to grass elsewhere. Place the ordinary containment rail at the outer limit of that shoulder and support it with a smooth, continuous proxy. Visual scenery beyond the rail must not create a closer invisible boundary. Where visual bridge decking spans the shoulder, extend its painted planks under a clearly differentiated low-grip safety strip without changing the main surface. Any local loss of shoulder or new fall zone is a change to the compiled collision release.

Establish the following hierarchy for visual direction. Directional boards point into the bend, distance posts count down to its entry and a unique exit landmark is visible through it. By default use three bars at the far post, two at the near post and one at turn-in. Place boards outside the collision line. They cannot conceal another vehicle, create an alternate route promise or reuse item warning shapes. At a hard-to-read change of direction, show the current bend on the near board and the following bend on a separate farther board with different scale. A left-right combination is not a fork.

## Lantern Quay

This is the first unrestricted practice venue. The player starts on a long waterfront promenade with the tide clock ahead and left. The right side carries rows of indigo workshops and pale canvas roofs. The lower end of the loop passes a dry dock. Lanterns are physical fixtures on posts outside the rail. Keep the noon lighting bright enough that a headlight or glowing marker never becomes a required steering cue.

**Opening to station 290.** Start at a generous width with no collection while the grid releases. The first row at 80 m asks for a lane choice before the right bend. A wide exterior line remains viable. The pale timber deck enters after the initial steering commitment. Give the deck a visible transverse border before the change so a novice can identify its duration. Broad, low buildings on the inside preserve sight to the end of the first arc.

**Station 290 to 588.** The largest elevation is gentle. Frame the harbor crane over the outgoing straight so it remains a direction cue when the dock itself is hidden by traffic. The second deck ends ahead of the left correction. Change the edge pattern on the approach to the reverse bend. Place the row at 546 where the player can choose to prioritize exit position over collecting a tool.

**Station 588 to finish.** The turn near knot 9 is tighter than the opening. Provide paint and board spacing that permit early braking. A row of noninteractive stacked boats follows the outside arc and points toward the timing tower. Do not place a decorative pier along a tangent that could read as a shortcut. The straight after the final supply row gives a player time to recover from a missed pickup and align for the line.

In a teaching pass ask the driver to finish with no contact, then compare sector times while trying a later apex through the dry dock. A faster lap with a missed gate cannot become a ghost. For each speed class capture an early brake, a late brake with recovery and a neutral coast through the timber seam. Require an unobstructed novice line even when the user chooses no tool.

## Kiln Steps

Clay workshops climb the hillside on the outbound leg. Each roof terrace sits below the next one and the kiln vents become progressively larger. The high point is identified by a broad crown of ceramic fins. Return through a low cutting with open sight beneath a conveyor. All pots near the road are fixed scenery with clear setbacks. A falling shard is never implied by a particle effect.

**Lower ascent.** The first turn begins before the player reaches the highest part of the incline. Keep a continuous central guide under the lamps and use outside fencing to carry orientation over the crest. The first packed section takes the driver through a change in lateral loading. The second pickup row comes near the end of the material rather than exactly at its first instant. A driver braking outside should be able to miss the row cleanly.

**Upper loop.** At knots 5 to 8 the road transitions from the ridge approach into the descent. A white workshop chimney is a fixed landmark after the turn. Preserve sight to the next board above the foreground track with both a low chase camera and the higher assisted camera. The art team must test the view while trailing two larger-bodied karts. Silhouettes cannot swallow the first reliable indication of the dropping road.

**Return through the cutting.** After the second packed section the road hooks around knot 10. Mark this corner earlier than the opening turns. It is a deliberate braking test. The route first bends toward the workshop walls and then away. The conveyor crosses well above the permitted vehicle and camera envelope. Its supports are each outside the recovery region. The metal deck on the next arc has no modeled gaps across its seams.

The local time challenge compares entry speed, minimum speed and time to reapply throttle around the central hook. A record must remain valid if the driver never picks up an item. Observe whether the faster player actually gains on exit or only carries a higher entry speed before hitting the outside rail. The replay graph should make that distinction apparent.

## Kiteworks Ridge

An island kite workshop has suspended its test fabrics over the valley. Large triangular sails serve as landmarks, with thin connecting lines kept well outside the road silhouette. The sky and pennants may animate in a coherent wind direction. Wind has no hidden handling effect. Provide a reduced-motion treatment with fixed folds so the directional landmarks remain recognizable.

**Valley climb.** A slight left off the start flows into a right bend before the first bridge. The horizon should rise behind the road. Use posts of increasing height to mark the next ridge and avoid dressing a solid wall directly across a crest. The first timber run climbs above the surrounding fields. A climbing driver's camera must not lose the near road plane while looking toward distant scenery.

**Ridge switch.** The road descends in plan toward knot 6 while still gaining physical height. The highest knot, 7, is a sharp left turn. Place the first hard-braking warning on its approach, visible before the prior steering action is complete. Wrap the outside safety board around the curve with a continuous arrow rhythm. Keep a distinct color and profile for the next bridge. A driver can take a measured inside line or a wider faster entry with later correction. Both paths remain subject to the same rail contacts.

**Leeward return.** The second bridge leads into a wider outward arc, then a sequence of opposing steering inputs. Break long skyline repetition with a stepped fabric warehouse after knot 10. The final metal walkway is visually narrow, yet its actual drivable span remains the authored width. Do not bring visual edge rails inward to heighten tension. The final supply row is close enough to the line to make an item decision carry into the next lap under the race rules.

Use this course for camera checks in vertical split-screen. The outgoing road can occupy a small part of the viewport at the top turn. Require a clear view of the first direction indicator even when the field of view is constrained. Test recovery downstream of the steepest visible bend with a pursuer immediately behind. Any recovery shortcut that skips a required gate invalidates the test.

## Tidal Foundry

The course follows an island casting yard with tide gauges, blue metal decking and narrow painted side strips. Animated water below the bridges, steam beyond the rails and distant moving cranes give the impression of a working harbor. The road geometry and timed surface changes stay entirely authored. A plume must never signal a hazard that the simulation does not contain.

**Outbound weave.** From a flat release turn right toward the metal deck, then change direction through the receiving yard. A tall dial to the left of the casting shed provides the fixed heading reference. The road narrows after the outer quay. A player following an opponent must still see the stripes announcing the first deck. A collection at 259 should require a deliberate lane change only if the driver took a conflicting line through the preceding turn.

**Central switchback.** At the nearly equal elevations around knots 6 and 7, two distant parts of the road can be visible together. Separate the nearer road with a continuous low wall and different paving rhythm. Avoid a large floating arrow above the farther section that would invite a direct cut. The second metal span crosses a sharp direction change near knot 9. Keep the exit marker visible through the opening of the overhead gantry.

**Final yard.** The road wraps back past the timber area, turns toward the tide gauge and then changes direction twice before the starting straight. This final sequence is the most sensitive to an inside edge that folds back on itself. Use the submitted knot 16, not an approximate outline copied from concept art. The slight rise of the rail paint at the apex is decorative. A tight exit can leave the player on the opposite side from a preferred pickup. Never pull a kart across the road to award it.

Test a three-lap race with several drivers arriving together at the central switchback, a time trial without objects and an online correction just before the last bend. Compare the same observed steering line at different rendering rates. The section should reward setting up a sequence rather than a single late press. If all legal opponents hit the same wall, review their preview horizon, feasible speed and control response before changing the global grip.

## Course production and edits

Every delivered course includes its frozen route, width and bank data, observed limits, strip boundaries, gate distances, surface zones, grid poses, pickup identities, rail collision, legal recovery set, directional landmarks, minimap path, camera exclusions and allowed modes. Group these references under a single immutable gameplay revision. Cosmetic alternates can share a revision only after confirming identical contact, visibility-critical information and timing behavior.

A road editor working on one knot must regenerate the affected neighboring spans and every downstream station-dependent object. A gate defined at a meter mark can shift in world space even when its number stays the same. Reproject item rows, grid and visual supports and compare their physical clearance. Show a difference map and require review of altered braking sightlines. Existing ghosts must keep their old course revision or become unavailable with a clear reason. Never silently play them on a changed line.

The map artwork is derived from the same route input and can be regenerated in any vector renderer. For a north-up view, fit the horizontal position bounds with equal scale on both axes, reverse north for downward-positive screen y and add exterior padding for labels. Draw the centerline as a cubic with the supplied controls, identify G0 by a contrasting diamond and place numbered marks at the corresponding station samples. The height strip uses station on its horizontal axis and world height on its vertical axis. Do not use segment number as uniform horizontal distance.
