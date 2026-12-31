# Simulation scheduling

[Fiedler's accumulator discussion](https://gafferongames.com/post/fix_your_timestep/) in fixed.html and [a fixed clock implementation](bevy.md) separate wall time consumption from simulation step. A backlog can grow if simulated work costs more time than it advances.

A bounded presentation service may skip drawings and delay interpolation. It cannot replace several fixed steps with one oversized step or accumulate points during a paused race.
