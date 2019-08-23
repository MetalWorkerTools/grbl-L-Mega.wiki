## How it works:
Threading is done by sending G33 commands to the controller. When the controller receives a G33 command it:
* waits until the planner buffer is empty so **all moving will stop**.
* waits for 3 index pulses and calculates the initial feed rate.
* waits for a synchronization pulse.
* adds the G33 command to the planner buffer.
* waits until the G33 command is finished before adding commands to the planner.  
To start at the same spindle position every threading pass, it needs an index pulse and a synchronization pulse. There can be only one index pulse per revolution.  
To compensate for spindle speed changes:
* the actual tool position is calculated based on the synchronization pulse count.
* the synchronization error is calculated and reported as a push message or at the next real time status update, depending on the report options set.
* the feed rate required to be at the right position at the next synchronization pulse is calculated.  
* the feed rate is set to be at the right position at the next synchronization pulse.
If there are no synchronization pulses, the index pulse is used to synchronize.  
 

 

 