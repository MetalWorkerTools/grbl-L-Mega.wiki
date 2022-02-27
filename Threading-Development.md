**GRBL** doesn't support threading at the moment. There are some GRBL GUI's that support threading by using a stepper for driving the spindle [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) and [grblgru](https://www.grblgru.com/.). This works very well but it takes some effort to implement.  
There is a GRBL-Mega fork [fschill grbl-Mega spindle sync](https://github.com/fschill/grbl-Mega/tree/spindle_sync) that has implemented threading (G95) by using spindle speed encoder pulses to synchronize. Based on this version, **I have added spindle sync threading (G33) to this [GRBL-L-Mega](https://github.com/MetalWorkerTools/grbl-L-Mega) version for the Arduino Mega:**
* using an index pulse to start the thread
* using optionally synchronization pulses (spindle speed encoder pulses) to better compensate for spindle speed changes
* using the current GRBL input pins (Y-Limit and Probe) so existing GRBL shields can be used.  

**I also have implemented threading in the [GRBL-L](https://github.com/MetalWorkerTools/grbl-L) version for the Arduino Uno.**

This spindle sync threading solution is supported by my [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) software and tested using [UGS platform](http://winder.github.io/ugs_website/). [GRBL-L](https://github.com/MetalWorkerTools/grbl-L) and [GRBL-L-Mega](https://github.com/MetalWorkerTools/grbl-L-Mega) can be used with "any" other GRBL Gcode sender.  







