# Neighbor prediction

[OpenSteer · include/OpenSteer/SteerLibrary.h](https://github.com/meshula/OpenSteer/blob/710432341807f5597b62fa168f194f9ef2640c8e/include/OpenSteer/SteerLibrary.h)

The neighboring-agent logic compares predicted nearest approach positions and time horizon. Close-neighbor treatment handles existing proximity separately.

## Application

Use closest approach to reject risky lane choices. Contacts still resolve through the authoritative body solver.
