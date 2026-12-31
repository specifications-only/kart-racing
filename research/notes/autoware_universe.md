# Steer response

[autoware_universe · control/autoware_mpc_lateral_controller/src/vehicle_model/vehicle_model_bicycle_kinematics.cpp](https://github.com/autowarefoundation/autoware_universe/blob/28c07cad1a991c39721a2c624e8eb4f65f3fe4c0/control/autoware_mpc_lateral_controller/src/vehicle_model/vehicle_model_bicycle_kinematics.cpp)

The bicycle model computes a curvature feedforward angle using the wheelbase, bounds it by a steering limit and models actuator response.

## Application

Rate-limit steering input and give automated drivers the same authority. Predictions cannot request physically impossible cornering.
