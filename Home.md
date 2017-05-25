### Welcome to the beagle-sonic wiki!

This page describes the current working plan and status of project and also lists out challenges we are facing, you are more than welcome to provide your valuable suggestions.

## Goal
 A Portable 3D-Sonic Anemometer that can be used in external environments and can deliver result of research  level standard at a rate of 20Hz.

## Target 
 A 2D Sonic anemometer using commercially present hardware and use ePWM module for trigger generation and eCAP for capturing output from receiver transducer.

##  Challenge
* Design a circuit that can select transducer and drive it as transmitter or take input as receiver depending upon requirement.
* Create a program to deliver results with a predictable time-period and experiment level accuracy.


So at this initial phase of project we are experimenting with already present PWMSS(Pulse Width Modulation- Sub System) in BBB, a raw work plan is as following:
(I am using this pin diagram label chart,please report if it is outdated or you find any inconsistency: https://github.com/derekmolloy/boneDeviceTree/tree/master/docs )

-----------------
-    (ePWM0)    -
- ePWM0A(P9_31) -
-               -
- ePWM0B(P9_28) -
-               -
-----------------





-----------------
-    (ePWM1)    -
- ePWM1A(P9_31) -
-               -
- ePWM1B(P9_28) -
-               -
-----------------