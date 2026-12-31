# Pure pursuit

[PythonRobotics · PathTracking/pure_pursuit/pure_pursuit.py](https://github.com/AtsushiSakai/PythonRobotics/blob/ef64608ceb0012f2a0b3d532fddc80243e807cfa/PathTracking/pure_pursuit/pure_pursuit.py)

The controller selects a target with speed-dependent lookahead and computes steering from the relative bearing, wheelbase and lookahead. The point search advances along the route.

## Application

Resolve the target on the legal route and use actual target distance for curvature. Prevent a nearby hairpin from skipping a mandatory gate.
