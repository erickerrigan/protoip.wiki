# [ip_design](#ip_design) and [ip_prototype](#ip_prototype) table format

<br><br>

<a name="ip_design"></a>
##ip_design

| row index in ip_design.dat  | Matlab variable name (available only for Matlab design flow) | Description           | 
|-------------|-------------|-------------|
|1| Vivado_HLS_IP_target_clock_ns | Vivado HLS IP target clock period (ns)| 
|2| Vivado_HLS_IP_estimated_clock_ns | Vivado HLS IP estimated clock period (ns)|
|3| Vivado_HLS_user_function_target_clock_ns | Vivado HLS user function target clock period (ns)|
|4| Vivado_HLS_user_function_estimated_clock_ns | Vivado HLS user function estimated clock period (ns)|
|5| Vivado_HLS_IP_latency_clk_cycles | Vivado HLS IP latency (clock cycles)| 
|6| Vivado_HLS_IP_latency_us | Vivado HLS IP latency (us)|
|7| Vivado_HLS_user_function_latency_clk_cycles | Vivado HLS user function latency (clock cycles)| 
|8| Vivado_HLS_user_function_latency_us | Vivado HLS user function latency (us)|
|9| Vivado_HLS_IP_BRAM_18K |Vivado HLS IP number of BRAM_18K used|
|10| Vivado_HLS_IP_DSP48E | Vivado HLS IP number of DSP48E used|
|11| Vivado_HLS_IP_FF | Vivado HLS IP number of FF used|
|12| Vivado_HLS_IP_LUT | Vivado HLS IP number of LUT used|
|13| Vivado_HLS_user_function_BRAM_18K | Vivado HLS user function number of BRAM_18K used|
|14| Vivado_HLS_user_function_DSP48E |Vivado HLS user function number of DSP48E used|
|15| Vivado_HLS_user_function_FF | Vivado HLS user function number of FF used|
|16| Vivado_HLS_user_function_LUT | Vivado HLS user function number of LUT used|


<br><br>

<a name="ip_prototype"></a>
##ip_prototype

| row index in ip_design.dat  | Matlab variable name (available only for Matlab design flow) | Description           | 
|-------------|-------------|-------------|
|1| Vivado_FPGA_target_clock_ns | Post Place & Route Vivado FPGA target clock period (ns)| 
|2| Vivado_FPGA_achieved_clock_ns | Post Place & Route Vivado FPGA achieved clock period (ns). If it is a negative number, the timing constraint is not met and it indicates the slack.|
|3| Vivado_FPGA_pw_total_pr | Post Place & Route Vivado FPGA total power consumption (Watts)|
|4| Vivado_FPGA_pw_dyn_pr | Post Place & Route Vivado FPGA dynamic power consumption (Watts)|
|5| Vivado_FPGA_pw_sta_pr | Post Place & Route Vivado FPGA static power consumption (Watts)|
|6| Vivado_IP_pw_total_pr | Post Place & Route Vivado IP total power consumption (Watts)|
|7| Vivado_user_function_pw_total_pr | Post Place & Route Vivado user function total power consumption (Watts)|
|8| Vivado_PS7_pw_total_pr | Post Place & Route Vivado ARM Cortex-A9 power consumption (Watts)|
|9| Vivado_FPGA_LUT_pr | Post Place & Route Vivado FPGA number of LUT used|
|10| Vivado_FPGA_FF_pr | Post Place & Route Vivado FPGA number of FF used|
|11| Vivado_FPGA_RAMB_pr | Post Place & Route Vivado FPGA number of BRAM_18K used|
|12| Vivado_FPGA_DSP48_pr | Post Place & Route Vivado FPGA number of DSP48E used|
|13| Vivado_IP_LUT_pr | Post Place & Route Vivado IP number of LUT used|
|14| Vivado_IP_FF_pr | Post Place & Route Vivado IP number of FF used|
|15| Vivado_IP_RAMB_pr | Post Place & Route Vivado IP number of BRAM_18K used|
|16| Vivado_IP_DSP48_pr | Post Place & Route Vivado IP number of DSP48E used|
|17| Vivado_user_function_LUT_pr|  Post Place & Route Vivado user function number of LUT used|
|18| Vivado_user_function_FF_pr | Post Place & Route Vivado user function number of FF used|
|19| Vivado_user_function_RAMB_pr | Post Place & Route Vivado user function number of BRAM_18K used|
|20| Vivado_user_function_DSP48_pr | Post Place & Route Vivado user function number of DSP48E used|
|21| Vivado_FPGA_LUT_synth | Post Synthesis Vivado FPGA number of LUT used|
|22| Vivado_FPGA_FF_synth | Post Synthesis Vivado FPGA number of FF used|
|23| Vivado_FPGA_RAMB_synth | Post Synthesis Vivado FPGA number of BRAM_18K used|
|24| Vivado_FPGA_DSP48_synth | Post Synthesis Vivado FPGA number of DSP48E used|
|25| Vivado_IP_LUT_synth | Post Synthesis Vivado IP number of LUT used|
|26| Vivado_IP_FF_synth | Post Synthesis Vivado IP number of FF used|
|27| Vivado_IP_RAMB_synth | Post Synthesis Vivado IP number of BRAM_18K used|
|28| Vivado_IP_DSP48_synth | Post Synthesis Vivado IP number of DSP48E used|
|29| Vivado_user_function_LUT_synth | Post Synthesis Vivado user function number of LUT used|
|30| Vivado_user_function_FF_synth | Post Synthesis Vivado user function number of FF used|
|31| Vivado_user_function_RAMB_synth | Post Synthesis Vivado user function number of BRAM_18K used|
|32| Vivado_user_function_DSP48_synth | Post Synthesis Vivado user function number of DSP48E used|
|33| Vivado_FPGA_pw_total_synth | Post Synthesis Vivado FPGA total power consumption (Watts)|
|34| Vivado_FPGA_pw_dyn_synth | Post Synthesis Vivado FPGA dynamic power consumption (Watts)|
|35| Vivado_FPGA_pw_sta_synth | Post Synthesise Vivado FPGA static power consumption (Watts)|
|36| Vivado_IP_pw_total_synth | Post Synthesis Vivado IP total power consumption (Watts)|
|37| Vivado_user_function_pw_total_synth | Post Synthesis Vivado user function total power consumption (Watts)|
|38| Vivado_PS7_pw_total_synth | Post Synthesis Vivado ARM Cortex-A9 power consumption (Watts)|