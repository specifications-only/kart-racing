# Track ray query

[stk-code · src/physics/btKartRaycast.cpp](https://github.com/supertuxkart/stk-code/blob/edc2278e2a02d5de7706a350239f95182783fce0/src/physics/btKartRaycast.cpp)

The racing ray query resolves a world hit, normalizes the contact normal and optionally applies smoothing. The visual support direction can differ from a single face normal.

## Application

Use smooth normals only across designated continuous road triangles and preserve hard launch lips.
