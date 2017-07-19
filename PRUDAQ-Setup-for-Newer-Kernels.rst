==================================================================
 Quick Start BeagleboneBlack Setup Without uboot_overlays Enabled
==================================================================

This is mostly meant to verify the `PRUDAQ Quick Start`_ test using the
jumpers and internal clock source on recent Debian images running one of
the later 4.9.x TI kernels or the 4.4.x/4.9.x bone (mainline) kernels.
Note that the former TI 4.9 kernel supports `BeagleLogic`_ (option 1) while
the latter bone kernels support prudaq_capture (option 2). Be sure and
set the jumper for the onboard oscillator instead of GPIO clock source.

.. _PRUDAQ Quick Start: https://github.com/google/prudaq/wiki/QuickStart
.. _BeagleLogic: https://github.com/abhishek-kakkar/BeagleLogic/wiki

Background
==========

The recent addition of the U-Boot BeagleBone Cape Manager patch has not
meshed well (at least for me) with running PRUDAQ data capture tools on
a plain old BeagleboneBlack, mainly because PRUDAQ requires the same pins
used by HDMI/eMMC, as well as extra pin configuration and pru support.

Contrast the newer Green and Green/Black Wireless where there is no more
HDMI connector and no need of the virtual overlay or other video support.

The up-shot is that it only seems to work after disabling uboot_overlays
in /boot/uEnv.txt and enabling the right overlay(s) either there or after
bootup.  Both BeagleLogic in general and PRUDAQ specifically require some
additional configuration post-bootup anyway, so most of this is manual for
now.

Most (if not all) of the current wiki docs and images still assume one of
the old 3.8 kernels with uio_pruss support, and the prudaq_capture examples
still depend on it.  That said, the beaglelogic kernel driver and device
tree overlay are mainlined as of now (in the TI 4.9 branches) and it works
with the default kernel drivers (uio_pruss is no longer enabled in the latest
TI kernel config).

In fact, BeagleLogic has a new install script for the latest TI kernels, so
please try that on a fresh Debian stretch image after installing 4.9-ti::

  $ cd /opt/source
  $ git clone https://github.com/abhishek-kakkar/BeagleLogic
  $ cd BeagleLogic
  $ sudo ./install.sh

The prudaq custom firmware has already been copied to /lib/firmware, so just
make a symlink::

  $ cd /lib/firmware
  $ sudo ln -snf beaglelogic-pru1-prudaq-ch01 beaglelogic-pru1-fw
  $ sudo reboot

If that works for you, great, if not, continue reading...

Changes from 3.8.x
==================

The important changes from 3.8x that affect prudaq and beaglelogic include:

* uio_pruss vs. rproc/rpmsg
* kernel device tree, overlay, and cape manager functionality
* sysfs interfaces and kernel modules
* pwm interfaces (eg, if needed for clock support)
* u-boot overlays and cape manager defaults
* many names have changed to protect the innocent...

Option 1, BeagleLogic
=====================

Follow the PRUDAQ Quick Start; assumes Debian Stretch IoT image with
4.9.35-ti-rt-r44 kernel.

From a fresh image (eg, bone-debian-stretch-iot-armhf-2017-06-04-4gb.img.xz)
run apt-get update and install the latest TI 4.9 kernel (eg, 4.9.35-ti-r44).
After running the beaglelogic install script as above, edit /boot/uEnv.txt
and disable (comment out) all of the uboot_overlay lines, eg,

::

  ###Master Enable
  #enable_uboot_overlays=1
  ...
  #uboot_overlay_pru ...

Basically comment out everything except cmdline= and uname_r=, then add these
lines near the top::

  # this is for uboot_overlays disabled
  dtb=am335x-boneblack-overlay.dtb
  cape_enable=bone_capemgr.enable_partno=cape-universalh,beaglelogic

Save and reboot, then login again and change to the prudaq source directory
(eg, wherever you cloned the repo)::

  $ cd /opt/source/
  $ git clone https://github.com/google/prudaq
  $ cd prudaq/src/BeagleLogic/

Edit the beaglelogic-prudaq-setup.sh shell script and comment out all of the
"echo" lines after the "if" statement on line 83, eg::

  #  echo bone_pwm_P9_31...  (doesn't exist any more)
  #  echo am33xx_pwm         (we're using onboard clock)
  ...
  #echo 1000
  #echo 2000

Now run the script::

  $ sudo ./beaglelogic-prudaq-setup.sh

and check for the green enable LED (next to the red power LED). If it lights
up, try the capture command::

  $ cd /opt/source/BeagleLogic/
  $ hexdump -d /dev/beaglelogic | head

As long as you get output that looks like the wiki page, ie "something near
zero" and "something near 512" you have success.  Note the onboard clock will
produce values different than the PWM clock used in the original wiki demo.

Output from /dev/beaglelogic using the onboard 10 MHz oscillator as a clock
source and default capture settings::

  $ hexdump -d /dev/beaglelogic | head
  0000000   00004   00509   00003   00509   00003   00509   00004   00508
  0000010   00004   00509   00004   00509   00004   00509   00003   00509
  0000020   00003   00509   00003   00509   00004   00508   00004   00509
  0000030   00003   00509   00004   00509   00004   00509   00003   00509
  0000040   00004   00509   00004   00509   00003   00509   00004   00509
  0000050   00003   00508   00003   00509   00004   00509   00004   00509
  0000060   00004   00509   00004   00508   00004   00509   00004   00508
  0000070   00004   00509   00003   00509   00003   00508   00004   00509
  0000080   00003   00509   00003   00509   00004   00509   00003   00508
  0000090   00003   00509   00004   00509   00004   00509   00003   00509


Option 2, prudaq_capture and derivatives
========================================

The initial testing and output below was obtained using the 4.4.75-bone-rt-r18
kernel (latest 4.4.x bone-rt) as apposed to the /dev/beaglelogic method in
Option 1 above.  The bone kernel is currently requied for the prudaq_capture
method (Option 2) which depends on the uio_pruss kernel interface (enabled
by default in bone/bone-rt kernel config).

.. note:: Switching from the 4.4 to 4.9 bone kernel with uboot_overlays disabled
   seems to take a very long time to boot (mainly between u-boot and starting the
   kernel).  You may have to wait several minutes before the kernel-driven LEDs
   start to blink.  This has not been debugged yet.

Use the same overlay config described above in uEnv.txt and check after boot::

  $ cat /sys/devices/platform/bone_capemgr/slots
   0: PF----  -1 
   1: PF----  -1 
   2: PF----  -1 
   3: PF----  -1 
   4: P-O-L-   0 Override Board Name,00A0,Override Manuf,cape-universalh

Edit/create the /etc/modprobe.d/uio_pruss.conf file and add the following::

  $ cat /etc/modprobe.d/uio_pruss.conf
  options uio_pruss extram_pool_sz=2097152

Build and install the prudaq source (the install is just the DT overlay) then
edit the setup.sh script and comment out the modprobe command and the "if" block
that loads the cape-universalh overlay (since it's already loaded).

Run the setup.sh script as root::

  $ sudo ./setup.sh

.. note:: For this to work, you will need to set the prudaq clock source jumper
   to the internal oscillator, as PWM support has broken the old prudaq PWM
   config.  The examples that use a PRU clock still work as expected. For the
   latter examples set the jumper to GPIO Clock.

Output from prudaq_capture using the PRU as a clock source for the GPIO clock::

  $ sudo ./prudaq_capture -i 0 -q 4 -f 2000 pru0.bin pru1.bin | hexdump -d -v | head
  
  2097152B of shared DDR available.
   Physical (PRU-side) address:9ea00000
  Virtual (linux-side) address: 0xb6c50000
  
  Actual GPIO clock speed is 2000.00Hz
  0000000   00000   00000   00003   00482   00159   00095   00012   00479
  0000010   00006   00512   00005   00511   00004   00511   00005   00511
  0000020   00005   00511   00005   00511   00005   00511   00005   00511
  0000030   00005   00511   00005   00511   00005   00511   00005   00511
  0000040   00005   00511   00005   00511   00005   00511   00005   00511
  0000050   00005   00511   00005   00511   00005   00511   00005   00511
  0000060   00005   00511   00005   00511   00004   00511   00005   00511
  0000070   00005   00511   00005   00511   00005   00511   00005   00511
  0000080   00004   00510   00005   00511   00005   00511   00005   00511
  0000090   00005   00511   00005   00510   00005   00511   00005   00511
          5268 bytes / second. 5268B written, 5268B read.


