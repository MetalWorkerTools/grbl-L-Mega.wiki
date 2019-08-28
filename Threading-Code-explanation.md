## Index pulse detecting:
Index pulses are connected to the Y-limit pin and processed by PCINT0. On the receive of an index pulse, a flag is set for protocol.protocol_exec_rt_system() to process the index pulse.
## Synchronization pulse detecting:
Synchronization pulses are connected to the probe pin and processed by PCINT2. On the receive of a synchronization pulse, **if (_settings.sync_pulses_per_revolution>1_)**, a flag is set for _protocol.protocol_exec_rt_system()_ to process the synchronization pulse.
## G33 Gcode line processing:
When a G33 Gcode line is processed by the Gcode parser:
* Waits until the planner buffer is empty. All movements will stop.
* Resets the index pulse counter, synchronization pulse counter and timer.
* Waits until 3 index pulses are received. If the time between any of the 3 index pulses exceeds 6 seconds, error 18 is reported and the Gcode line is ignored. During this wait, _protocol.protocol_exec_rt_system()_ is called so GRBL keeps responding.
* Calculates the initial feed rate based on the time passed between the last 2 index pulses. 
* Waits for a maximum of 6 seconds for the next synchronization pulse. On a timeout, error 19 is reported. During this wait, _protocol.protocol_exec_rt_system()_ is called so GRBL keeps responding.
* Adds the G33 line to the planner buffer. Because the planner buffer is empty, this G33 line will be executed immediately.  
When a G33 planner block is active, the grbl serial buffer will not be processed except for real time commands like Abort and real time status requests. This reduces the time to recalculate the feed rates during the receive of spindle synchronization pulses.  
## Keeping synchronized
For every synchronization pulse the tool has to move the distance as specified in the G33 K parameter divided by the number of synchronization pulses per rotation (_threading_mm_per_synchronization_pulse_). For each planner block, the planner keeps track of the **remaining** distance to be executed (_block->millimeters_). When the planner block is initialized, this _block->millimeters_ is used as the reference for calculating the target distance to be executed (_threading_millimeters_target_).  
At every synchronization pulse _threading_millimeters_target_ is decreased by _threading_mm_per_synchronization_pulse_ and equals the remaining distance that **had** to be reached. The difference between _threading_millimeters_target_ and _block->millimeters_ is the synchronization error (_synchronization_millimeters_error_).  
At every synchronization pulse, the time passed since the last synchronization pulse is calculated (_threading_index_timer_tics_passed_). This value represents the actual spindle speed and **assumably**, the next synchronization pulse will take the "same" amount of time.  
To eliminate the synchronization error, the feed rate has to be set (b_lock->programmed_rate_) so that **at** the next synchronization pulse, the distance traveled equals _threading_mm_per_synchronization_pulse_ + _synchronization_millimeters_error_. The next synchronization pulse is expected in **assumably** _threading_index_timer_tics_passed_ time. Based on this, the feed rate is calculated and set to _block->programmed_rate_.  
Now the planner block is updated, the actual feed rate is set by calling _planner.plan_update_velocity_profile_parameters()_ followed by _planner.plan_cycle_reinitialize()_.
By calculating the synchronization error at every synchronization pulse and compensate for it, errors are not accumulated and even long threads will be accurate!  
## Program flow
protocol.protocol_exec_rt_system() is the grbl real time processing engine. It takes care of handling tasks signaled by flags that are set as response to received interrupts and serial data.  
When a _process index pulse flag_ is set and (_settings.sync_pulses_per_revolution>0_), _threading_index_pulse_count_ is increased, the time passed since the previous index pulse is calculated and the actual spindle speed is calculated. If a G33 planner block is active, a flag is set for report.report() to report the spindle speed and synchronization error. If (settings.sync_pulses_per_revolution==1) the receive of a synchronization pulse is simulated by setting _process synchronization pulse flag_.  
When a process synchronization pulse flag is set, _threading_synchronization_pulse_count_ is increased and the time passed since the previous synchronization pulse is calculated. If a G33 planner block is active, a new feed rate is calculated and the planner is updated to set the new feed rate.  
# memory used
To reduce the extra ram memory as much as possible, variables that logically should be placed in the planner block, are defined globally. The threading code uses about 2200 bytes of extra program memory and 81 bytes of extra ram memory. By reducing the planner block buffer from 36 to 34 blocks, this version uses 29 bytes less ram memory.  
# Timer
The timer is a 16 bit timer running at 4 u seconds per timer tic. The overflows are counted and together they form a 32 bit 4us timer tic counter.
To reduce code size and memory used, the timer is reset at every G33 Gcode line. This results in a (high) glitch in the reported spindle speed when the controller starts waiting for the 3 index pulses, but has no influence on the threading accuracy.  
# Code changes
## build_option_codes_en_US.csv
## error_codes_en_US.csv
## setting_codes_en_US.csv
## config.h
## cpu_map.h
## defaults.h
## gcode.c
## gcode.h
## grbl.h
## limits.c
## limits.h
## main.c
## motion_control.c
## planner.c
## planner.h
## protocol.c
## report.c
## report.h
## serial.c
## serial.h
## settings.c
## settings.h
## system.c
## system.h
## threading.c
## threading.h
## time_keeper.c
## time_keeper.h





## timekeeper.c
## threading.c
