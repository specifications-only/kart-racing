# Convex separation

[Gilbert, Johnson and Keerthi](https://graphics.stanford.edu/courses/cs164-09-spring/Handouts/paper_GJKoriginal.pdf) in gjk.pdf find distance through the minimum norm point of the convex difference set. Support searches reduce the candidate set to a simplex. [Planar reference implementation](box2d.md) tests repeated support indices.

Use simple convex pieces and an analytic closest-feature reference. Do not mistake overlap of swept bounds for an actual impact or feed a concave track as one convex object.
