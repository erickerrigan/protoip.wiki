# Protoip Wiki
    123

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/logo.jpg" width="600px" />
</div>

**Protoip** enables scientists and engineers for quickly prototyping **C-based algorithms** in FPGA hardware (Xilinx Zynq™) in just 4 steps:

1. Pick up and configure a customizable design template
2. Code the algorithm using C language
3. Verify the algorithm behaviour through a C/RTL simulation
4. Build the prototype and test the algorithm with an Hardware In the Loop (HIL) experimental setup

**Protoip** comes as a collection of [library functions](functions) which can be used directly from within the FPGA vendor design tool ([Xilinx Vivado design flow](xilinx_flow)) or through a Matlab interface ([Matlab design flow](matlab_flow)).

**Protoip** requires only:

- [C/C++ programming expertises](language)
- [*Software*](software): 
	- Xilinx [Vivado Design Suite](http://www.xilinx.com/products/design-tools/vivado/index.htm) (minimum supported version is 2014.4) with Vivado High-Level Synthesis installed on a Window or Linux PC (a free 30-day Evaluation is available from [Xilinx](http://www.xilinx.com/support/download.html) website)
	- [MathWorks Matlab](http://www.mathworks.co.uk/products/matlab/) 2014a under Window and Linux is required to use the Matlab interface is used and to run the Hardware In the Loop (HIL) test
- [*Hardware*](hardware): a supported Xilinx Zynq™-based FPGA evaluation board to run the Hardware In the Loop (HIL) test


----------


### Build my first prototype (using PL template project)

Select the design flow you feel familiar (a mixed design flow is also supported):

- [Xilinx Vivado design flow example design (command line)](#example_xilinx_cml)
- [Xilinx Vivado design flow example design (GUI)](#example_xilinx_gui)
- [Matlab design flow example design](#example_matlab)

<a name="example_xilinx_cml"></a>
##### Xilinx Vivado design flow example design (command line)

1.  [Install](xilinx_flow) **protoip** application
2.  open command prompt (or terminal window)
2.  create and move to the WORKING DIRECTORY (i.e. C:\test)  
3.  `vivado -mode tcl` 
5.   `icl::protoip::make_template -type PL -project_name my_project0 -input x0:3:fix:10:6 -input x1:7:fix:10:6 -output y0:4:fix:10:6` 
6.   edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project 
7.   create input test vectors with random data `icl::protoip::make_rand_stimuli -project_name my_project0` (NOTE: only running before `icl::protoip::ip_design_test`)
7.   `icl::protoip::ip_design_test -project_name my_project0 -type_test c` (NOTE: not mandatory command) 
8.   `icl::protoip::ip_design_test -project_name my_project0 -type_test xsim` (NOTE: not mandatory command) 
10.   `icl::protoip::ip_design_build -project_name my_project0` 
12.   `icl::protoip::ip_prototype_build -project_name my_project0 -board_name zedboard`
13.   Connect the Evaluation Board to the host system and power it on. Please refer to the Evaluation Board vendor's user guides for the setup procedure:

	* [Zedboard](Zedboard)
	* [Microzed](Microzed)
	* [ZC702](ZC702)
	* [ZC706](ZC706)

	The following connections are required:
	
	* USB JTAG programming cable for programming the FPGA
	* Ethernet cable

	and an optinional

	* UART-USB cable for connecting the FPGA with a serial terminal
	
	**NOTE:** please configure the the host's Ethernet card with a fixed IP
	
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/client_config.jpg" width="600px" />
	</div>


1. Open a serial terminal with the following settings: baud Rate to 115200, parity to None and data Bits to 8. (NOTE: not mandatory command)
14.   `icl::protoip::ip_prototype_load -project_name my_project0 -board_name zedboard -type_eth udp` 
15.   The following messages will be shown on the serial terminal if opened (UDP/IP server configuration is selected by default)

	<br><br>
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/console.jpg" width="600px" />
	</div>
	<br><br>



16.   `icl::protoip::ip_prototype_test -project_name my_project0 -board_name zedboard -num_test 10` 
17.   Test results will be logged into [WORKING DIRECTORY]/ip\_prototype/test/results/my\_project0 folder.


<a name="example_xilinx_gui"></a>
##### Xilinx Vivado design flow example design (GUI)

1.  [Install](xilinx_flow) **protoip** application
2.  open Vivado GUI and using TCl console
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/vivado_tcl.jpg" width="600px" />
	</div>
2.  create and move to the WORKING DIRECTORY (i.e. C:/test)   
5.   `icl::protoip::make_template -type PL -project_name my_project0 -input x0:3:fix:10:6 -input x1:7:fix:10:6 -output y0:4:fix:10:6` 
6.   edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project 
7.   create input test vectors with random data `icl::protoip::make_rand_stimuli -project_name my_project0` (NOTE: only running before `icl::protoip::ip_design_test`)
7.   `icl::protoip::ip_design_test -project_name my_project0 -type_test c` (NOTE: not mandatory command) 
8.   `icl::protoip::ip_design_test -project_name my_project0 -type_test xsim` (NOTE: not mandatory command) 
10.   `icl::protoip::ip_design_build -project_name my_project0` 
12.   `icl::protoip::ip_prototype_build -project_name my_project0 -board_name zedboard`
13.   Connect the Evaluation Board to the host system and power it on. Please refer to the Evaluation Board vendor's user guides for the setup procedure:

	* [Zedboard](Zedboard)
	* [Microzed](Microzed)
	* [ZC702](ZC702)
	* [ZC706](ZC706)

	The following connections are required:
	
	* USB JTAG programming cable for programming the FPGA
	* Ethernet cable

	and an optinional

	* UART-USB cable for connecting the FPGA with a serial terminal
	
	**NOTE:** please configure the the host's Ethernet card with a fixed IP
	
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/client_config.jpg" width="600px" />
	</div>


1. Open a serial terminal with the following settings: baud Rate to 115200, parity to None and data Bits to 8. (NOTE: not mandatory command)
14.   `icl::protoip::ip_prototype_load -project_name my_project0 -board_name zedboard -type_eth udp` 
15.   The following messages will be shown on the serial terminal if opened (UDP/IP server configuration is selected by default)

	<br><br>
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/console.jpg" width="600px" />
	</div>
	<br><br>



16.   `icl::protoip::ip_prototype_test -project_name my_project0 -board_name zedboard -num_test 10` 
17.   Test results will be logged into [WORKING DIRECTORY]/ip\_prototype/test/results/my\_project0 folder.


<a name="example_matlab"></a>
##### Matlab design flow example design



1.  [Install](matlab_flow) **protoip** application
2.  open Matlab
2.  create and move to the WORKING DIRECTORY (i.e. C:\test)  
5.   `make_template('type','PL','project_name','my_project0','input','x0:3:fix:10:10','input','x1:1:fix:9:9','output','y0:2:fix:5:5')` 
6.   edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project 
7.   `ip_design_test('project_name','my_project0','type_test','c','num_test',1)` (NOTE: not mandatory command) 
8.   `ip_design_test('project_name','my_project0','type_test','xsim','num_test',1)` (NOTE: not mandatory command) 
10.   `ip_design_build('project_name','my_project0')` 
12.   `ip_prototype_build('project_name','my_project0','board_name','zedboard')`
13.   Connect the Evaluation Board to the host system and power it on. Please refer to the Evaluation Board vendor's user guides for the setup procedure:

	* [Zedboard](Zedboard)
	* [Microzed](Microzed)
	* [ZC702](ZC702)
	* [ZC706](ZC706)

	The following connections are required:
	
	* USB JTAG programming cable for programming the FPGA
	* Ethernet cable

	and an optinional

	* UART-USB cable for connecting the FPGA with a serial terminal
	
	
	**NOTE:** please configure the the host's Ethernet card with a fixed IP
	
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/client_config.jpg" width="600px" />
	</div>


1. Open a serial terminal with the following settings: baud Rate to 115200, parity to None and data Bits to 8. (NOTE: not mandatory command)
14.   `ip_prototype_load('project_name','my_project0','board_name','zedboard','type_eth','udp')` 
15.   The following messages will be shown on the serial terminal if opened (UDP/IP server configuration is selected by default)

	<br><br>
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/console.jpg" width="600px" />
	</div>
	<br><br>



16.   `ip_prototype_test('project_name','my_project0','board_name','zedboard','num_test',10)` 
17.   Test results will be logged into [WORKING DIRECTORY]/ip\_prototype/test/results/my\_project0 folder.


