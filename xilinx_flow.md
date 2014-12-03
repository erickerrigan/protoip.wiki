# Xilinx Vivado design flow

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
	1. Open Vivado GUI
	2. Open Tcl store panel


		<div style="text-align:center" markdown="1">
		<img src="https://github.com/asuardi/protoip/wiki/figures/Vivado_install_001.JPG" width="600px" />
		</div>


	3. Refresh the catalogue



		<div style="text-align:center" markdown="1">
		<img src="https://github.com/asuardi/protoip/wiki/figures/Vivado_install_002.JPG" width="600px" />
		</div>

	4. Install **protoip** application


		<div style="text-align:center" markdown="1">
		<img src="https://github.com/asuardi/protoip/wiki/figures/Vivado_install_003.JPG" width="600px" />
		</div>
<br>
		<div style="text-align:center" markdown="1">
		<img src="https://github.com/asuardi/protoip/wiki/figures/Vivado_install_004.JPG" width="600px" />
		</div>



	5. Close Tcl store panel



	or

	1.  Open command prompt (or terminal window)
	2.  Open Vivado: `vivado -mode tcl -nolog -nojournal` 
	3.  Refresh the catalogue: `tclapp:refresh_catalog`
	4.  Install **protoip** application: `tclapp::install icl::protoip`
	5.  Exit from Vivado: `exit`
	
	NOTE: it is recommended to check periodically if there is available a new protoip **release**.

----------
## Design goal:



----------
## Design steps:

1. [Pick up and configure a customizable design template](#step_1)
2. [Code the algorithm using C language](#step_2)
3. [Verify the algorithm behaviour through a C/RTL simulation](#step_3)
4. [Build the prototype and test the algorithm with an Hardware in the loop experimental setup](#step_4)


<a name="step_1"></a>
### 1. Customize design template

<a name="step_2"></a>
### 2. Algorithm coding

Users can code their algorithm editing the *IP\_design/src/foo\_user.cpp* file using C/C++ language.  An header file, *IP\_design/src/foo\_user\_data.h*, is used to declare the include libraries, the size `N=max_vector_length` of the input and output vectors, and the data type definitions.  
Please **do not edit the `foo_user` function declaration:**


	void foo_user(  data_t_* ...[*],
					data_t_* ...[*],
					data_t_* ...[*])

where `...` are the input and output vector names declared respectively in the `(input_vectors)` and `(output_vectors)` configuration parameters nad .

Algorithm is intended a mathematical or logical function that:

1.  receives input data `(input_vectors)`, namely in the form of vectors of all of the same size `(max_vector_length)`.
2.  performs computation using the input data.
3.  returns the results data `(output_vectors)`, namely in the form of vectors of all of the same size `(max_vector_length)`.

<br>
<br>
<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.003.jpg" />
</div>
<br>
<br>

From a programming point of view, the algorithm code (*IP\_design/src/foo\_user.cpp*) is a sub function called by a top layer function, named `foo` (*IP\_design/src/foo.cpp*).  
The `foo` function, which is **recommend to not edit**,  handles: 

* data transfer between the FPGA external shared DDR memory (the `(input_vectors)` and `(output_vectors)` are stored in the DDR memory starting form the base address `mem_base_address`) and the algorithm code via an AXI-master interface.
* configuration data exchange with an embedded CPU into the FPGA via an AXI-slave interface.

##### Circuit architecture REMARKS

The proposed architecture guarantee:

* guarantees a data high bandwidth between user algorithm and shared DDR memory.
* unloads the CPU from transferring data directly to/from the user algorithm (very low bandwidth available) and makes the CPU free to execute any other software functions.
* is the base line circuit architecture for building an heterogeneous system where the user algorithm is split between CPU and IP.https://github.com/asuardi/protoip/wiki/figures

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.006.jpg" width="600px" />
</div>  




<a name="step_3"></a>
### 3. C/RTL simulation


##### Design phase 4 parameters:

	project_name	
	float_fix
	bits_word_integer_length
	bits_word_fraction_length
	fclk
	FPGA_name
	num_simulation
	rtl_simulator
	MatlabPath

ICL SDK4FPGA framework allows the users to verify the numerical and behavioral correctness of  their coded algorithm abstracting many low level FPGA verification details. The users can generate stimulus for their algorithm and analyze the simulation results using Matlab software, respectively editing functions *ip\_design/src/write_stimulus.m* and *ip\_design/src/read\_results.m* files code.

Two types of simulation are supported:

##### c-simulation

Vivado HLS software automatically builds a bit accurate c-model of the user algorithm. Therefore running a c-simulaiton is possible to verify correctness of the coded algorithm form a numeric point of view.

To run a c-simulation: 
 
1. open Command Prompt Window (or Linux console)  
2. type: *vivado_hls -f ip\_design\_test\_csim.tcl*  
3. test results are logged into *ip\_design/test\_csim/results* folder

**NOTE:** all the simulation steps can be repeated automatically setting the `num_simulation` configuration parameter.

<div style="text-align:center" markdown="1">
<img src="figures/UG001.007.jpg" width="600px" />
</div>


##### RTL-simulation

Vivado HLS software automatically builds an RTL circuit representing the user algorithm. Therefore running a RTL-simulaiton is possible to verify correctness of the coded algorithm form both a numeric and digital signals point of view.

To run a RTL-simulation:  

1. open Command Prompt Window (or Linux console) 
2. type: *vivado_hls -f ip\_design\_test\_rtlsim.tcl*  
3. test results are logged into *ip\_design/test\_rtlsim/results* folder

**NOTE:** RTL-simulation can take very long time depending on the complexity of the coded algorithm



<a name="step_4"></a>
### 4. Build the prototype and test the algorithm with an Hardware in the loop experimental setup




	project_name	
	float_fix
	bits_word_integer_length
	bits_word_fraction_length
	fclk
	FPGA_name

**NOTE:** all these parameters **can not be changed** during the following design phases (steps 7,8)


When the test phase based on c/RTL simulation has been completed, the users have to build the circuit representing their mathematical algorithm, thus convert the C/C++ code into an RTL circuit description. Vivado HLS software is the tool involved in this design phase.  
It also package the `foo` function, thus the user algorithm into a **Xilinx IP** with a standard bus interface (AXI). This means that the generate IP can be easily integrate into more complex FPGA based systems.

**NOTE:** it is possible to optimize the built circuit performance (as example reduce the delay and FPGA resources) providing "ad-hoc" compiling directives to Vivado HLS software. The use of this directives is out of the scope of this user guide. Please refer to [Vivado HLS](http://www.xilinx.com/support/documentation/sw_manuals/xilinx2014_1/ug902-vivado-high-level-synthesis.pdf) documentation for details.

To build the IP design:  

1. open Command Prompt Window (or Linux console)
2. type: *vivado_hls -f ip\_design\_build.tcl*
3. Implementation report including algorithm execution time (expressed in clock cycles) and silicon resources is available *ip\_design/build/reports* folder
4. Built IP is available into the *ip\_design/build* folder




<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.009.jpg" width="600px" />
</div>



### 7. IP prototype: build

Once the IP has been built, the users can deploy it on a supported Evaluation Board and test it via an Hardware In the Loop (HIL) setup. Before to give a detail description of this design phase steps, the prototyping setup is presented.

<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.011.jpg" width="600px" />
</div>

The prototyping setup is composed of two main parts:

* an FPGA on which is running a microprocessor (ARM based) and the user algorithm tested and built during phases 3,4,5. It should be noticed that the user algorithm, even if it is coded using C/C++ language, is not running on the microprocessor, but is an ad hoc physical circuit mapped into the FPGA logic.
* a host system is a Matlab based application which allow the users to generate the stimulus data and to analyse the FPGA processed data.

The host system and the FPGA communicate via Ethernet interface by means of UDP/IP or TCP/IP packets. On the FPGA side, the microprocessor runs a *baremetal* software application (the application same code can be integrated with an OS based application). It is a lwIP UDP/IP or TCP/IP server that bridges the communication between the physical Ethernet interface, the DDR memory and the designed IP. On the other hand, the host runs a UDP/IP or TCP/IP client accessible from Matlab. 
 

##### Design phase 6 parameters:

	board_name
	tcp_udp
	mem_base_address

 

To build the prototyping setup, the FPGA configuration file, named *bitstream*, as well the software application running on the microprocessor have to be built: 

1. open Command Prompt Window (or Linux console)
2. type: *vivado -mode tcl -source ip\_prototype\_build.tcl*  to build the FPGA configuration file
**NOTE: this phase can take several minutes depending on the complexity of the algorithm**
3. Implementation reports including algorithm execution time (expressed in clock cycles), silicon resources and power consumption estimation are available *ip\_prototype/build/reports* folder
4. When Vivado Design Suite software has completed the building process, the software application running on the microprocessor has to be built as well. However, building the latter application requires a few manual steps. **At the moment is not available any scripts that automates them. It would be nice to have one.** Please refer to [SDK4FPGA_UG002](SDK4FPGA_UG002) for a detailed description.


---

### 8. IP prototype: test HIL

Once the FPGA has been correctly configured, the users can run HIL tests.
They can take full control of the designed IP directly from Matlab via a function, named `FPGAclientMATLAB`, provided within ICL SDK4FPGA framework. The source code of this function is available in *ip\_prototype/src/FPGAclientMATLAB.c* file.

##### `FPGAclientMATLAB` function declaration

	FPGAclientMATLAB(data_to_send,packet_type,packet_internal_ID,packet_output_size);

where:

* `packet_type` defines the packet type. It supports:
	*  `packet_type=1` IP reset
	*  `packet_type=2` IP start computation
	*  `packet_type=3` Send input vector to the IP
	*  `packet_type=4` Receive output vector form the IP
* `data_to_send` is the user algorithm input data vector
* `packet_internal_ID`is the input and output vector unique identifier. As example, let suppose the input vectors are "x0" "x1", thus `packet_internal_ID=0` for vector "x0" and `packet_internal_ID=1` for vector "x1". On the other hand, if the output vector is "y0", the associated identifier is  `packet_internal_ID=0`.
* `packet_output_size` identify the number of data to receive form the IP. It is the size of the output vector.

**NOTE 1:** to use the above function all the parameter has to be passed.

**NOTE 2: do not modify the vector unique identifier assigned to the input and output vectors.** Please refer to *ip\_prototype\doc\readme.txt* file for using `packet_internal_ID`. 

##### `FPGAclientMATLAB` function use

To control the designed IP, `FPGAclientMATLAB` has to be called with the following order: 

1. **IP reset**
	* `packet_type=1`
	* remaining parameters can have any values
	
	The IP variables are reset to their initial values.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.013.jpg" width="600px" />
	</div>


2. **Send input vectors to the IP**

	This step has to be repeated for each input vector to be sent to the IP

	* `packet_type=3`
	* `data_to_send` is input vector data 
	* `packet_internal_ID` is the input vector unique identifier
	* remaining parameters can have any values

	The input vector is written to the DDR memory to a specific location. Please refer to *ip\_prototype\doc\readme.txt* for details on how the vectors are stored in the DDR memory.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.012.jpg" width="600px" />
	</div>


3. **IP start computation**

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

4. **Receive output vector form the IP**

	This step has to be repeated for each output vector to be sent to the IP

	* `packet_type=4`
	* `packet_internal_ID` is the output vector unique identifier
	* `packet_output_size` is the number of data for current output vector
	* remaining parameters can have any values

	The output vector is read by the Matlab application from a specific location in the DDR memory. Please refer to *ip\_prototype\doc\readme.txt* for details on how the vectors are stored in the DDR memory.

	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.015.jpg" width="600px" />
	</div>



##### Run HIL test

An example Matlab application about the use of the function is available with the Matlab script *ip\_prototype/src/HIL\_test.m*.

To run the HIL test the following steps have to be done: 

1. Run Matlab
2. Set the working directory *ip\_prototype/src* 
3. Compile the `FPGAclientMATLAB` function. Type: *mex FPGAclientMATLAB.c* Note that a C/C++ compiler has to be installed.
4. Run *ip\_prototype/src/HIL\_test.m* script.
5. Test results are logged into *ip\_prototype/test\_HIL/results* folder

**NOTE:** all the simulation steps can be repeated automatically editing the `num_simulation` variable declared in ip\_prototype/src/HIL\_test.m* Matlab script.




