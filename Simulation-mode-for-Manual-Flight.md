# Status: DONE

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