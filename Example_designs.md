#Example designs

This section lists the example applications built with the **protoip**. All the examples are available on [GitHub](https://github.com/asuardi/protoip.git).

## Algorithm targeting FPGA programmable logic (PL): 

* [LQR controller is available in `example/PL_lqr_controller` folder](#PL_lqr_controller)
* [Explict MPC controller is available in `example/PL_eMPC_controller` folder](#PL_eMPC_controller)
* [Fast Gradient Method (FGM) controller is available in `example/PL_fgm_controller` folder](#PL_fgm_controller)


<a name="PL_lqr_controller"></a>
----------
### PL - LQR controller



Control of a b747 aircraft with a Linear-Quadratic Regulator running on an FPGA

(6 states, 2 outputs, 3 inputs, Ts=1s)

LQR controller and plant model source data are available from *ip\_design/src/LQR\_example.mat* file

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/lqr_b747.jpg" width="600px" />
</div>

To test the LQR algorithm with the HIL experimental setup using a Zedboard:

**Xilinx Vivado design flow**

1. Install protoip if it is not already installed
2. [Download the example design](https://github.com/asuardi/protoip/archive/master.zip)
2. Open Xilinx Vivado (console mode or GUI) and move to the example design folder
3. type `source make_vivado.tcl`

**Matlab design flow**

1. Install protoip if it is not already installed
2. [Download the example design](https://github.com/asuardi/protoip/archive/master.zip)
2. Open Matlab and move to the example design folder
3. run `make_matkab.m`


Closed-loop discrete-time test using the Hardware in the loop experimental setup from an initial state to the state state.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/lqr_test_results.png" width="600px" />
</div>

<a name="PL_eMPC_controller"></a>
----------
### PL - Explict MPC controller

Control of an inverted pendulum with an Explict MPC controller generated using [MPT toolbox](http://people.ee.ethz.ch/~mpt/3/).

(2 states, 1 outputs, 1 inputs, Ts=0.4s)


Fast Gradient Algorithm controller and plant model source data are available from *ip\_design/src/eMPC\_inverted\_pendulum.mat* file

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/eMPC_pendulum.jpg" width="600px" />
</div>

To test the LQR algorithm with the HIL experimental setup using a Zedboard:

**Xilinx Vivado design flow**

1. Install protoip if it is not already installed
2. [Download the example design](https://github.com/asuardi/protoip/archive/master.zip)
2. Open Xilinx Vivado (console mode or GUI) and move to the example design folder
3. type `source make_vivado.tcl`

**Matlab design flow**

1. Install protoip if it is not already installed
2. [Download the example design](https://github.com/asuardi/protoip/archive/master.zip)
2. Open Matlab and move to the example design folder
3. run `make_matkab.m`

Closed-loop discrete-time test using the Hardware in the loop experimental setup from an initial state to the state state.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/eMPC_test_results.png" width="600px" />
</div>


<a name="PL_fgm_controller"></a>
----------
### PL - Fast Gradient controller


Control of an overhead crane with Fast Gradient Algorithm (FGM) running on an FPGA

(8 states, 3 outputs, 2 inputs, Ts=10ms) 

Fast Gradient Algorithm controller and plant model source data are available from *ip\_design/src/FGM\_example.mat* file

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/fgm_crane.jpg" width="600px" />
</div>

To test the Explicit MPC algorithm with the HIL experimental setup using a Zedboard:

**Xilinx Vivado design flow**

1. Install protoip if it is not already installed
2. [Download the example design](https://github.com/asuardi/protoip/archive/master.zip)
2. Open Xilinx Vivado (console mode or GUI) and move to the example design folder
3. type `source make_vivado.tcl`

**Matlab design flow**

1. Install protoip if it is not already installed
2. [Download the example design](https://github.com/asuardi/protoip/archive/master.zip)
2. Open Matlab and move to the example design folder
3. run `make_matkab.m`

Closed-loop discrete-time test using the Hardware in the loop experimental setup from an initial state to the state state.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/fgm_test_results.png" width="600px" />
</div>