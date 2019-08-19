## What you need:
Threading needs a spindle index pulse to start at the same spindle position every threading pass. A magnet on the spindle and a magnetic sensor, basically is all you need. Make a holder for the sensor and mount the sensor on the bed by using 3 magnets and you can start threading. 
To compensate for spindle speed changes, you can add synchronization pulse. A second sensor and 4 magnets will do. Place the magnet for the index pulse is such way that the index pulse false between two synchronization pulses. 
## What sensor should you use:
an inductive sensor like the NJK-5002C (5 Volt version) will do. If you are using limit switches, use the same type (NO or NC) sensor.
## How to connect:
* Connect the index pulse to the Y-limit pin.
* Connect the synchronization pulse to the Probe pin.
* If there are no synchronization pulses, the index pulse is used to synchronize and the probe pin should not be used.
##Configuring GRBL
* Enable hardware limits, set $21 to 1
* For normally open sensors (NO) set $5 to 0
* For normally closed sensors (NC) set $5 to 1 and connect the X-limit and Z-limit pin to GND if there are no limit switches connected to them.

## How it works:
Threading is done by sending G33 commmands to the controller. When the controller receives a G33 command
* it waits until the planner buffer is empty
* executes the G33 command
* waits until the G33 command is finished before adding commands to the planner
To start at the same spindle position every threading pass, it needs a index pulse. There can only be one index pulse per revolution. To compensate for spindle speed changes, the spindle speed is measured by measuring the time between synchronization pulses. If there are no synchronization pulses, the index pulse is used to synchronize.

## Command examples:
Threading can be done by sending a G33 code to the GRBL controller. The target position and pitch (feed in units per revolution) have to be set. When $13 = 0, units are mm otherwise inches
* G90 G33 Z-5 K1   Moves the Z-axis to absolute position Z-5 and a pitch of 1 unit per revolution.
* G91 G33 Z-5 K0.5  Moves the Z-axis -5 units at a pitch of 0.5 units per revolution
* G91 G33 Z-5 X-1 K1  Moves the Z-axis -5 units **&** the X-axis -1 units at a pitch of 1 unit per revolution. The pitch is based on the Z-X travel length!  
## Limitations:
* You can change the spindle speed before **&** after each threading pass, but **not **during a threading pass.
* You must at least run at 0.1 RPM
* After a threading pass, you may turn the spindle in any direction
* 

 

 