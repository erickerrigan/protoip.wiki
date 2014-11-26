# Welcome to the protoip wiki
_**(This is just an example, a detailed wiki will be uploaded soon !)**_


### Software requirements: 

* [Vivado Design Suite](http://www.xilinx.com/products/design-tools/vivado/index.htm) 2014.3 with Vivado High-Level Synthesis (a free 30-day Evaluation is available from [Xilinx](http://www.xilinx.com/support/download.html) website)  
* [MathWorks Matlab](http://www.mathworks.co.uk/products/matlab/) 2014a under Window and Linux. It has not been tested with previous releases, but there are good chances that it will work. 
* [Mentor Graphics Modelsim](http://www.mentor.com/products/fpga/model) any version supported by Vivado Design Suite. It is required only if a test based on RTL-simulation based on Modelsim is done.


### Supported FPGA Hardware:

**protoip** supports all Xilinx 7 Series and Zynq®-7000 FPGA devices. It supports also older architectures. Please refer to [Xilinx](http://www.xilinx.com/products/design-tools/vivado/integration/esl-design/) website for a complete list. If the design purpose is to prototype the algorithm on an Evaluation Board, only the one listed here below are supported now:

* [ZedBoard](http://www.zedboard.org/product/zedboard) Zynq™-7000 Development Board  with Zynq XC7Z020   
* [MicroZed](http://www.zedboard.org/product/microzed) System-On-Module with Zynq XC7Z020   
* Xilinx Zynq-7000 All Programmable SoC [ZC706](http://www.xilinx.com/products/boards-and-kits/EK-Z7-ZC706-G.htm) Evaluation Kit with Zynq XC7Z045   
* Xilinx Zynq-7000 All Programmable SoC [ZC702](http://www.xilinx.com/products/boards-and-kits/EK-Z7-ZC702-G.htm) Evaluation Kit with Zynq XC7Z020 


### How to build quickly my first prototype (using template project): 
1.  open command prompt or terminal window 
2.  create and move to the working directory (i.e. C:\test)  
3.  `vivado -mode tcl` 
4.  `tclapp::install icl::protoip` (NOTE: only if the icl::protoip app has not been already installed)
5.   `icl::protoip::make_template -project_name my_project1 -input x0:3:fix:10:6 -input x1:7:fix:10:6 -output y0:4:fix:10:6` 
6.   edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project 
7.   create input test vectors with random data `tclapp::icl::protoip::make_rand_stimuli -project_name my_project0`
7.   `icl::protoip::ip_design_test -project_name my_project0 -num_test 1 -type_test c` (NOTE: not mandatory command) 
8.   `tclapp::icl::protoip::ip_design_test -project_name my_project0 -type_test xsim` (NOTE: not mandatory command) 
10.   `icl::protoip::ip_design_build -project_name my_project0` 
12.   `icl::protoip::ip_prototype_build -project_name my_project0 -board_name zedboard`
13.   Connect the Evaluation Board to the host system and power it on. Please refer to the Evaluation Board vendor's user guides for the setup procedure:

	* [Zedboard](Zedboard)
	* [Microzed](Microzed)
	* [ZC702](ZC702)
	* [ZC706](ZC706)

	The following connections are required:
	
	* USB JTAG programming cable for programming the FPGA
	* UART-USB cable for connecting to a serial terminal
	* Ethernet cable
	
	**NOTE:** please configure the the host's Ethernet card with a fixed IP
	
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.016.jpg" width="600px" />
	</div>

![](https://github.com/asuardi/protoip/wiki/figures/UG001_16.jpg)

1. Open a serial terminal with the following settings: baud Rate to 115200, parity to None and data Bits to 8.
14.   `icl::protoip::ip_prototype_load -project_name my_project0 -board_name zedboard` 
15.   The following messages will be shown on the serial terminal (UDP/IP server configuration is selected by default)

> 	<br><br>
> 	<div style="text-align:center" markdown="1">
> 	<img src="figures/UG002.008.jpg" width="600px" />
> 	</div>
> 	<br><br>




16.   `icl::protoip::ip_prototype_test -project_name my_project0 -num_test 10` 
17.   Test results will be logged into ip\_prototype/test/results/my\_project0 folder.


### Commands:


***make\_template***

*Description:*
 
Build an IP prototype project template in the current working directory  according to the specified input and outputs vectors.


*Arguments:*

	-project_name <arg>
	-input <arg>
	-output <arg>
	[-usage|-u]

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `input` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every input vector. **NOTE:** all inputs and outputs must be of the same type: float or fix. *(It's a mandatory field !)*

- `output` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every output vector. **NOTE:** all inputs and outputs must be of the same type: float or fix. *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example 1:*

IP prototype with 2 inputs vectors:
 
- x0[10] is fixed-point (integer length 4 and fraction length 2)
- x1[2] is fixed-point (integer length 6 and fraction length 2)
  
and 1 output vector: 

- y0[3] fixed point (integer length 3 and fraction length 2)
  
`make_template -project_name my_project0 -input x0:1:fix:4:2 -input x1:2:fix:6:4 -output y0:3:fix:3:2`
  
*Example 2:*

IP prototype with 2 inputs vectors: 

- x0[1] floating point
- x1[2] floating point
  
and 1 output vector:
 
- y0[4] floating point
  
`make_template -project_name my_project0 -input x0:1:float -input x1:2:float -output y0:4:float`



***ip\_design\_delete***

*Description:*
 
Delete a project.


*Arguments:*

	-project_name <arg>
	[-usage|-u]

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example:*

delete project named 'my_project0'

`ip\_design\_delete -project_name my_project0`


***ip\_design\_duplicate***

*Description:*
 
Duplicate a project.


*Arguments:*

	-from <arg>
	-to <arg>
	[-usage|-u]

where:

- `from` original project name to copy *(It's a mandatory field !)*

- `to` new project name (It's a mandatory field !)

- `usage|-u` or `help|h` is the help message

  

*Example:*

Copy of 'my_project0' project and save it as 'my_project1'

`ip\_design\_duplicate -from my_project0 -to my_project1`


***ip\_design\_build***

*Description:*
 
Build the IP-XACT of the project named 'project\_name' according to the 
   specification in *doc/project\_name/ip\_configuration\_parameters.txt* using Vivado HLS. 
   
   The new specified inputs parameters overwrite 
   the one specified into configuration parameters
   *doc/project\_name/ip\_configuration_parameters.txt*.
  
   This command must be run only after 'make_template' command.


*Arguments:*

	-project_name <arg>
	[-input <arg>]
	[-output <arg>]
	[-fclk <arg>]
	[-FPGA_name <arg>] 
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `input` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every input vector to update. **NOTE:** all inputs and outputs must be of the same type: float or fix.

- `output` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every output vector to update. **NOTE:** all inputs and outputs must be of the same type: float or fix.

- `fclk` is the FPGA design clock frequency 

- `FPGA_name` is the FPGA design device name. **NOTE:** Any Xilinx 7 Series and Zynq®-7000 are supported, but only a some of them are supported if the purpose is to prototype the designed IP.
 

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_build -project_name my_project0`

  `ip_design_build -project_name my_project0 -input x1:2:fix:4:6 -output y0:3:fix:2:4 -fclk 150 -FPGA_name xc7z020clg484-1`


***ip\_design\_build\_debug***

*Description:*
 
Open the project named 'project_name' in the Vivado HLS GUI to debug the IP hardware design.
  
   This command must be run only after 'ip_design_build' command.


*Arguments:*

	-project_name <arg>
	[-usage|-u]

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_build_debug -project_name my_project0`

***make\_rand\_stimuli***

*Description:*
 
   Create input vectors with random data (-5,5) to be used as stimuli 
   by ip\_design\_test. 

  This command must be run only after 'make\_template' command.


*Arguments:*

	-project_name <arg>
	[-input <arg>]
	[-output <arg>]
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `input` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every input vector to update. **NOTE:** all inputs and outputs must be of the same type: float or fix.

- `output` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every output vector to update. **NOTE:** all inputs and outputs must be of the same type: float or fix.


- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_make_rand_stimuli -project_name my_project0`

  `ip_design_make_rand_stimuli -project_name my_project0 -input x1:2:fix:4:6 -output y0:3:fix:2:4`



***ip\_design\_test***

*Description:*
 
 Run a C/RTL simulation of the project named 'project\_name' according to the 
   specification in *doc/project\_name/ip\_configuration\_parameters.txt *
   using Vivado HLS. 
   
   The specified inputs parameters overwrite the one specified into 
   configuration parameters *doc/project\_name/ip\_configuration\_parameters.txt*.

  This command must be run only after 'make_template' command.


*Arguments:*

	-project_name <arg>
	-type_test <arg>
	[-input <arg>]
	[-output <arg>]
	[-fclk <arg>] 
	[-FPGA_name <arg>]
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `type\_test` is the type of test(s) to be run. It is supported: C-simulation ('c'), RTL-simulation via Xilinx Xsim ('xsim') and RTL-simulation via Menthor Graphics Modelsim ('modelsim') *(It's a mandatory field !)*

- `input` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every input vector to update. **NOTE:** all inputs and outputs must be of the same type: float or fix.

- `output` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every output vector to update. **NOTE:** all inputs and outputs must be of the same type: float or fix.

- `fclk` is the FPGA design clock frequency 

- `FPGA_name` is the FPGA design device name. **NOTE:** Any Xilinx 7 Series and Zynq®-7000 are supported, but only a some of them are supported if the purpose is to prototype the designed IP.
 

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_test -project_name my_project0 -num_test 1 -type_test c`

  `ip_design_test -project_name my_project0 -num_test 1 -type_test c -input x1:2:fix:4:6 -output y0:3:fix:2:4 -fclk 150 -FPGA_name xc7z020clg484-1`

***ip\_design\_test\_debug***

*Description:*
 
Open the project named 'project\_name' in the Vivado HLS GUI to run a 
  C/RTL simulation.

  This command must be run only after 'ip\_design\_test' command.


*Arguments:*

	-project_name <arg> 
	[-usage|-u]


where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*


- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_test_debug -project_name my_project0`



***ip\_prototype\_build***

*Description:*
 
  Build the IP prototype of the project named 'project\_name' 
  associated to the evaluation board name 'board\_name'
  according to the project configuration parameters
  *doc/project\_name/ip\_configuration\_parameters.txt*.

  The specified inputs parameters overwrite the one specified into 
  configuration parameters *doc/project_name/ip\_configuration\_parameters.txt*.
 
  The board name must match the FPGA model. Please refer to 
  *doc/project\_name/ip\_configuration\_parameters.txt*
  for a detailed description.
  
  This command must be run only after 'ip\_design\_build' command.


*Arguments:*

	-project_name <arg>
	-board_name <arg>
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `board_name` is the number of test(s) to be run *(It's a mandatory field !)* **NOTE:** Prototype is available only on the supported Evaluation boards which mount the following FPGAs:
	- zedboard : FPGA name should be xc7z020clg484-1
	- microzedboard : FPGA name should be xc7z020clg400-1
	- zc702 : FPGA name should be xc7z020clg484-1
	- zc706 : FPGA name should be xc7z045ffg900-2

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_prototype_build -project_name my_project0 -board_name zedboard`


***ip\_prototype\_build\_debug***

*Description:*
 
  Open Vivado GUI to debug the project named 'project\_name' 
  associated to the evaluation board name 'board_name'
  according to the project configuration parameters
  *doc/project\_name/ip\_configuration\_parameters.txt*.
  
  This command must be run only after 'ip\_prototype\_build' command.


*Arguments:*

	-project_name <arg>
	-board_name <arg>
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `board_name` is the number of test(s) to be run *(It's a mandatory field !)* **NOTE:** Prototype is available only on the supported Evaluation boards which mount the following FPGAs:
	- zedboard : FPGA name should be xc7z020clg484-1
	- microzedboard : FPGA name should be xc7z020clg400-1
	- zc702 : FPGA name should be xc7z020clg484-1
	- zc706 : FPGA name should be xc7z045ffg900-2

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_prototype_build_debug -project_name my_project0 -board_name zedboard`



***ip\_prototype\_load***

*Description:*
 
Build the FPGA Ethernet server application using SDK according 
  to the project configuration parameters
 *doc/project\_name/ip\_configuration\_parameters.txt*
  and program the FPGA.
  
 An evaluation board connected to an host computer through an Ethernet and USB JTAG cable is required.
 
 This command must be run only after 'ip\_prototype\_build' command.


*Arguments:*

	-project_name <arg>
	-board_name <arg>
	-type_eth <arg>
	[-mem_base_address <arg>]
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `board_name` is the number of test(s) to be run *(It's a mandatory field !)* **NOTE:** Prototype is available only on the supported Evaluation boards which mount the following FPGAs:
	- zedboard : FPGA name should be xc7z020clg484-1
	- microzedboard : FPGA name should be xc7z020clg400-1
	- zc702 : FPGA name should be xc7z020clg484-1
	- zc706 : FPGA name should be xc7z045ffg900-2

- `type_eth` is the Ethernet connection protocol ('udp' for UDP-IP a connection or 'tcp' for TCP-IP a connection) *(It's a mandatory field !)*

- `mem_base_address` is the DDR3 memory base address where input and output vectors are stored

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_prototype_load -project_name my_project0  -board_name zedboard -type_eth udp`
`ip_prototype_load -project_name my_project0  -board_name zedboard -type_eth udp -mem_base_address 33554432`



***ip\_prototype\_load***

*Description:*
 
  Open SDK to debug the the FPGA Ethernet server running on the FPGA ARM processor.
  
  This command must be run only after 'ip\_prototype\_load' command.


*Arguments:*

	-project_name <arg>
	-board_name <arg>
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `board_name` is the number of test(s) to be run *(It's a mandatory field !)* **NOTE:** Prototype is available only on the supported Evaluation boards which mount the following FPGAs:
	- zedboard : FPGA name should be xc7z020clg484-1
	- microzedboard : FPGA name should be xc7z020clg400-1
	- zc702 : FPGA name should be xc7z020clg484-1
	- zc706 : FPGA name should be xc7z045ffg900-2

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_prototype_load_debug -project_name my_project0 -board_name zedboard`



***ip\_prototype\_test***

*Description:*
 
  Run a HIL test of the IP prototype named 'project\_name'
  according to the project configuration parameters
 *doc/project\_name/ip\_configuration\_parameters.txt*.
   
 An evaluation board connected to an host computer through an Ethernet cable is required.
 
 This command must be run only after 'ip\_prototype\_load' command.


*Arguments:*

	-project_name <arg>
	-board_name <arg>
	-num_test <arg>
	[-usage|-u]
	

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `board_name` is the number of test(s) to be run *(It's a mandatory field !)* **NOTE:** Prototype is available only on the supported Evaluation boards which mount the following FPGAs:
	- zedboard : FPGA name should be xc7z020clg484-1
	- microzedboard : FPGA name should be xc7z020clg400-1
	- zc702 : FPGA name should be xc7z020clg484-1
	- zc706 : FPGA name should be xc7z045ffg900-2

- `num\_test` is the number of test(s) to be run *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_prototype_test -project_name my_project0 -board_name zedboard -num_test 1`

