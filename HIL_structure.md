# HIL structure

Protoip uses several software tools for managing projects:

1. Matlab
2. Vivado
3. Vivado HLS
4. Xilinx SDK

## PL template

Note that in PL template CPU is used only for handling data transfer between PC and FPGA.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/porotoip_wiki_pitures/full_PL_structure.png" width="600px" />
</div>

## SOC template

In SoC template CPU is invloved in calculations. CPU can call FPGA accelerator when required.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/porotoip_wiki_pitures/full_SOC_structure.png" width="600px" />
</div>