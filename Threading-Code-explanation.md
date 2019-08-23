# **This page is under construction**
# how it works
# Gcode interpeter
# Error checks
# Measuring spindle speed
# Calculating the target position
# Calculating the synchronization error
# Calculating the (new) feed rate
# interrupts used
# spindle synchronization
# Index pulse processing
# Synchronization pulse processing
# Timer
# Code changes
## planner.c
## protocol.c
If the index pulse received flag was set, it handles the index pulse interrupt by increasing the index pulse count and calculating the spindle speed for the real time report. If the GRBL configuration is set to report the synchronization status, it signals report.c to report the synchronization status. If the GRBL configuration is set for just one synchronization pulse, it signals (itself) that a synchronization pulse was received.  
If the synchronization pulse received flag was set, it handles the synchronization pulse by increasing the synchronization pulse count. If a G33 command is active, it sets a flag to signal planner.c to synchronize the feedrate.
## system.c
Handles the probe pin interrupt. When a probe pin interrupt is detected **and **the number of synchronization pulses is larger than 1, a flag is set to signal protocol.c that a synchronization pulse was detected.
## gcode.c
G33 is added to the supported gcodes. G33 is treated like G1 except for addition error checking
## report.c
* the real time report is changed to report the actual spindle speed when a bit is set in the configuration
* the real time report is changed to report the spindle synchronization error when a bit is set in the configuration
* a report for the spindle synchronization status message is added
## serial.c
Defines are added for all 4 serial ports to use for grbl serial communication
## cpu.c
Some defines are changed to allow setting the grbl serial communication port by a define in config.sys.
## limit.c
Handles the receive of limit pins interrupt. When the number of synchronization pulses is larger than 0, interrupts on the Y limit are ignored and handled as index pulse during G33 motions. When an y-axis limit pin interrupt is receiver **and **the number of synchronization pulses is larger than 0, a flag is set to indicate protocol.c that a index pulse was detected.
## settings.c
handles the loading and saving of GRBL configuration settings. The following settings are added:
* number of synchronization pulse per revolution ($40)
* report mask bit (1) for reporting the actual spindle speed in the real time status report
* report mask bit (2) for reporting the synchronization error in the real time status report (|Se: x.xxx)
* report mask bit (3) for reporting the synchronization error as status message at each index pulse [|Se: x.xxx]
## timekeeper.c
* initializes the 4 us timer tics timer
* calculates the time passed (4 us tics) since the last timer reset
## threading.c
* initializes the threading on program start
* resets the pulse counters and timers at each threading pass
* calculates the time passed in 4 us tics since the last index pulse
* calculates the time passed in 4 us tics since the last synchronization pulse
* updates the planner feed rate when there a G33 planner blok is active
* check if there is a G33 planner block active
