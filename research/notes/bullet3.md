# Ray suspension

[bullet3 · src/BulletDynamics/Vehicle/btRaycastVehicle.cpp](https://github.com/bulletphysics/bullet3/blob/d3afe76132fc76b0f9b2359cbaef47a3766e7fbb/src/BulletDynamics/Vehicle/btRaycastVehicle.cpp)

Wheel ray hit distance minus wheel radius determines an initial suspension length. The length is clipped and contact alignment affects the rate response.

## Application

Track support validity separately from clamped spring length. A missed ray must not produce a wheel force.
