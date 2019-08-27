# **This page is under construction**

## Index pulse processing:
Index pulses are connected to the Y-limit pin and processed by PCINT0. On the receive of an index pulse, a flag is set for protocol.protocol_exec_rt_system() to process the index pulse.
## Synchronization pulse processing:
Synchronization pulses are connected to the probe pin and processed by PCINT2. On the receive of a synchronization pulse, **if (_settings.sync_pulses_per_revolution>1_)**, a flag is set for _protocol.protocol_exec_rt_system()_ to process the synchronization pulse.
## G33 Gcode line processing:
When a G33 Gcode line is processed by the Gcode parser:
* Waits until the planner buffer is empty. All movements will stop.
* Resets the index pulse counter, synchronization pulse counter and timer.
* Waits until 3 index pulses are received. If the time between any of the 3 index pulses exceeds 6 seconds, error 18 is reported and the Gcode line is ignored. During this wait, _protocol.protocol_exec_rt_system()_ is called so GRBL keeps responding.
* Calculates the initial feed rate based on the time passed between the last 2 index pulses. 
* Waits for a maximum of 6 seconds for the next synchronization pulse. On a timeout, error 19 is reported. During this wait, _protocol.protocol_exec_rt_system()_ is called so GRBL keeps responding.
* Adds the G33 line to the planner buffer. Because the planner buffer is empty, this G33 line will be executed immediately. When a G33 planner block is active, the grbl serial buffer will not be processed except for real time commands like Abort and real time status requests. This reduces the time to recalculate the feed rates during the receive of spindle synchronization pulses.  
## Keeping synchronized
For every synchronization pulse the tool has to move the distance as specified in the G33 K parameter divided by the number of synchronization pulses per rotation(_threading_mm_per_synchronization_pulse_). For each planner block, the planner keeps track of the **remaining** distance to be executed (_block->millimeters_). When the planner block is initialized, this _block->millimeters_ is used as the reference for calculating the actual tool travel (_threading_millimeters_target_).  
At every synchronization pulse _threading_millimeters_target_ is decreased by _threading_mm_per_synchronization_pulse_ and equals the remaining distance that **had** to be reached. The difference between _threading_millimeters_target_ and _block->millimeters_ is the synchronization error (_synchronization_millimeters_error_).  
At every synchronization pulse, the time passed since the last synchronization pulse is calculated (_threading_index_timer_tics_passed_). This value represents the actual spindle speed.  
The feed rate has to be set (b_lock->programmed_rate_) so that at the next synchronization pulse, the distance traveled equals _threading_mm_per_synchronization_pulse_ + _synchronization_millimeters_error_. The next synchronization pulse is expected in _threading_index_timer_tics_passed_ time. Based in this, the feed rate is calculated and set to _block->programmed_rate_.  
Now the planner block is updated, the actual feed rate is set by calling _planner.plan_update_velocity_profile_parameters()_ followed by _planner.plan_cycle_reinitialize()_.
By calculating the synchronization error at every synchronization pulse and compensate for it, errors are not accumulated and even long threads will be accurate.  
## Program flow
protocol.protocol_exec_rt_system() is the grbl real time processing engine. It takes care of handling tasks signaled by flags that are set as response to received interrupts and serial data. 
When a process index pulse flag is set and (settings.sync_pulses_per_revolution>0), the index pulse count is increased, the time passed since the previous index pulse is calculated and from that, the actual spindle speed is calculated. If spindle synchronization is active, a flag is set for report.report() to report the spindle speed. If (settings.sync_pulses_per_revolution==1) the receive of a synchronization pulse is simulated by setting a process synchronization pulse flag.  
When a process synchronization pulse flag is set,

Protocol.protocol_main_loop() is the grbl main loop. **If spindle synchronization is not active**, it repeatedly calls:
* serial.serial_read() to process serial commands in the grbl serial buffer (this is not the usart serial buffer)
* protocol_execute_realtime() wich calls protocol.protocol_exec_rt_system() to do all kinds of real time tasks like processing gcodes lines.
* reports status messages.


 



# memory used
To reduce the extra ram memory as much as possible, variables that logically should be placed in the planner block, are defined globally. The threading code uses about 2200 bytes of extra program memory and 81 bytes of extra ram memory. By reducing the planner block buffer from 36 to 34 blocks, this version uses 29 bytes less ram memory.  
# spindle synchronization
# Index pulse interrupt processing
# Synchronization pulse interrupt processing
# Timer
The timer is a 16 bit timer running at 4 u seconds per timer tic. The overflows are counted and together they form a 32 bit counter 4us. Gcode interpeter
# Error checks
# Measuring spindle speed
# Calculating the target position
# Calculating the synchronization error
# Calculating the (new) feed rate

# Code changes
## planner.c
If a G33 block is active and a flag is set to synchronize the feedrate, it calculates the position the tool should be and the position the tool really is as synchronization error. It then calculates and sets the feed rate needed to be at the right position at the next synchronization pulse an sets. This way, errors are not accumulated.
## protocol.c
Processes the serial buffer only if no G33 planner block is active. Realtime commands like abort are still processed by the serial interrupt itself.  
If the index pulse received flag is set, and the number of synchronization pulses set is larger than 0: 
* it handles the index pulse interrupt by increasing the index pulse count and calculating the spindle speed for the real time report. *If the GRBL configuration is set to report the synchronization status, it signals report.c by setting a flag to report the synchronization status. * If the GRBL configuration is set to report the synchronization feedback, it signals report.c by setting a flag to report the synchronization feedback.* if the number of synchronization pulses set is 1, it signals protocol.c (itself) by setting a flag that a synchronization pulse was received.  
If the synchronization pulse received flag is set, it handles the synchronization pulse:
* by increasing the synchronization pulse count and calculating the time passed since the last synchronization pulse.
* If a G33 command is active, it synchronizes the feedrate.
## system.c
Handles the probe pin interrupt. When a probe pin interrupt is detected **and** the number of synchronization pulses is larger than 1, a flag is set to signal protocol.c that a synchronization pulse was detected.
## gcode.c
G33 is added to the supported gcodes. G33 is treated like G1 except for addition error checking.
## report.c
* the real time report is changed to report the actual spindle speed when a bit is set in the configuration
* the real time report is changed to report the spindle synchronization error when a bit is set in the configuration
* a report for the spindle synchronization status feedback message is added
## serial.c
Defines are added to use one of the 4 serial ports for grbl serial communication
## cpu.c
Some defines are changed to allow selecting the grbl serial communication port (0..3) by a define in config.sys.
## limit.c
Handles the receive of limit pins interrupt. When the number of synchronization pulses is larger than 0, interrupts on the Y limit are ignored and handled as index pulse by setting a flag to signal protocol.c that a index pulse was detected.
## settings.c
handles the loading and saving of GRBL configuration settings. The following settings are added:
* number of synchronization pulse per revolution ($40)
* report mask bit (1) for reporting the actual spindle speed in the real time status report
* report mask bit (2) for reporting the synchronization error in the real time status report (|Se: x.xxx)
* report mask bit (3) for reporting the synchronization error as feedback message at each index pulse [|Se: x.xxx]
## timekeeper.c
* initializes the 4 us timer tics timer
* calculates the time passed (4 us tics) since the last timer reset
## threading.c
* initializes the threading on program start
* resets the pulse counters and timers at each threading pass
* calculates the time passed in 4 us tics since the last index pulse
* calculates the time passed in 4 us tics since the last synchronization pulse
* checks if there is a G33 planner block active
* updates the planner feed rate when a G33 planner block is active
