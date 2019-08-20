### GRBL-L-Mega Threading  
GRBL doesn't support threading at the moment. There are some implementations that support threading by using a stepper for driving the spindle [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) and [grblgru](https://www.grblgru.com/.). This works very well but it takes some effort to implement.  
There is a GRBL-Mega fork [fschill grbl-Mega spindle sync](https://github.com/fschill/grbl-Mega/tree/spindle_sync) that has implemented threading (G95) by using the lathe spindle speed encoder pulses to synchronize. Based on this version, I have added spindle sync threading (G33) to this [GRBL-L](https://github.com/HuubBuis/grbl-L-Mega) version:
* using an index pulse to start the thread
* using (spindle speed) encoder pulses to compensate for spindle speed changes (can be the same index pulse)
* using the current GRBL input pins (Y-Limit and Probe) so existing GRBL shields can be used.  

This spindle sync threading solution is supported by my current [CNCL version 2.3.31](https://www.microsoft.com/store/apps/9P42TB5T697H) software and also tested using [UGS platform 20190423](http://winder.github.io/ugs_website/). This version can also be used with "any" other GRBL Gcode sender.  

I am working on a solution for the Arduino Uno boards [GRBL-L](https://github.com/HuubBuis/grbl-L). The release date is targeted for October 2019.  
## Progress for the Arduino Uno boards
The following has to be done:
* Strip all not lathe related code to make room for the threading code
* Add the threading code
* Test spindle sync threading on the mini lathe
* Publish the release
* Make an explanation of the threading code for other developers

**will be continued**




