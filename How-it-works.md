Threading is done by sending G33 commands to the controller. When the controller receives a G33 command it:
* waits until the planner buffer is empty so **all moving will stop**.
* waits for 3 index pulses and calculates the initial feed rate (there may only be one index pulse per revolution).
* waits for a synchronization pulse.
* adds the G33 command to the planner buffer.
* waits until the G33 command is finished before adding commands to the planner.  

To compensate for spindle speed changes, **at every synchronization pulse**:
* the target position is calculated based on the number of synchronization pulses received. 
* the actual tool position is calculated based on information supplied by the planner.
* the synchronization error (actual position - target position) is calculated. 
* the feed rate required to be at the right position at the next synchronization pulse is calculated.  
* this feed rate is set in the planner.  

If there are no synchronization pulses, the index pulse is used to synchronize.  

The synchronization status (synchronization error) can be reported as a feedback message ([Se x.xxx]) or at the next real time status update (|Se:x.xxx), depending on the $10 report options set.
 

 