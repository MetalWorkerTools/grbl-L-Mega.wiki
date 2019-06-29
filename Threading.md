### GRBL Threading  
GRBL doesn't support threading at the moment. There are some implementations that support threading by using a stepper for driving the spindle [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) and [grblgru](https://www.grblgru.com/.). This works very well but it takes some effort to implement.  
There is a GRBL-Mega fork [fschill grbl-Mega spindle sync](https://github.com/fschill/grbl-Mega/tree/spindle_sync) that has implemented threading by using the lathe spindle speed encoder pulses to synchronize. I am going to adapt this version to do threading:
* using an index pulse to start the thread
* using (spindle speed) encoder pulses to compensate for spindle speed changes (can be the index pulse)
* making use of the current GRBL input pins so existing GRBL shields can be used
* remove all code in GRBL that is not used on a lathe to squeeze this additional code in the very small GRBL code space so it can also be used on GRBL (compatible) controllers.  

I will start developing for the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) version because the Arduino Mega has room for additional Code. It will be tested on my small lathe that has a variable speed spindel motor (1.5 kW) and this speed drops under load and my mini lathe (0.5 kW variable speed DC motor). If it works OK, i will try to adapt it for the current [GRBL-L](https://github.com/HuubBuis/grbl-L) version.    
To test it, I will implement it in my current [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) software so I can compare the results with the proven "Stepper driven spindle threading method" under the same conditions. 
The target to get it done in the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) version is September 2019, and October 2019 for the [GRBL-L](https://github.com/HuubBuis/grbl-L) version.  

## Threading concept 
Threading will be implemented by a combination of G04 (Dwell) and G95 (Feed per revolution). This is all you need, even a multi start thread can be done, by just shifting the start position.  
Every threading pass has to start at the same spindle position. This is done by waiting for an **index **pulse (there is only one index pulse per revolution).   
Starting at right speed, limits the Z-axis travel, to get in sync. Therefor threading will start after the receive of 3 **index **pulses. This guarantees the receive of at least 2 **speed (synchronization)  **pulses, enough for calculating the starting speed.  
For threading, the Z-axis has to be synchronized with the spindle during the whole threading pass. This is done by measuring the spindle speed at every synchronization pulse. The Z-axis speed is then adjusted to get the Z-axis at the right position (in sync) at the next synchronization pulse.  
To be able the check (during development) the accuracy of a threading pass, i will report (push message) at every index pulse: the pulse count, Z-axis position and the difference to the target position.  You can then use the built-in Arduino terminal to check the accuracy of your threading setup.  
### Threading input signals:
This threading concept is based on a spindle index pulse to start threading and synchronization pulses for keeping the Z-axis in sync with the spindle. To monitor these pins, 2 input pins are needed.
On the Arduino GRBL controller there are 2 input pins normally not used on a lathe, the Probe and Y-Limit pin. On GRBL, the limit pins are also used for referencing. The probe pin will by used for the synchronization pulses and the Y-limit pin will be used for the index pulse. This makes it possible (future development) to use the Y-axis for driving a tool changer. The Y-axis limit pin can then be used for setting the (stepper controlled) tool changer to a know position.  
To prevent the spindle synchronization pulses triggering a limit alarm, **the y-axis limit alarm will be disabled**.

## will be continued




