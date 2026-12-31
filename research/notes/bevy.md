# Fixed clock

[bevy · crates/bevy_time/src/fixed.rs](https://github.com/bevyengine/bevy/blob/0438cc105c4d53f3f640a20e9604df241fd52028/crates/bevy_time/src/fixed.rs)

The clock retains an overstep duration separate from its positive fixed step and exposes a fraction for interpolation. A display update can cover multiple world steps.

## Application

Retain fractional time. Never scale drift charge or wheel acceleration by rendering frequency.
