
#Protoip functions

function which can be used directly from within the FPGA vendor design tool ([Xilinx Vivado design flow](xilinx_flow)) or through a Matlab interface ([Matlab design flow](matlab_flow)):

 
- [make\_template](#make_template)
- [ip\_design\_delete](#ip_design_delete)
- [ip\_design\_duplicate](#ip_design_duplicate)
- [ip\_design\_build](#ip_design_build)
- [ip\_design\_build\_debug](#ip_design_build_debug)
- [make\_rand\_stimuli](#make_rand_stimuli) (only with Xilinx Vivado design flow)
- [ip\_design\_test](#ip_design_test)
- [ip\_design\_test\_debug](#ip_design_test_debug)
- [ip\_prototype\_build](#ip_prototype_build)
- [ip\_prototype\_build\_debug](#ip_prototype_build_debug)
- [ip\_prototype\_load](#ip_prototype_load)
- [ip\_prototype\_load\_debug](#ip_prototype_load_debug)
- [ip\_prototype\_test](#ip_prototype_test)





<a name="make_template"></a>
----------
### make\_template

*Description:*
 
Build an IP prototype project template in the [WORKING DIRECTORY] according to the specified input and outputs vectors. The project configuration parameters report is available in
[WORKING  DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt.

**Xilinx Vivado design flow**

*Arguments:*

	-type <arg>	
	-project_name <arg>
	-input <arg>
	-output <arg>
	[-usage|-u]

where:

- `type` is the template project type. Now only a template with the algorithm running inside the FPGA programmable logic is supported ('PL'). *(It's a mandatory field !)*

- `project_name` is the name given to the project *(It's a mandatory field !)*

- `input` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every input vector. **NOTE:** all inputs and outputs must be of the same type: float or fix. *(It's a mandatory field !)*

- `output` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every output vector. **NOTE:** all inputs and outputs must be of the same type: float or fix. *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example 1:*

IP prototype with 2 inputs vectors:
 
- x0[10] is fixed-point (integer length 4 and fraction length 2)
- x1[2] is fixed-point (integer length 6 and fraction length 2)
  
and 1 output vector: 

- y0[3] fixed point (integer length 3 and fraction length 2)
  
`make_template -type PL -project_name my_project0 -input x0:1:fix:4:2 -input x1:2:fix:6:4 -output y0:3:fix:3:2`
  
*Example 2:*

IP prototype with 2 inputs vectors: 

- x0[1] floating point
- x1[2] floating point
  
and 1 output vector:
 
- y0[4] floating point
  
`make_template -type PL -project_name my_project0 -input x0:1:float -input x1:2:float -output y0:4:float`

**Matlab design flow**

For help information type `make_template` and press F1 key.

*Arguments:*

	'type', 'value'	
	'project_name', 'value'
	'input', 'value'
	'output', 'value'


where:

- `type` is the template project type. Now only a template with the algorithm running inside the FPGA programmable logic is supported ('PL'). *(It's a mandatory field !)*

- `project_name` is the name given to the project *(It's a mandatory field !)*

- `input` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every input vector. **NOTE:** all inputs and outputs must be of the same type: float or fix. *(It's a mandatory field !)*

- `output` is the input vector name,size and type separated by ':' symbol. Type can be: float or fix:xx:yy, where 'xx' is the integer length and 'yy' the fraction length. Input command can be repeated for every output vector. **NOTE:** all inputs and outputs must be of the same type: float or fix. *(It's a mandatory field !)*


*Example 1:*

IP prototype with 2 inputs vectors:
 
- x0[10] is fixed-point (integer length 4 and fraction length 2)
- x1[2] is fixed-point (integer length 6 and fraction length 2)
  
and 1 output vector: 

- y0[3] fixed point (integer length 3 and fraction length 2)
  
`make_template('type','PL','project_name','my_project0','input','x0:10:fix:4:2','input','x1:2:fix:6:2','output','y0:3:fix:3:2')`
  
*Example 2:*

IP prototype with 2 inputs vectors: 

- x0[1] floating point
- x1[2] floating point
  
and 1 output vector:
 
- y0[4] floating point
  
`make_template('type','PL','project_name','my_project0','input','x0:1:float','input','x1:2:float','output','y0:4:float)`


<a name="ip_design_delete"></a>
----------
### ip\_design\_delete

*Description:*
 
Delete a project from [WORKING DIRECTORY].

**Xilinx Vivado design flow**

*Arguments:*

	-project_name <arg>
	[-usage|-u]

where:

- `project_name` is the name given to the project *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example:*

delete project named 'my\_project0'

`ip_design_delete -project_name my_project0`

**Matlab design flow**

For help information type `make_template` and press F1 key.

*Arguments:*

	'project_name', 'value'

where:

- `project_name` is the name given to the project *(It's a mandatory field !)*


  

*Example:*

delete project named 'my\_project0'

`ip_design_delete -project_name my_project0`

<a name="ip_design_duplicate"></a>
----------
### ip\_design\_duplicate

*Description:*
 
Duplicate a project in [WORKING DIRECTORY].


*Arguments:*

	-from <arg>
	-to <arg>
	[-usage|-u]

where:

- `from` original project name to copy *(It's a mandatory field !)*

- `to` new project name (It's a mandatory field !)

- `usage|-u` or `help|h` is the help message

  

*Example:*

Copy of 'my\_project0' project and save it as 'my\_project1'

`ip_design_duplicate -from my_project0 -to my_project1`


<a name="ip_design_build"></a>
----------
### ip\_design\_build

*Description:*
 
Build the IP-XACT of the project named 'project\_name' according to the 
   specification in *[WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt* using Vivado HLS. 
   
The new specified inputs parameters overwrite 
   the one specified into configuration parameters
   *[WORKING DIRECTORY]/doc/project\_name/ip\_configuration_parameters.txt*.

This command should be run after 'make\_template' command only.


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

<a name="ip_design_build_debug"></a>
----------
### ip\_design\_build\_debug

*Description:*
 
Open the project named 'project\_name' in the Vivado HLS GUI to debug the IP hardware design.
  
This command can be run after 'ip\_design\_build' command only.


*Arguments:*

	-project_name <arg>
	[-usage|-u]

where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_build_debug -project_name my_project0`

<a name="make_rand_stimuli"></a>
----------
### make\_rand\_stimuli

*Description:*
 

Create input vectors with random data (-5,5) to be used as stimuli 
   by ip\_design\_test and store them in  [WORKING DIRECTORY]/ip\_design/test/stimuli/project\_name.

Expected results (using floating point double precision) 
   for the template project are stored in 
   [WORKING DIRECTORY]/ip\_design/test/results/project\_name.

This command should be run before 'ip\_design\_test' command.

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


<a name="ip_design_test"></a>
----------
### ip\_design\_test

*Description:*
 
 Run a C/RTL simulation of the project named 'project\_name' according to the 
   specification in * [WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt *
   using Vivado HLS. 
   
   The specified inputs parameters overwrite the one specified into 
   configuration parameters * [WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt*.

 This command should be run after 'make\_template' command only.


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

<a name="ip_design_test_debug"></a>
----------
### ip\_design\_test\_debug

*Description:*
 
  Open the project named 'project\_name' in the Vivado HLS GUI to debug a 
  C/RTL simulation.
  
  This command can be run after 'ip\_design\_test' command only.


*Arguments:*

	-project_name <arg> 
	-type_test <arg>
	[-usage|-u]


where:

- `project\_name` is the name given to the project *(It's a mandatory field !)*

- `type\_test` is the type of test(s) to be run. It is supported: C-simulation ('c'), RTL-simulation via Xilinx Xsim ('xsim') and RTL-simulation via Menthor Graphics Modelsim ('modelsim') *(It's a mandatory field !)*

- `usage|-u` or `help|h` is the help message

  

*Example:*

 `ip_design_test_debug -project_name my_project0 -type_test c`


<a name="ip_prototype_build"></a>
----------
### ip\_prototype\_build

*Description:*
 
  Build the IP prototype of the project named 'project\_name' 
  associated to the evaluation board name 'board\_name'
  according to the project configuration parameters
  *[WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt*.

  The specified inputs parameters overwrite the one specified into 
  configuration parameters *[WORKING DIRECTORY]/doc/project_name/ip\_configuration\_parameters.txt*.
 
  The board name must match the FPGA model. Please refer to 
  *[WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt*
  for a detailed description.
  
 IP prototype implementation report with resources utilization and power consumption 
  is available in [WORKING DIRECTORY]/doc/project\_name/ip\_prototype.txt
  
  This command should be run after 'ip\_design\_build' command only.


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

<a name="ip_prototype_build_debug"></a>
----------
### ip\_prototype\_build\_debug

*Description:*
 
  Open Vivado GUI to debug the project named 'project\_name' 
  associated to the evaluation board name 'board\_name'
  according to the project configuration parameters
  * [WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt*.
  
  This command should be run after 'ip\_prototype\_build' command only.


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


<a name="ip_prototype_load"></a>
----------
### ip\_prototype\_load

*Description:*
 
Build the FPGA Ethernet server application using SDK according 
  to the project configuration parameters
 *[WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt*
  and program the FPGA.
  
 An evaluation board connected to an host computer through an Ethernet and USB JTAG cable is required.
 
 This command must be run after 'ip\_prototype\_build' command only.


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


<a name="ip_prototype_load_debug"></a>
----------
### ip\_prototype\_load\_debug

*Description:*
 
  Open SDK to debug the the FPGA Ethernet server running on the FPGA ARM processor.
  
  This command must be run after 'ip\_prototype\_load' command only.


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


<a name="ip_prototype_test"></a>
----------
### ip\_prototype\_test

*Description:*
 
  Run a HIL test of the IP prototype named 'project\_name'
  according to the project configuration parameters
 *[WORKING DIRECTORY]/doc/project\_name/ip\_configuration\_parameters.txt*.
   
 An evaluation board connected to an host computer through an Ethernet cable is required.
 
 This command must be run after 'ip\_prototype\_load' command only.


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
