GRBL doesn't support threading at the moment. There are some implementations that support threading by using a stepper for driving the spindle [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) and [grblgru](https://www.grblgru.com/.). This works very well but it takes some effort to implement.  
There is a GRBL-Mega fork [fschill grbl-Mega spindle sync](https://github.com/fschill/grbl-Mega/tree/spindle_sync) that has implemented threading by using the lathe spindle speed encoder pulses to synchronize. I am going to adapt this version to do threading:
* using an index pulse to start the thread
* using (spindle speed) encoder pulses to compensate for spindle speed changes (can be the index pulse)
* making use of the current GRBL input pins so existing GRBL shields can be used
* remove all code in GRBL that is not used on a lathe to squeeze this additional code in the very small GRBL code space so it can also be used on GRBL (compatible) controllers.  

I will start developing for the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) version because the Arduino Mega has room for additional Code. It will be tested on my small lathe that has a variable speed spindel motor (1.5 kW) and this speed drops under load and my mini lathe (0.5 kW variable speed DC motor). If it works OK, i will try to adapt it for the current [GRBL-L](https://github.com/HuubBuis/grbl-L) version.    
To test it, I will implement it in my current [CNCL](https://www.microsoft.com/store/apps/9P42TB5T697H) software so I can compare the results with the proven "Stepper driven spindle threading method" under the same conditions. 
The target to get it done in the [GRBL-L-Mega](https://github.com/HuubBuis/grbl-L-Mega) version is September 2019, and October 2019 for the [GRBL-L](https://github.com/HuubBuis/grbl-L) version.



