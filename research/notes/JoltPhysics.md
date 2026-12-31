# Wheel response

[JoltPhysics · Jolt/Physics/Vehicle/WheeledVehicleController.cpp](https://github.com/jrouwe/JoltPhysics/blob/89f6709ac5f0b6fdcde58a0adab966ca74ed3fda/Jolt/Physics/Vehicle/WheeledVehicleController.cpp)

The wheeled controller stores distinct longitudinal and lateral response samples. The longitudinal curve rises then falls after a peak. A rolling angle and a slip ratio have different units.

## Application

Use independent longitudinal demand and lateral slip with one shared traction budget so steering cannot create extra grip.
