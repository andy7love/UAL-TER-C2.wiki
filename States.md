Where **y** is up.

* target
   * engines (fl,fr,bl,br)
   * steering (roll,pitch,yaw,throttle)
   * attitude (roll,pitch,heading,throttle)
   * movement (xSpeed,ySpeed,zSpeed,heading)
   * position (lattitude,longitude,altitude)
* current
   * position (latitude,longitude,altitude)
   * orientation (Quaternion)
   * speed 
      * movement (xSpeed,ySpeed,zSpeed)
      * orientation (rollSpeed,pitchSpeed,yawSpeed)
   * proximity (bottom,left,right,top)
* simulation *(only for simulation mode, "real" values for compare with estimated measured values)*
   * position (latitude,longitude,altitude)
   * orientation (Quaternion)
   * initialPosition (latitude,longitude,altitude) *(where to place the center of the scene).*