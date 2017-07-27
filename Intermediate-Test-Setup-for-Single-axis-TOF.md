## Dependicies:
1.  Since newer Kernel does not support uio_pruss, we have to go with 4.4.x.x bone kernels

   `sudo apt-get update

    sudo apt-cache search linux-image` (use bone kernels with version like this bone-linux-image-4.4.x.x)

   'sudo apt-install linux-image-4.4.73-bone-rt-r18'
2. change the default DTBO

    nano boot/uEnv.txt

    comment out the line for HDMI (video, audio)disable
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
       * it can be either 48300200.pwm or 48300200.ehrpwm
             the setup.sh and prudaq_capture.c has address 48300200.ehrpwm
             
          Stephen modified setup.sh so ideally you should not worry abt tht, but in prudaq_capture.c we need to make this change 

6. For this example we won't be using the SMA coax connectors on the board, so make sure that jumpers J4, J5 and J6 are not installed. (They enable 50 ohm termination resistors which would load down the clock signal and inputs, which we don't want in this case).

J1 is a 3 pin header labeled clock source that lets you choose where the ADC clock signal comes from. The ADC's two channels will be simultaneously sampled each time the clock goes high.

The Circuit Description doc describes the clock options in detail, but let's keep it simple and choose the GPIO clock option by installing a jumper on J1 between the center pin and the pin near the center of the board labeled "GPIO Clock".

The GPIO clock is easy to configure in software for any sample rate we want.Install a jumper on PRUDAQ board for selecting clock source, between middle and GPIO clock pin(left one,if you hold board such that PRUDAQ is written Up-right), on J1 set, consisting of three pins.
           
7.

git clone https://github.com/thetransformerr/beagle-sonic.git
cd beagle-sonic/single_axis_samples/
make Q=
./setup.sh
sudo ./prudaq_capture -i 0 -q 4 -f 200000 pru0.bin pru1.bin | hexdump -d -v | head