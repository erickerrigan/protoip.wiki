# Design templates


- PL template -  programmable logic template. With this template user's code goes to FPGA logic only, while CPU is used only for data transfer.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/porotoip_wiki_pitures/PL_structure.png" width="600px" />
</div>

- SoC template - heterogenious implementation template. With this template user's code goes both to FPGA and CPU.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/porotoip_wiki_pitures/SoC_structure.png" width="600px" />
</div>

- input/output - interface between CPU and FPGA. Note that for PL template CPU<->FPGA interfaces have the same variables with SoC external intefaces interfaces.


- soc_input/soc_output - SoC interfaces in SoC template.

