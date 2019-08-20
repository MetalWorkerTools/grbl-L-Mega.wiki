### GRBL Threading  
GRBL doesn't support threading at the moment. There are some implementations that support threading by using a stepper for driving the spindle [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) and [grblgru](https://www.grblgru.com/.). This works very well but it takes some effort to implement.  
There is a GRBL-Mega fork [fschill grbl-Mega spindle sync](https://github.com/fschill/grbl-Mega/tree/spindle_sync) that has implemented threading by using the lathe spindle speed encoder pulses to synchronize. I am going to adapt this Arduino-Mega version to do threading:
* using an index pulse to start the thread
* using (spindle speed) encoder pulses to compensate for spindle speed changes (can be the same index pulse)
* making use of the current GRBL input pins so existing GRBL shields can be used
* remove all code in GRBL that is not used on a lathe to squeeze this additional code in the very small GRBL code space so it can also be used on GRBL (compatible) Arduio uno controllers.  

I will start developing for the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) version because the Arduino Mega has room for additional Code. It will be tested on my small lathe that has a variable speed spindle motor (1.5 kW) and this speed drops under load and my mini lathe (0.5 kW variable speed DC motor). If it works OK, i will try to adapt it for the current arduino uno [GRBL-L](https://github.com/HuubBuis/grbl-L) version.    
To test it, I will implement it in my current [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) software so I can compare the results with the proven "Stepper driven spindle threading method" under the same conditions. 
The target to get it done in the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) version is September 2019, and October 2019 for the [GRBL-L](https://github.com/HuubBuis/grbl-L) version.  

## Threading concept: 
Threading will be implemented by a G33 (Feed per revolution) Gcode. This Gcode is all you need, even a multi start thread can be done, by just shifting the start position.  
You do need a spindle index pulse, but synchronization pulses are optional.  
Every threading pass has to start at the same spindle position. This is done by waiting for an index pulse (there is only one index pulse per revolution).   
Starting at the right speed, limits the Z-axis travel to get in sync. Therefor threading will start after the receive of 3 index pulses. This guarantees the receive of at least 2 speed (synchronization) pulses, just enough for calculating the starting speed.  
For threading, the Z-axis has to be synchronized with the spindle during the whole threading pass. This is done by measuring the spindle speed at every synchronization pulse. The Z-axis speed and Z-axis target position are then adjusted to get the Z-axis at the right position (in sync) at the next synchronization pulse.  
To be able to check (for testing) the accuracy of a threading pass, i will optionally report (push message) at every index pulse the synchronization error (difference to the target position). You can then use the built-in Arduino terminal to check the accuracy of your threading setup. The synchronization error can optionally be reported in the real time status. 
## Threading input signals:
This threading concept is based on a spindle **index** pulse to start threading and **synchronization** pulses for keeping the Z-axis in sync with the spindle. To monitor these pins, 2 input pins are needed.
On the Arduino GRBL controller there are 2 input pins normally not used on a lathe, the Probe and Y-Limit pin. By using these pins, existing shields can be used.  
The probe pin will by used for the **synchronization** pulses and the Y-limit pin will be used for the **index** pulse. This makes it possible (future development) to use the Y-axis for directing a stepper controlled tool changer to a know position.  
On GRBL, the limit pins are also used for referencing. To prevent the spindle index pulse triggering a **limit** alarm, **the y-axis limit alarm will be disabled**.
By setting the synchronization pulses per revolution to 1, threading can be done by just using a spindle index pulse. 
## Progress
The following has to be done (not completed list)
* Done 2019-06-30 Disable the Y-axis limit alarm
* Done 2019-07-01 Increase a synchronization and index pulse counter at every synchronization / index pulse
* Done 2019-07-01 report the synchronization and index pulse counter at every index pulse
* Done 2019-07-02 Calculate the spindle speed at every synchronization pulse
* Done 2019-07-03 Change report settings for reporting the synchronization state and calculated RPM
* Done 2019-07-03 Report the calculated spindle speed on real time status update (depending on report settings)
* Done 2019-07-03 Report the synchronization state at every synchronization pulse (depending on report settings)
* Done 2019-07-05 Made small arduino program to emulate a spindle having 4 sync pulses and 1 index pulse (tools folder)
* Done 2019-07-07 Made the serial port selectable in config.h to allow flashing and IP communication without changing switches or wiring
* Done 2019-07-10 Mounted a sync pulse sensor (NJK-5002C) and glued a magnet on the spindle 
* Done 2019-07-14 Added a G33 Gcode (copy of G1).
* Done 2019-07-15 Added waiting for 3 spindle index pulses before starting G33
* Done 2019-07-16 Add K value to the G33 Gcode and report if it's missing
* Done 2019-07-17 Report error if an F value (feed rate) is given in the G33 Gcode 
* Done 2019-07-19 Start by using the current spindle speed as starting speed
* Done 2019-07-21 Adjust the Z-axis speed to keep in sync with the spindle speed during the G33 pass, no position synchronization yet.  
* Done 2019-07-23 Calculate the requested Z-axis position at the next synchronization pulse
* Done 2019-07-25 Calculate the Z-axis speed needed to reach this position in time
* Done 2019-07-27 Adjust the Z-axis to this calculated speed during threading 
* Done 2019-07-28 Add the synchronization error to the real time status report at every revolution during threading
* Done 2019-07-29 Add configuration setting for synchronization pulses per revolution
* Done 2019-07-30 Add configuration setting for reporting the synchronization error during threading
* Done 2019-08-10 implement a spindle sync threading task in the [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) software
* **Busy:** test spindle sync threading on the small lathe and all other turning operations. Works very well 
* test spindle sync threading on the mini lathe
* Done 2019-08-15 optimize the code
* Done 2019-08-16 cleanup the code
* Done 2019-08-17 report the threading result in the [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) UI
* Done 2019-08-19 Update the GRBL csv files
* Done 2019-08-19 Explain how to use, how to setup and the limitations
* Done 2019-08-20 Add check on hardware limits enabled when receiving a G33 command
* Update the GRBL cm files
* compare the results to the stepper driven spindle
* Document the new Build options report
* publish the new [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) release
* publish the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) release
* make an explanation of the threading code for other developers

When this is done and tested, make a version that runs on Arduino Uno hardware
* Strip all [GRBL-L](https://github.com/HuubBuis/grbl-L) code not needed on a lathe
* Add threading to [GRBL-L](https://github.com/HuubBuis/grbl-L)

**will be continued**




