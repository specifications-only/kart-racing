---
id: contracts.invariants
domain: contracts
depends_on: [operations.delivery]
produces: [state predicates, numerical bounds, liveness and proof obligations]
---

# Formal obligations for a race

These statements define the properties an implementation must establish and the assumptions needed for each. Distinguish exact integer and graph properties from numerical tolerances and empirical handling behavior. A sampled drive through one bend cannot prove an entire track regular. A verified lap counter cannot prove that the camera provides a usable sightline.

## State and transition types

Let C be a validated immutable event configuration and S=(t,P,V,W,R,I,A,N,H,E) a finite world. Here t is the next tick, P the phase, V the slot-to-body map, W wheel and world contact state, R route evidence, I tools and timers, A controller memory, N accepted input and session state, H classification and profile receipts, and E the ordered event history. A transition consumes a complete admissible input map U and scheduled authority decisions D. Define Step(C,S,U,D)=(S′,observations).

Valid(C,S) includes the identity, numeric, resource, route, ordering and receipt predicates below. Initialization requires a consistent release, complete referenced content, unique occupied grid seats, nonintersecting poses, no earned gates, initialized streams and a known countdown. The empty history has no result. A resumed event must be derived from a validated earlier state and applicable accepted suffix. Prove initialization separately for fresh starts, saved cups, restored checkpoints and network handbacks.

For each transition specify read set, write set and guard. Require validity preservation, unchanged fields outside the write set and one status per requested command. A denied tool activation can produce a diagnostic while leaving the tool held. A phase transition can clear inputs deliberately. An inaccessible menu command cannot create a driver command. A rejected membership cannot alter a live roster. A replay step cannot change persistent achievement ownership.

## Tick and ordering

An active physics step increases the next tick by exactly one. Presentation-only work leaves all authoritative simulation fields equal. A local pause permits stuttering of simulation state while UI state changes separately. An online overlay does not introduce global stuttering. For a time accumulator with input nanoseconds nᵢ and initial residual a, prove executed ticks plus backlog equals floor((a+120Σnᵢ)/10⁹) in the absence of declared interruption and the remaining fractional residual is the corresponding nonnegative remainder.

All event ordering keys are tuples with a stable final discriminator. A tie on geometric time cannot depend on arrival order, allocation address, thread scheduling or viewport. Show that two candidate sets containing the same admissible witnesses yield the same ordered accepted effects. Distinct observations for one consumed socket compete under one generation. A second application of the winning event cannot change ownership again.

For a fixed event release, identical canonical initial state, input history, scheduled decisions, random stream states and compatible arithmetic, prove equality of subsequent canonical states by induction over the step relation. An approximate numerical implementation must prove or test refinement separately. Small position error can alter a future event order. A replay with an equal final placement alone is insufficient evidence of identical steps.

## Geometry

The route is a finite graph. Each normal lap has at least one distinct non-start mandatory gate. Every permitted branch between gates is finite and rejoins the designated common successor. The positive arc-length coordinate increases along every oriented continuous centerline. Precondition derivatives and projected directions remain above the declared degeneracy tolerance. Where a track includes a structural discontinuity, require an explicit transition and landing envelope.

For a cubic segment with control points Pᵢ, the length lies between its endpoint chord and the sum of distances between successive controls. Subdivision preserves the curve and narrows the cumulative interval. Bound the total approximation error by summing accepted leaf bounds. For a derivative segment obtain a conservative lower bound on speed from the distance between the derivative control hull and the origin. A zero lower bound requires subdivision or stronger analysis. A sampled nonzero derivative alone cannot exclude a cusp.

At any regular road frame, T,R,N have unit norm, pairwise zero dot products and R×T=N. Prove the zero-bank frame from cross-product identities and the banked frame by the orthogonal two-axis rotation. The right offset at positive bank has positive upward component. At a shared seam, corresponding swept positions agree within the release tolerance. Require no inverted cells and no prohibited overlap across nonadjacent spans. A crossing at different decks must respect the three-dimensional clearance envelope.

A spatial broad phase is sound when every actual narrow-phase intersection in the examined interval belongs to at least one candidate pair. For a rotating body with support radius r, every point velocity is bounded by center speed plus ‖ω‖r. Relative bounds add by triangle inequality. Therefore a positive gap g cannot close in less than g divided by the positive speed bound under the proposed piecewise motion. Recompute after each velocity-changing event. A bound computed before a new impulse cannot certify the rest of the tick.

## Physics properties

For valid supports wheel normal forces lie in [0,2400] N and an unsupported wheel contributes no tire force. The axle transfer is equal and opposite in scalar load and respects both wheel limits. On horizontal resting support with the stated neutral geometry the sum of forces cancels gravity before quantization. A symmetric unsteered flat test produces zero net yaw torque up to declared numeric error. A contact with invalid orientation cannot enter the support calculation solely because it has a small distance.

For positive tire limits X,Y and raw vector (D,W), scaling by max(1,√((D/X)²+(W/Y)²)) places the result in the closed normalized ellipse. This follows directly by squaring the common divisor. Zero limits need explicit component branches to avoid division. Lateral tire work against relative lateral slip is nonpositive under the passive damping model. Engine force and maneuver impulses are declared energy sources. No general monotone total-energy theorem applies while those inputs are active.

For an isolated passive central contact with finite inverse response K>0, normal relative speed g<0 and restitution e in [0,1], impulse j=−(1+e)g/K results in normal relative speed −eg. The kinetic energy change in that direction is −(1−e²)g²/(2K). Equal and opposite impulses conserve pair linear momentum for two dynamic bodies. A fixed wall exchanges momentum with the environment. An iterative multi-contact solver needs bounded residual checks and separate evidence. Do not transfer the isolated identity to arbitrary overlapping constraints without proof.

For any valid orientation the mass inertia is positive definite. The inverse response of a dynamic body has positive translational term and nonnegative rotational term. A static-static pair has zero response and must be filtered. Near-zero rotation increments use a continuous limit. Every canonical orientation reconstruction must yield unit norm within tolerance, or the step takes its defined fault path before publication.

## Gate prefix and cut exclusion

Define the infinite expected sequence for an ordinary closed route as G0 followed by repeated G1,…,Gn,G0. Let k be the accepted prefix length. Before launch and before the initial G0, k=0. For k>0, completed laps equal floor((k−1)/(n+1)). The next element is determined solely by k. Each credited crossing appends exactly the expected next symbol and carries an admissible continuous directed witness on the corresponding route. Reverse motion, presentation transitions and invalid reentries cannot append.

Induct on ordered crossing events. An ineligible observation preserves the prefix. An eligible observation appends one symbol and consumes the corresponding arm. At the first G0 the formula remains zero. Exactly one increment occurs on completing each subsequent full gate block. No rescue movement or post-finish cruise may change k. A final record requires k=1+targetLaps×(n+1). A cut that could physically reconnect beyond a missing mandatory gate cannot satisfy the required witness.

A continuous trajectory may move backwards and subsequently re-cross valid terrain. Preserve the earned prefix and compare current physical progression separately. Prove that the provisional ranking function is a total order after stable tie keys, that an unfinished racer cannot outrank a verified finisher and that two identical displayed milliseconds can retain their exact distinct underlying times.

## Tool ownership and effects

Each pocket is empty or holds one award under a unique occurrence identity, including any reveal stage. For socket generation g at most one accepted award consumes it. For a legal use one pocket is emptied and at most the declared effect objects are created. If effect storage or targeting fails before acceptance, consume neither the pocket nor the associated execution right. A tool's target set cannot contain an inactive spectator or ghost.

Every effect has a finite starting tick and an exclusive ending tick. Recomputing maximum active boost from the set yields the same multiplier regardless of iteration order. At a shared impact fraction apply the established sorted order, consume at most one shield per deployment and allow at most one disabling hit during an immunity interval. A callback replay cannot extend timers. A disconnected seat does not gain additional draws by changing controllers.

For uniform bounded selection under the full-period generator, the accepted integer interval length is an exact multiple of n. Every residue appears equally often over the accepted period. This establishes the counting property, not independence of successive strategic decisions. Each probability table has nonnegative entries summing to 100 and uses the same exclusive cumulative boundary convention.

## Progress, replay and termination

A profile's stamp count is the cardinality of its supported achievement keys. Reapplying the same result is idempotent. Union of compatible verified achievement sets is associative, commutative and idempotent. A correction affects only keys losing their final valid supporting evidence. A temporary guest cannot become another profile's achievement owner. An ordinary consumable pocket cannot alter a permanent entitlement without the accepted event pathway.

For a bounded course compilation every subdivision either meets its tolerance or decreases remaining allowed depth. Graph traversal marks each reachable vertex once per relevant state. An impact solver has bounded batches and passes. AI selection compares a finite eligible candidate set and has a braking fallback. A finite replay seek reaches its target after target minus checkpoint steps or returns a named incompatibility. Each retry loop must distinguish an external wait from local unbounded work.

Assume the active authority progresses, storage eventually responds or yields a visible failure and the event is not indefinitely paused by its owner. A timed race eventually reaches finishing, timeout or abort. A stuck kart eventually receives a controlled recovery opportunity or an event disposition. A disconnected participant reaches rejoin, substitute, spectator or removal under the declared deadline. These claims do not guarantee that an absent human returns, a network reconnects or every driver finishes. Open-ended practice intentionally lacks a mandatory finish.
