Early Testing and Capture Results
=================================

This is mainly to document the initial setup and verify the outputs of
GSoC 2016 prudaq code and define a way ahead for completion.

With only a Saleae USB logic analyzer available, the following hoookup
in Figure 1 was used for testing.

Use the `new setup doc`_ Option 2 configuration and set the clock jumper
for GPIO CLock.  Connect two jumper wires as shown

.. _new setup doc: PRUDAQ-Setup-for-Newer-Kernels.rst

.. figure:: images/bbb_p8-42_capture_test.png
   :align: center
   :scale: 90%

   Figure 1. Logic Analyzer P8_42 Capture Test Hookup

Unless one of the components is really funky, the above should have no ground
loops; without the GND1 connected the inputs float and you get a weird looking
capture, as shown in Figure 2.

.. figure:: images/saleae_P8_42-capture.png
   :align: center

   Figure 2. Logic Analyzer P8_42 Capture results (no GND1)

As seen in Figure 3 it looks much better with GND1 connected to beaglebone GND.

.. figure:: images/saleae_P8_42-gnd-capture.png
   :align: center

   Figure 3. Logic Analyzer P8_42 Capture results	(with GND1 connected)

This is an early hacked up Fritzing breadboard diagram of one-axis test setup
(without proper MAXQ 7667 TX and RX boards or "curvy" lines).

.. figure:: images/PRUDAQBase_Sketch_bb.png
   :align: center

   Figure 4. Preliminary Test Configuration Wiring Diagram


