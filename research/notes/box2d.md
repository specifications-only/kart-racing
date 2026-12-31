# Convex distance

[box2d · src/distance.c](https://github.com/erincatto/box2d/blob/3fb7f9d72d4c0ac653cce9f184add2610074ebe3/src/distance.c)

The simplex loop preserves earlier support indices to detect repetition. It removes irrelevant simplex vertices and handles an enclosing simplex separately.

## Application

Bound contact iterations and handle degeneracy. Keep an independent analytic witness instead of relying on an iteration cap as proof of separation.
