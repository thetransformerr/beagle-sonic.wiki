### Welcome to the beagle-sonic wiki!

This page describes the current working plan and status of project and also lists out challenges we are facing, you are more than welcome to provide your valuable suggestions.

## Final Goal
 A Portable 3D-Sonic Anemometer that can be used in external environments and can deliver result of research  level standard at a rate of 20Hz.

## Current Target 
 A 2D Sonic anemometer using commercially present hardware and use ePWM module for trigger generation and PRU-DAQ for capturing output from transmitter(tx) and receiver(rx) transducer.

##  Challenge
* Interfacing of ultrasonic and temperature sensors 
* Create a program to deliver results with a predictable time-period and experiment level accuracy.


So at this phase of project we are configuring with already present PWMSS(Pulse Width Modulation- Sub System) in BBB, a raw work plan is as following:
Start ePWM module and sample tx and rx channels and temp sensors for both axis at rate of 200k samples per s and then apply correlation on tx and rx samples and find delay and sound speed from temp, and then find the diff between pulse speed and sound speed from temp.