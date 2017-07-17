The difference between PL and SoC templates is explained [here](Design_templates)

##### Matlab design flow example design

1. [Install](installation) **protoip** application
2. Open Matlab
3. Create and move to the WORKING DIRECTORY (i.e. C:\test)  
4. Create Protoip project template: `make_template('type','PL','project_name','my_project0','input','x0:3:fix:10:10','input','x1:1:fix:9:9','output','y0:2:fix:5:5');` 
5. Edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project.
6. `make_rand_stimuli('project_name','my_project0');` Create random input data for the algorithm. This data will be used by `ip_design_test` command. Data will appear in `ip_design/test/stimuli/`. NOTE: not mandatory command.
7. `ip_design_test('project_name','my_project0','type_test','c');` Simulation results will appear in `ip_design/test/results/`. NOTE: not mandatory command 
8. Generate HDL code based on the code from `ip_design/src/foo_user.cpp` using Vivado HLS on the underlying level:  `ip_design_build('project_name','my_project0')` ;
10. Generate FPGA bitstream based on HDL code from the pervious step: `ip_prototype_build('project_name','my_project0','board_name','zedboard');`
11. Connect USB-Jtag cable and Ethernet cable. More details on [interface configuration.](bulat_configuring_interfaces)
12. Load bitstream to FPGA using Xilinx SDK:
	`ip_prototype_load('project_name','my_project0','board_name','zedboard','type_eth','udp')`
13. Run hardware-in-the-loop test: `ip_prototype_test('project_name','my_project0','board_name','zedboard','num_test',10)`; 
14. Test results will be logged into `ip\_prototype/test/results/`.

Details on the above functions can be found [here](functions)

##### Xilinx Vivado design flow example design (command line)

The same steps performed from Vivado command line interface.

1. [Install](installation) **protoip** application
2. Open command prompt (or terminal window)
3. Create and move to the WORKING DIRECTORY (i.e. C:\test)  
4. `vivado -mode tcl` 
5. `icl::protoip::make_template -type PL -project_name my_project0 -input x0:3:fix:10:6 -input x1:7:fix:10:6 -output y0:4:fix:10:6` 
6. Edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project.
7. `icl::protoip::make_rand_stimuli -project_name my_project0` Create random input data for the algorithm. This data will be used by `ip_design_test` command. Data will appear in `ip_design/test/stimuli/`. NOTE: not mandatory command.
8. `icl::protoip::ip_design_test -project_name my_project0 -type_test c` Simulation results will appear in `ip_design/test/results/`. NOTE: not mandatory command.
9. Generate HDL code based on the code from `ip_design/src/foo_user.cpp` using Vivado HLS on the underlying level:
	`icl::protoip::ip_design_build -project_name my_project0` 
10. Generate FPGA bitstream based on HDL code from the pervious step:
	`icl::protoip::ip_prototype_build -project_name my_project0 -board_name zedboard`
11.  Connect USB-Jtag cable and Ethernet cable. More details on [interface configuration.](bulat_configuring_interfaces)
12. Load bitstream to FPGA using Xilinx SDK:
	 `icl::protoip::ip_prototype_load -project_name my_project0 -board_name zedboard -type_eth udp` 
13. Run hardware-in-the-loop test:
	`icl::protoip::ip_prototype_test -project_name my_project0 -board_name zedboard -num_test 10` 
14. Test results will be logged into ip\_prototype/test/results/ folder.

Details on the above functions can be found [here](functions)
