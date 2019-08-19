## How it works
Threading is done by sending G33 commmands to the controller. When the controller receives a G33 command

* it waits until the planner buffer is empty
* executes the G33 command
* waits until the G33 command is finished before adding commands to the planner  

## Command examples
Threading can be done by sending a G33 code to the GRBL controller. The target position has to be set and the (pitch) feed in units per revolution. When $13 = 0, units are mm otherwise inches
* G90 G33 Z-5 K1   Moves the Z-axis to absolute position Z-10 and a rate of 1 unit per revolution
* G91 G33 Z-5 K0.5  Moves the Z-axis -5 units at a rate of 1 unit per revolution
* G91 G33 Z-5 X-5 K1  Moves the Z-axis & X-axis -1 units at a rate of 1 unit per revolution. The pitch is calculated for the Z-X move the 

 