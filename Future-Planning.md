# Remaining Tasks

* make a portable structure for 2-d axis
* configure and fine tune the sampling frequency to obtain better results
* fix the tasks specified in code with comment "//todo"
* modify PRU assembly code to provide better control over the sampling pattern and pwm i.e. control PWM with pru and collect samples only around the time, when wave was sent over the axis.


## Improvements/Additional Features:
Once the following features gets implemented completely, this project can be considered as almost complete to be used as substitute for other available devices

* Modify the current principle used for finding wind speed, i.e. currently the wind speed is actually an estimation due to the method used for determining speed of sound with temperature and humidity, however this dependency can be eliminated if instead of determining TOF for one direction of a axis, we find TOF for both directions along a axis, in that way we obtain accurate wind speed and sound speed, which in turn can also be used to find the temperature.
This method was the goal for GSoC 17 but couldn't be completed due to the complexity involved in switching modes of sensors from tx to rx and rx to tx.

* Implement the circuit setup as portable and waterproof to be used in real environmental conditions.

* Implement a network of BBB such that one of them acts as a central node and runs a server that collects results from other BBB wirelessly and can display the result in useful manner to any client making request through api, or something like that.