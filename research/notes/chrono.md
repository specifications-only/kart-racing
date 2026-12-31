# Vertical loading

[chrono · src/chrono_vehicle/wheeled_vehicle/tire/ChTMeasyTire.cpp](https://github.com/projectchrono/chrono/blob/eda8503dd7df4b36c7d4fd31ffe4ca19270b9943/src/chrono_vehicle/wheeled_vehicle/tire/ChTMeasyTire.cpp)

The tire update combines stiffness at penetration depth and damping against normal velocity. Separating tire and ground can remove positive force.

## Application

Clamp compressive load at zero before computing available grip. An unloaded tire cannot pull the kart toward a landing.
