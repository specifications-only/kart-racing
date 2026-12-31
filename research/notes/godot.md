# Wheel alignment

[godot · scene/3d/physics/vehicle_body_3d.cpp](https://github.com/godotengine/godot/blob/b729a56c899680fdc5093270d727c5c8f31479a9/scene/3d/physics/vehicle_body_3d.cpp)

The vehicle code adjusts suspension velocity by contact geometry and treats grazing alignment separately. An unsupported wheel returns to rest state.

## Application

Reject near-sideways supporting normals before load computation. A vertical guardrail cannot become a road.
