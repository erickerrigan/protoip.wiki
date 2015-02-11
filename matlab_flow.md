# Matlab design flow

----------
## Before you start:

- **Install [*Xilinx software*](software)**
- **Verify** that following **environmental** variables have been setup for your system. Please modify the paths according to your system installation directories.

	Xilinx Vivado suite:

		PATH "C:\Xilinx\Vivado\2014.4\bin"
		PATH "C:\Xilinx\Vivado_HLS\2014.4\msys\bin"
		PATH "C:\Xilinx\Vivado_HLS\2014.4\bin"
		PATH "C:\Xilinx\SDK\2014.4\bin"

- **Install protoip application:**
	1. Open Matlab GUI
	2. Create a directory where protoip Matlab interface will be installed to
	4. Install **protoip** application

			urlwrite('https://raw.githubusercontent.com/asuardi/protoip/master/protoip_matlab_interface/protoip_matlab_installer.m', 'protoip_matlab_installer.m');
			protoip_matlab_installer

- **Update protoip application:**
	1. Open Matlab GUI
	2. Move to the directory where protoip Matlab interface has been installed
	4. Update **protoip** application

			urlwrite('https://raw.githubusercontent.com/asuardi/protoip/master/protoip_matlab_interface/protoip_matlab_installer.m', 'protoip_matlab_installer.m');
			protoip_matlab_installer

NOTE: it is recommended to check periodically if there is available a new protoip **release**.

----------
## Design goal:

Quickly prototyping **C-based algorithms** in FPGA hardware (Xilinx Zynq™) using Matlab software.

----------
## Design steps:

1. [Pick up and configure a customizable design template](#step_1)
2. [Code the algorithm using C language](#step_2)
3. [Verify the algorithm behaviour through a C/RTL simulation](#step_3)
4. [Build the prototype and test the algorithm with an Hardware in the loop experimental setup](#step_4)


<a name="step_1"></a>
### 1. Customize design template

The user can select a [project template](Design_templates) among the ones available and customize it using the `make_template` function.  

<a name="step_2"></a>
### 2. Algorithm coding

Users can code their algorithm editing the *ip\_design/src/foo\_user.cpp* file using C/C++ language.  

The header file *ip\_design/src/foo\_user\_data.h* (**do NOT edit the foo\_data.h**)  contains constants definition and typedef that can be used by `foo_user.cpp`. For every inputs and outputs the following constants and typedef are defined:

| Constant/Typedef name        | Description           | 
| ------------- |-------------| 
| `FLOAT_FIX_xxx_IN ` | Define input vector named *xxx* type: 1 if fixed-point, 0 is floating-point |
| `FLOAT_FIX_yyy_OUT ` | Define output vector named *yyy* type: 1 if fixed-point, 0 is floating-point |
| `xxx_IN_INTEGERLENGTH ` | Define input vector named *xxx* integer length in bits. Its is valid only if fixed-point is used.|
| `yyy_OUT_INTEGERLENGTH ` | Define output vector named *yyy* integer length in bits. Its is valid only if fixed-point is used.|
| `xxx_IN_FRACTIONLENGTH ` | Define input vector named *xxx* fraction length in bits. Its is valid only if fixed-point is used.|
| `yyy_OUT_FRACTIONLENGTH ` | Define output vector named *yyy* fraction length in bits. Its is valid only if fixed-point is used.|
| `xxx_IN_LENGTH ` | Define input vector named *xxx* number of elements.|
| `yyy_OUT_LENGTH ` | Define output vector named *yyy* number of elements.|
| `data_t_xxx_in ` | Define input vector named *xxx* data type. It can be fixed-point of floating point.|
| `data_t_yyy_out ` | Define output vector named *yyy* data type. It can be fixed-point of floating point.|


  
`foo_user` function declaration (**do NOT edit**):


	void foo_user(  data_t_xxx_in xxx_in_int[xxx_IN_LENGTH],
					data_t_yyy_out yyy_out_int[yyy_OUT_LENGTH])


where `xxx_in_int` and `yyy_out_int` are respectively the input and output vector.

The users can edit their algorithm. As algorithm it is intended a mathematical or logical function that:

1.  receives input data, namely in the form of vectors.
2.  performs computation using the input data.
3.  returns the results data, namely in the form of vectors.

<br>
<br>
<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.003.jpg" />
</div>
<br>
<br>

From a programming point of view, the algorithm code (*ip\_design/src/foo\_user.cpp*) is a sub function called by a top layer function, named `foo` (*ip\_design/src/foo.cpp*).  
The `foo` function, which is **recommend to not edit**,  handles: 

* data transfer between the FPGA external shared DDR memory are stored in the DDR memory starting from the base address `mem_base_address`) and the algorithm code via an AXI-master interface.
* configuration data exchange with an embedded CPU into the FPGA via an AXI-slave interface.

##### Circuit architecture REMARKS

The proposed architecture:

* guarantees a high data bandwidth between user algorithm and shared DDR memory.
* unloads the CPU from transferring data directly to/from the user algorithm (very low bandwidth available) and makes the CPU free to execute any other software functions.
* is the base line circuit architecture for building an heterogeneous system where the user algorithm is split between CPU and IP.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.006.jpg" width="600px" />
</div>  



<a name="step_3"></a>
### 3. C/RTL simulation


**protoip** allows the users to verify the numerical and behavioural correctness of their coded algorithm abstracting many low level FPGA verification details directly form Matlab.

To test the algorithm with the Hardware In the Loop (HIL) experimental setup, call the function 
`ip_design_test`.

*Examples:*

 `ip_design_test('project_name','my_project0','num_test',1,'type_test','c')`

  `ip_design_test('project_name','my_project0','num_test',1,'type_test','c','input','x1:2:fix:4:6','output','y0:3:fix:2:4','fclk',150,'FPGA_name','xc7z020clg484-1')`

The users can take full control (send input data, run and read the results) of the algorithm using the Matlab function `FPGAclientMATLAB`:

	[output_FPGA, FPGA_time] = FPGAclientMATLAB(data_to_send,Packet_type,packet_internal_ID,packet_output_size)

where:

| Variable        | Description           | 
| ------------- |-------------| 
| `Packet_type` | defines the packet type. It supports:|
| |*  `Packet_type=1` IP reset|
| |*  `Packet_type=2` IP start computation|
| |*  `Packet_type=3` Send input vector to the IP|
| |*  `Packet_type=4` Receive output vector form the IP |
| `data_to_send` | is the user algorithm input data vector|
| `packet_internal_ID` | is the input and output vector unique identifier. As example, let suppose the input vectors are "x0" "x1", thus `packet_internal_ID=0` for vector "x0" and `packet_internal_ID=1` for vector "x1". On the other hand, if the output vector is "y0", the associated identifier is  `packet_internal_ID=0`.|
| `packet_output_size` | identify the number of data to receive form the IP. It is the size of the output vector.|
| `output_data` | is the returned algorithm output data vector|
| `FPGA_time` | is the returned time taken to simulate the algorithm|


**NOTE 1:** to use the above function all the parameter has to be passed.

**NOTE 2: do not modify the vector unique identifier assigned to the input and output vectors.** Please refer to *doc\project\_name\ip_configuration_parameter.txt* file for using `packet_internal_ID`. 


**Editing** the Matlab file *test_HIL.m*, the users can:

-  Generate stimuli for their algorithm
-  Send stimuli to the algorithm that will be simulated calling the `FPGAclientMATLAB` function.
  
	This step has to be repeated for each input vector to be sent to the IP

	Configuration:
	* `packet_type=3`
	* `data_to_send` is input vector data 
	* `packet_internal_ID` is the input vector unique identifier
	* remaining parameters can have any values

	The input vector is written to a virtual memoty in a specific location. Please refer to *doc\project_name\ip_configuration_parameters.txt* for details on how the vectors are stored in the DDR memory.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/matlab_flow_sim_001.jpg" width="600px" />
	</div>

-  Start the algorithm C/RTL simulation calling the `FPGAclientMATLAB` function.

	Configuration:
	* `packet_type=2`
	* remaining parameters can have any values.


	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/matlab_flow_sim_003.jpg" width="600px" />
	</div>

	Two types of simulation are supported:

	##### c-simulation
	
	**protoip** calls Vivado HLS software automatically to build a bit accurate c-model of the user algorithm. Therefore running a c-simulation is possible to verify correctness of the coded algorithm form a numeric point of view.
	
	To run a c-simulation call the function `ip_design_test` with `type_test` parameters set to `c`.  
	
	*Example:*
	
	 `ip_design_test('project_name','my_project0','num_test',1,'type_test','c')`
	
	
	
	##### RTL-simulation
	
	**protoip** calls Vivado HLS software automatically to build an RTL circuit representing the user algorithm. Therefore running a RTL-simulaiton is possible to verify correctness of the coded algorithm form both a numeric and digital signals point of view.
	
	To run a RTL-simulation call the function `ip_design_test` with `type_test` parameters set to `xsim`. 
	
	**NOTE:** RTL-simulation can take very long time depending on the complexity of the coded algorithm
	
	
	*Example:*
	
	 `ip_design_test('project_name','my_project0','num_test',1,'type_test','xsim')`

- Read the simulation results the measured execution time calling the `FPGAclientMATLAB` function. The results are stored in *ip\_design/test/results/project\_name/fpga\_yyy\_out\_log.dat*. Where *yyy* is the output vector name.

	This step has to be repeated for each output vector received from the IP	

	Configuration:
	* `packet_type=4`
	* `packet_internal_ID` is the output vector unique identifier
	* `packet_output_size` is the number of data for current output vector
	* remaining parameters can have any values

	The output vector is read by the Matlab application from a specific location of the virtula memory. Please refer to *doc\project_name\ip_configuration_parameters.txt* for details on how the vectors are stored in the virtual memory.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/matlab_flow_sim_002.jpg" width="600px" />
	</div>


- A Matlab-based golden model of the algorithm *foo_user.m* can be run on the host system usign floating-point double precision in order to compare the FPGA outputs. The golden model results are stored in *ip\_design/test/results/project\_name/matlab\_yyy\_out\_log.dat*. Where *yyy* is the output vector name.




**protoip** provides also a graphical (Eclipse-based) debug interface that can be use to debug the algorithm C/C++ code by the user. Calling the function `ip_design_test_debug('project_name','my_project0','type_test','c')`, **protoip** opens the  Vivado HLS GUI.






<a name="step_4"></a>
### 4. Build the prototype and test the algorithm with an Hardware in the loop experimental setup

When the test phase based on c/RTL simulation has been completed, the users can build the prototype and test the algorithm with an Hardware in the loop experimental setup. To do that, the following procedure must followed:

1. [Build the circuit (IP) representing the algorithm](#phase_41)
2. [Build the Hardware In the Loop (HIL) experimental setup (prototyping setup)](#phase_42)
3. [Power up the prototype](#phase_43)
4. [Test the algorithm with the Hardware In the Loop (HIL) experimental setup](#phase_44)

<a name="phase_41"></a>
##### 4.1 Build the circuit (IP) representing the algorithm

To build the circuit representing the algorithm, **protoip** converts the C/C++ code into an RTL circuit description using Vivado HLS software tool.  
**protoip** also package the `foo` function, thus the user algorithm into a **Xilinx IP** with a standard bus interface (AXI). This means that the generate IP can be easily integrate into more complex FPGA-based systems.

To build the circuit, call the function `ip_design_build`.

*Examples:*

`ip_design_build('project_name','my_project0')`

`ip_design_build('project_name','my_project0','input,'x1:2:fix:4:6','output','y0:3:fix:2:4','fclk',150,'FPGA_name','xc7z020clg484-1')`

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.009.jpg" width="600px" />
</div>

**protoip** provides also a graphical (Eclipse-based) debug interface that can be use to add circuit implementation directives in order to to optimize the built circuit performance (as example reduce the delay and FPGA resources). Calling the function `ip_design_build_debug` (`ip_design_build_debug('project_name','my_project0')`), **protoip** opens the Vivado HLS GUI. The use of this directives is out of the scope of this user guide. Please refer to [Vivado HLS](http://www.xilinx.com/support/documentation/sw_manuals/xilinx2014_1/ug902-vivado-high-level-synthesis.pdf) documentation for details.











<a name="phase_42"></a>
##### 4.2 Build the Hardware In the Loop (HIL) experimental setup (prototyping setup)

Once the IP has been built, the users can build an Hardware In the Loop (HIL) experimental setup to be used to test the algorithm running on an evaluation board.

As shown in Figure, 

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.011.jpg" width="600px" />
</div>

the prototyping setup is composed of two main parts:

* an FPGA on which is running a microprocessor (ARM based) and the user algorithm tested and built during phases 3,4,5. It should be noticed that the user algorithm, even if it is coded using C/C++ language, is not running on the microprocessor, but is an ad-hoc physical circuit mapped into the FPGA logic.
* a host system is a Matlab based application which allow the users to generate the stimulus data and to analyse the FPGA processed data.

The host system and the FPGA communicate via Ethernet interface by means of UDP/IP or TCP/IP packets. On the FPGA side, the microprocessor runs a *baremetal* software application (the application same code can be integrated with an OS based application). It is a lwIP UDP/IP or TCP/IP server that bridges the communication between the physical Ethernet interface, the DDR memory and the designed IP. On the other hand, the host runs a UDP/IP or TCP/IP client accessible from Matlab. 
 
To build the Hardware In the Loop (HIL) experimental setup, call the function `ip_prototype_build`.

*Examples:*

 `ip_prototype_build('project_name','my_project0','board_name','zedboard')`

**NOTE: this phase can take several minutes depending on the complexity of the algorithm**

**protoip** provides also a graphical debug interface that can be use to debug the FPGA circuit. Calling the function `ip_prototype_build_debug` (`ip_prototype_build_debug('project_name','my_project0','board_name','zedboard')`), **protoip** opens the Vivado GUI.







<a name="phase_43"></a>
##### 4.3 Power up the prototype

After the prototype has been built, to power up the prototype the following procedure has to be completed:

1. Connect the Evaluation Board to the host system and power it on. Please refer to the Evaluation Board vendor's user guides for the setup procedure:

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
	<img src="https://github.com/asuardi/protoip/wiki/figures/client_config.jpg" width="600px" />
	</div>


2. Build and start the software application (Ethernet server) running on the ARM microprocessor embedded inside the FPGA by calling the function `ip_prototype_load`. This function:
	-  Creates and compile the Ethernet server using Xilinx SDK software
	-  Downloads the FPGA configuration file, named *bitstream*, as well the software application running on the ARM microprocessor using Xilinx xmd software 
	-  Starts the Ethernet server on the ARM microprocessor. If a serial terminal with the following settings (baud Rate to 115200, parity to None and data Bits to 8) is opened, the following messages will be shown on the console if UDP/IP server configuration has been selected.
	
	<br><br>
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/console.jpg" width="600px" />
	</div>
	<br><br>

3. The FPGA is now configured correctly and the algorithm can be tested with Hardware In the Loop (HIL) experimental setup. 


To Power up the prototype, call the function `ip_prototype_load`.

*Examples:*

 `ip_prototype_load('project_name','my_project0','board_name','zedboard','type_eth','udp')`


**protoip** provides also a graphical debug interface (Eclipse-based) that can be use to debug the Ethernet server. Calling the function `ip_prototype_build_debug` (`ip_prototype_load('project_name','my_project0','board_name','zedboard')`), **protoip** opens the Xilinx SDK software.








<a name="phase_44"></a>
##### 4.4 Test the algorithm with the Hardware In the Loop (HIL) experimental setup

Once the FPGA has been correctly configured, the users can run a test using the HIL experimental setup.
The users can take full control (send input data and read the results) of the algorithm from an host system using the function (*FPGAclient*) provided by the provided the FPGA client API (*FPGAclientAP.h*).

To test the algorithm with the Hardware In the Loop (HIL) experimental setup, call the function 
`ip_prototype_test`.

*Example:*

 `ip_prototype_test('project_name','my_project0','board_name','zedboard','num_test',1)`


The users can take full control (send input data, run and read the results) of the algorithm using the Matlab function `FPGAclientMATLAB`:

	[output_FPGA, FPGA_time] = FPGAclientMATLAB(data_to_send,Packet_type,packet_internal_ID,packet_output_size)

where:

| Variable        | Description           | 
| ------------- |-------------| 
| `Packet_type` | defines the packet type. It supports:|
| |*  `Packet_type=1` IP reset|
| |*  `Packet_type=2` IP start computation|
| |*  `Packet_type=3` Send input vector to the IP|
| |*  `Packet_type=4` Receive output vector form the IP |
| `data_to_send` | is the user algorithm input data vector|
| `packet_internal_ID` | is the input and output vector unique identifier. As example, let suppose the input vectors are "x0" "x1", thus `packet_internal_ID=0` for vector "x0" and `packet_internal_ID=1` for vector "x1". On the other hand, if the output vector is "y0", the associated identifier is  `packet_internal_ID=0`.|
| `packet_output_size` | identify the number of data to receive form the IP. It is the size of the output vector.|
| `output_data` | is the returned algorithm output data vector|
| `FPGA_time` | is the returned time taken to simulate the algorithm|


**NOTE 1:** to use the above function all the parameter has to be passed.

**NOTE 2: do not modify the vector unique identifier assigned to the input and output vectors.** Please refer to *doc\project\_name\ip_configuration_parameter.txt* file for using `packet_internal_ID`. 
 

**Editing** the Matlab file *test_HIL.m*, the users can:

-  Generate stimuli for their algorithm
-  Reset the algorithm on the FPGA calling the `FPGAclientMATLAB` function.
   
	Configuration:
	* `packet_type=1`
	* remaining parameters can have any values
	
	The algortihm variables are reset to their initial values.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.013.jpg" width="600px" />
	</div>

-  Send stimuli to the algorithm running on the FPGA calling the `FPGAclientMATLAB` function.
  
	This step has to be repeated for each input vector to be sent to the IP

	Configuration:
	* `packet_type=3`
	* `data_to_send` is input vector data 
	* `packet_internal_ID` is the input vector unique identifier
	* remaining parameters can have any values

	The input vector is written to the DDR memory to a specific location. Please refer to *ip\_prototype\doc\readme.txt* for details on how the vectors are stored in the DDR memory.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.012.jpg" width="600px" />
	</div>

-  Start the algorithm computation calling the `FPGAclientMATLAB` function.

	Configuration:
	* `packet_type=2`
	* remaining parameters can have any values.

	The microprocessor on the FPGA send configuration settings to the IP (location of the input and output vectors in the DDR memory) and kick off the algorithm execution.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.013.jpg" width="600px" />
	</div>

	Once the microprocessor on the FPGA has started the IP, the IP:

	1. fetches the input data vectors from the DDR memory 
	2. performs the computations
	3. write the results (output vectors)  to the DDR memory
	4. informs the microprocessor that it has finished  


	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.014.jpg" width="600px" />
	</div>

- Receive the output vector form the FPGA and the measured execution time calling the `FPGAclientMATLAB` function. The results are stored in *ip\_prototype/test/results/project\_name/fpga\_yyy\_out\_log.dat*. Where *yyy* is the output vector name.

	This step has to be repeated for each output vector received from the IP	

	Configuration:
	* `packet_type=4`
	* `packet_internal_ID` is the output vector unique identifier
	* `packet_output_size` is the number of data for current output vector
	* remaining parameters can have any values

	The output vector is read by the Matlab application from a specific location in the DDR memory. Please refer to *ip\_prototype\doc\readme.txt* for details on how the vectors are stored in the DDR memory.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.015.jpg" width="600px" />
	</div>


- A Matlab-based golden model of the algorithm *foo_user.m* can be run on the host system usign floating-point double precision in order to compare the FPGA outputs. The golden model results are stored in *ip\_prototype/test/results/project\_name/matlab\_yyy\_out\_log.dat*. Where *yyy* is the output vector name.





