# Steering behaviors

[Reynolds, Steering Behaviors for Autonomous Characters](https://www.red3d.com/cwr/steer/gdc99/) is archived in steering.html. Path following, obstacle avoidance and separation are different behaviors below high-level selection. [OpenSteer](OpenSteer.md) offers a concrete neighbor prediction routine.

Choose a legal lane corridor before steering. A straight-line steering sum can point off a bridge. Keep route feasibility and stopping distance as explicit higher-priority checks.
