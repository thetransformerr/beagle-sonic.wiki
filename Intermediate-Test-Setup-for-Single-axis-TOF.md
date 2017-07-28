## Dependicies:
1.  Since newer TI Kernel does not support uio_pruss, we have to go with bone kernels
    
    `sudo apt-get update`

    `sudo apt-cache search linux-image` 
Install any bone image with format like 4.4.X.X-bone-rt or 4.9.X.X-bone-rt

2. change the default DTBO,with HDMI enabled i.e. disable HDMI.After running the beaglelogic install script as above, edit     /boot/uEnv.txt 
        nano boot/uEnv.txt
and disable (comment out) all of the uboot_overlay lines, e.g.,
        ::

        ###Master Enable
        #enable_uboot_overlays=1
        ...
        #uboot_overlay_pru ...

Basically comment out everything except cmdline= and uname_r=, then add these lines near the top::

           # this is for uboot_overlays disabled
           dtb=am335x-boneblack-overlay.dtb
           cape_enable=bone_capemgr.enable_partno=cape-universalh
3. libzmq: 

           sudo apt-get install libtool pkg-config build-essential autoconf automake
           sudo apt-get install libzmq-dev
           wget https://github.com/zeromq/libzmq/releases/download/v4.2.1/zeromq-4.2.1.tar.gz
           tar -xvf zeromq-4.2.1.tar.gz
           cd zeromq-4.2.1
           ./autogen.sh
           ./configure && make check
           sudo make install
           sudo ldconfig
4. install libraries for python also

           sudo pip install zmq
           sudo pip install numpy

5. Check out the address of pwm module before setup.sh and prudaq_capture.c,it changes many times:
           
           ls -lh /sys/devices/platform/ocp/48300000.epwmss
   * it can be either 48300200.pwm or 48300200.ehrpwm, by default, the setup.sh and prudaq_capture.c has address 48300200.ehrpwm
             
   Stephen modified setup.sh so ideally you should not worry abt tht, but in prudaq_capture.c we need to make this change 

6. For this example we won't be using the SMA coax connectors on the board, so make sure that jumpers J4, J5 and J6 are not installed. (They enable 50 ohm termination resistors which would load down the clock signal and inputs, which we don't want in this case).

   J1 is a 3 pin header labeled clock source that lets you choose where the ADC clock signal comes from. The ADC's two channels will be simultaneously sampled each time the clock goes high.

   The [Circuit Description](https://github.com/google/prudaq/wiki/CircuitDescription) doc describes the clock options in detail, but let's keep it simple and choose the GPIO clock option by installing a jumper on J1 between the center pin and the pin near the center of the board labeled "GPIO Clock".

The GPIO clock is easy to configure in software for any sample rate we want.Install a jumper on PRUDAQ board for selecting clock source, between middle and GPIO clock pin(left one,if you hold board such that PRUDAQ is written Up-right), on J1 set, consisting of three pins.
           
***

   ## Running Program            
                ssh debian@192.168.6.2
                su
                git clone https://github.com/thetransformerr/beagle-sonic.git
                cd beagle-sonic/single_axis_samples/
                make Q=
                ./setup.sh
 *if setup.sh is once run after BBB boot, again running it would yield message of Device or Resource Busy, we can ignore it safely
                
                tmux new -s prudaq 
                sudo ./prudaq_capture -i 0 -q 4 -f 200000 pru0.bin pru1.bin | hexdump -d -v | head
             *detach tmux with ^(Cmd/ctrl)+B+D
                tmux new -s python
                python process.py

***

## Circuit Description
      I used scope to check-out the waveforms from PWM pin P9.22, to confirm abt its latency and practical implementation.

      1. Attach a jumper on J1 to enable GPIO clock in PRUDAQ
      2.take output from P9.22 and connect it to resistor and then to channel 0 of PRUDAQ, since AD9201(ADC) can take value b/w 0-2V only and no check is built in for protection
      3.use Signal generator to generate receiver signal, modes depend on sig gen, many can take external clock input, if it does than, use delayed version of PWM output.
      4. else in absence of SIG Generator, we can use a board like arduino or other BBB pwm output, code for arduino timer is        
            void setup()  { 
            pinMode(3, OUTPUT);
            pinMode(11, OUTPUT);
            TCCR2A = _BV(COM2A0) | _BV(COM2B1) | _BV(WGM21) | _BV(WGM20);
            TCCR2B = _BV(WGM22) | _BV(CS20);
            OCR2A = 199;
            OCR2B = 100;
             } 

            void loop()  { 
            // Nothing to see here.
            // These are not the I/O pins you are looking for.
             }
 I planned to use this method, but since a SIG generator with delay is better option as to sync arduino output according to PWM trigger can be tedious.
        5. connect output from SIG gen/arduino to channel 4 of prudaq.