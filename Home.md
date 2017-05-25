### Welcome to the beagle-sonic wiki!

This page describes the current working plan and status of project and also lists out challenges we are facing, you are more than welcome to provide your valuable suggestions.

## Final Goal
 A Portable 3D-Sonic Anemometer that can be used in external environments and can deliver result of research  level standard at a rate of 20Hz.

## Current Target 
 A 2D Sonic anemometer using commercially present hardware and use ePWM module for trigger generation and eCAP for capturing output from receiver transducer.

##  Challenge
* Design a circuit that can select transducer and drive it as transmitter or take input as receiver depending upon requirement.
* Create a program to deliver results with a predictable time-period and experiment level accuracy.


So at this initial phase of project we are experimenting with already present PWMSS(Pulse Width Modulation- Sub System) in BBB, a raw work plan is as following:
![pin circuit](https://github.com/thetransformerr/thetransformerr.github.io/raw/master/Screen%20Shot%202017-05-25%20at%209.56.31%20PM.png)


we send a pulse from ePWM to tx1 and select rx2 using analog switch by pins SEL_A and SEL_B , and then capture using eCAP.
