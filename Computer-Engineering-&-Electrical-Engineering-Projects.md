# General Computer Engineering/Electrical Engineering projects.
  _-Note, these will still use programming, but they will be less focused on that aspect_

## Wind Tunnel Project:
 > The overall idea behind this project is to make a PWM controller for 2x 12v fans. This will show how to use an arduino 
>  as a controller rather than as just a power source for circuits.

### [ Main Tasks ]
* Figure out how to power the fans by applying enough voltage to start both up, this will likely be done through the use of 
  capacitors to secure a high enough charge to do so or to use a strong enough power source to start the fans up.
* Design a base to house all the electronics as well as for the first fan to lay on.
  NOTE: The base must allow an optimal amount of airflow for the fans to take in, the same goes for the part that will 
  hold up the second fan.
* Figure out the measurements and of what material the transparent tube will be that will showcase the fan visualization.
  > This will most likely need to take into account a ring for the tube to fit into as so that it may be drilled into the 
    base.
* Consider what other applications can be added to this?

## Sensor Controlled Robot:
 > Using a sensor, create a robot that can maneuver around using just the sensor and some optimal code. The best way to do this would be to figure out how to optimize movement based on what collisions the sensor has ex: Algorithm to choosing what direction it should move.

### [ Main Tasks ]
* Figure out how the sensor generates and receives data, how can we use this to determine what angle the robot should turn?
* Most likely using an Arduino Motor Shield, we will want to hook up one/two dc motors to the arduino that will vary their speed depending on a level of accuracy that must be attained. The front wheels will be controlled using a servo for rotation.
* Figuring out a way to send data from the arduino to a web server for handling more intensive scripts will be necessary for future projects and it seems relevant to try this option out with a web camera.

## Laser Cat Distractor
> Recreate Michael Reeve's "A Robot That Shoots A Laser in Your Eye" to use image recognition to move the laser on the ground in random patterns while also avoiding designated targets.

### [ Main Tasks ]
* We will want to avoid hitting the cats in the eye with this and as a series of randomly generated movements will most likely not be able to do this on its own, we will want to create an algorithm which makes use of image recognition to avoid my cats face.
