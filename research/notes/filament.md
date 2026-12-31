# Camera projection

[filament · filament/src/details/Camera.cpp](https://github.com/google/filament/blob/4ba9a34739acd325f3fad13cbd5fde3ca8b33eac/filament/src/details/Camera.cpp)

The camera builds a perspective frustum from tangent of half field of view, aspect and near plane. Infinite far projection receives a separate matrix limit.

## Application

Recompute projection for each viewport and retain a finite gameplay visibility policy independently of the render far plane.
