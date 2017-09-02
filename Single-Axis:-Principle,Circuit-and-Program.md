## Principle:

Here we would be using PWM module to generate pulse of 40 kHz wave, one of the two PRU, PRU0 provides the clock for PRU-DAQ, which samples the output from sensors.The following diagram explains the flow of data in software:
![Data Flow in Software](https://github.com/thetransformerr/beagle-sonic/raw/master/wiki_docs/Screen%20Shot%202017-08-27%20at%2012.39.01%20PM.png)


### TOF determination:

For Time Of Flight(TOF), i.e. time taken by wave for travelling distance between tx and rx sensors, We are using correlation method, which basically finds the similarity between the two waves and hence report the time difference between transmitted wave and received wave.

This method is better over other methods like threshold method because it can handle disturbances and noise in waves sampled by ADC, for better results we can combine it with Fast Fourrier Transformation(FFT).

Below Image depicts the result of correlation b/w tx, rx wave.

![wave](https://github.com/thetransformerr/beagle-sonic/raw/master/wiki_docs/Screen%20Shot%202017-08-27%20at%202.12.03%20PM.png)

### Circuit For Testing:


Since designing the circuit was not the first preference during the project, as for most of the time we focused on method for TOF determination, however for testing purpose, I have used two circuits, first one was using Arduino uno, in this method we try to establish the validity of TOF result obtained from correlation method , following circuit might need some improvement like voltage conditioning or regularisation 

![test](https://github.com/thetransformerr/beagle-sonic/raw/master/wiki_docs/Screen%20Shot%202017-08-30%20at%207.23.02%20AM.png)

In second circuit we use following devices and boards 
1. HC-SR04
2. LM-324 DIP IC 
3. Capacitor()
4. Resistors
5. MA40S4R
 check using oscilloscope if the PWM module is working as expected.Another circuit that is ideal, but not tried by me, is also attached here, which I plan to implement after GSOC.