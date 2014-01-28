Two different user interfaces has been implemented. The first one is a command line interface. The second one is a graphical interface.

## Command Line Interface
The command line interface allow to read, move the actuator position and speed.

* "setById" or "sbi" \<actuatorId\>=\<Value\> \<actuatorId\>=\<Value\> ... 
    * Set the position of actuators
* "setByName" or "sbn" \<actuatorName\>=\<Value\> \<actuatorName\>=\<Value\> ...
    * Set the position of actuators

* "setVelocity" or "sv" \<velocityValue\>
    * Set the velocity of actuators

* "read" or "r"
    * Read and display the current actuators positions

## Graphical Interface
The graphical user interface allow to control actuators position and led colors. It is possible to save different positions and then play a sequence.


[back to implementation](Implementation)