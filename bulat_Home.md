# Protoip Wiki

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/logo.jpg" width="600px" />
</div>

**Protoip** is a software tool for rapid design and verification of online optimization algoritms on field-programmable gate arrays (FPGAs) and systems-on-a-chip (SoCs). The tool allows abstacting many low-level implementation details while focusing on design exploration and hardware-in-the-loop (HIL) simulation-based verification.

On the hardware level Protoip uses one of the [supported Zynq-based evaluation boards](hardware). Zynq SoC incorporates dual-core ARM processor and FPGA logic, which allows hardware (FPGA), heterogenious (CPU+FPGA) and software (CPU) implementations.

The main steps of the desig flow can be performed via Matlab command line enveronemnt and/or [Tcl environemnt](http://www.xilinx.com/support/documentation/sw_manuals/xilinx2013_1/ug835-vivado-tcl-commands.pdf).
interface:

1. Build a project template by providing design parameters (e.g. number of algorithm inputs/outputs, clock frequency).
2. Code the algorithm using [C/C++](language).
3. Perform FPGA circuit synthesis and get time and resource usage estimation.
4. Build the prototype and test the algorithm with a HIL experimental setup.
