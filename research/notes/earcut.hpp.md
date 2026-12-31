# Polygon holes

[earcut.hpp · include/mapbox/earcut.hpp](https://github.com/mapbox/earcut.hpp/blob/90269656e5fddf8facd511d8bd6e77cbf2e492e7/include/mapbox/earcut.hpp)

The triangulation routine merges interior rings into the outer boundary before ear clipping. The working linked structure can change as clipping proceeds.

## Application

Validate authored pad boundaries and hole clearance before triangulation. A visual top surface must not fill a collision gap.
