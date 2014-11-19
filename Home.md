# Welcome to the protoip wiki
_**(This is just an example, a detailed wiki will be uploaded soon !)**_


### Software requirements: 

* [Vivado Design Suite](http://www.xilinx.com/products/design-tools/vivado/index.htm) 2014.3 with Vivado High-Level Synthesis (a free 30-day Evaluation is available from [Xilinx](http://www.xilinx.com/support/download.html) website)  
* [MathWorks Matlab](http://www.mathworks.co.uk/products/matlab/) 2014a under Window and Linux. It has not been tested with previous releases, but there are good chances that it will work. 
* [Mentor Graphics Modelsim](http://www.mentor.com/products/fpga/model) any version supported by Vivado Design Suite. It is required only if a test based on RTL-simulation based on Modelsim is done.


### Supported FPGA Hardware:

ICL SDK4FPGA supports all Xilinx 7 Series and Zynq®-7000 FPGA devices. It supports also older architectures. Please refer to [Xilinx](http://www.xilinx.com/products/design-tools/vivado/integration/esl-design/) website for a complete list. If the design purpose is to prototype the algorithm on an Evaluation Board, only the one here below are supported now (we are committed to expand this set):

* [ZedBoard](http://www.zedboard.org/product/zedboard) Zynq™-7000 Development Board  with Zynq XC7Z020   
* [MicroZed](http://www.zedboard.org/product/microzed) System-On-Module with Zynq XC7Z020   
* Xilinx Zynq-7000 All Programmable SoC [ZC706](http://www.xilinx.com/products/boards-and-kits/EK-Z7-ZC706-G.htm) Evaluation Kit with Zynq XC7Z045   
* Xilinx Zynq-7000 All Programmable SoC [ZC702](http://www.xilinx.com/products/boards-and-kits/EK-Z7-ZC702-G.htm) Evaluation Kit with Zynq XC7Z020 


### How to build a prototype: 
- open command prompt (cmd) 
- create and move to a temporary working directory (C:\test)  
- `vivado -mode tcl` 
- `tclapp::install icl::protoip` (NOTE: only if the icl::protoip app has not been aready installed)
- `tclapp::icl::protoip::make_template -project_name my_project0 -input x0:3:fix:10:6 -input x1:7:fix:10:6 -output y0:4:fix:10:6` 
- edit `ip_design/src/foo_user.cpp` and `ip_design/src/foo_user.m` file according to your algorithm or skip this step to build the example design 
- `tclapp::icl::protoip::ip_design_test -project_name my_project0 -num_test 1 -type_test c` (NOTE: not mandatory command) 
- `tclapp::icl::protoip::ip_design_test -project_name my_project0 -num_test 1 -type_test xsim` (NOTE: not mandatory command) 
- `tclapp::icl::protoip::ip_design_test_debug -project_name my_project0` (NOTE: not mandatory command) 
- `tclapp::icl::protoip::ip_design_build -project_name my_project0` 
- `tclapp::icl::protoip::ip_design_build_debug -project_name my_project0` (NOTE: not mandatory command) 
- `tclapp::icl::protoip::ip_prototype_build -project_name my_project0` 
- `tclapp::icl::protoip::ip_prototype_build_debug -project_name my_project0`  (NOTE: not mandatory command) 
- `tclapp::icl::protoip::ip_prototype_load -project_name my_project0` 
- `tclapp::icl::protoip::ip_prototype_load_debug -project_name my_project0`  (NOTE: not mandatory command) 
- `tclapp::icl::protoip::ip_prototype_test -project_name my_project0 -num_test 10` 
- `tclapp::icl::protoip::ip_design_delete -project_name my_project0`  (NOTE: not mandatory command)
- `tclapp::icl::protoip::ip_design_duplicate -from my_project0 -to my_project1`  (NOTE: not mandatory command)

