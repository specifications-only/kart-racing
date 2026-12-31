# Local avoidance

[recastnavigation · DetourCrowd/Source/DetourCrowd.cpp](https://github.com/recastnavigation/recastnavigation/blob/b4acaf060c35b1358733a6476f511097c87743f8/DetourCrowd/Source/DetourCrowd.cpp)

The crowd update distinguishes desired speed from actual steering and weights nearby separation by range. Nearby agents can interact while following different paths.

## Application

Score predicted conflicts only on compatible decks and choose legal control inputs instead of translating a kart away from traffic.
