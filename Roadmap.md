# Milestones

## Simulation mode for Manual Flight

### Requeriments
* Direct joystick controls affect engines
* Engines affects simulation
* Simulation status can be seen on a 3D scene

### Tasks
* Spike with simulation module (simulation/3D scene stream).
* Basic modular Node program.
* Simulation module
   * With viewable 3D scene.
* Engines module simulation.
* FlightControl module
   * Translate Joystick commands to motors throttle.
* Network module
   * Receive Joystick commands. (minimal UAL-TER-CLIENT work needed).

## Manual Flight

### Requirements
* DC sensor
* Direct joystick controls
* Take-off/Fly/Land

### Tasks
* Isolate test/check of core components 
   * ESC/Motors
   * DC sensor
* Engines module
   * Arm motors.
* Network module
   * Send DC sensor data.

## Send all sensors data for Indoor

### Requirements
* Camera streaming
* Altitude
* IMU (all axis orientation)
* Proximity (all axis obstacles)
* DC Voltage
* Indoor position (wifi triangulation)
* Low-bat alert
* Relative movement
* Log sensors data
* UAL-TER-CLIENT work needed to display new sensors data.

## Simulation with sensors and indoor simulation

### Requirements
* Simulate indoor scene with walls and obstacles
* Simulate sensors input Based on real data logs

## Assisted Flight indoor
### Requirements
* Proximity alert
* Maintain flight attitudes such as heading, roll, pitch and altitude values.
* Automatic reactions to prevent crash using proximity sensors.
* Advanced commands such as take-off, landing, hover.

## Prepare for outdoor

### Requirements
* Install GPS
* Install 3G/LTE Modem
* Log data
* UAL-TER-CLIENT work needed to display new sensors data.

## Simulation with new sensors and outdoor simulation

### Requirements
* Simulate GPS
* Simulate bad connection
* Simulate indoor/outdoor status change

## Assisted Flight outdoor

## Navigation Mode