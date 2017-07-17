The difference between PL and SoC templates is explained [here](Design_templates)

##### Matlab design flow example design

1.  [Install](installation) **protoip** application
2.  Open Matlab
3.  Create and move to the WORKING DIRECTORY (i.e. C:\test)  
4. Create Protoip project template: `make_template('type','SOC','project_name','my_project0','input','x0:3:fix:10:10','input','x1:1:fix:9:9','output','y0:2:fix:5:5','soc_input','a:8','soc_output','b:28')` 
5. Edit `ip_design/src/foo_user.cpp` file according to your algorithm's FPGA part or skip this step to build the template project.
6. `make_rand_stimuli('project_name','my_project0');` Create random input data for the algorithm. This data will be used by `ip_design_test` command. Data will appear in `ip_design/test/stimuli/`. NOTE: not mandatory command.
7.   `ip_design_test('project_name','my_project0','type_test','c')` Simulation results will appear in `ip_design/test/results/`. NOTE: not mandatory command 
8. Generate HDL code based on the code from `ip_design/src/foo_user.cpp` using Vivado HLS on the underlying level:`ip_design_build('project_name','my_project0')` 
9. Generate FPGA bitstream based on HDL code from the pervious step: `ip_prototype_build('project_name','my_project0','board_name','zedboard')`
10. Connect USB-Jtag cable and Ethernet cable. More details on [interface configuration.](bulat_configuring_interfaces)
11. Edit `soc_prototype/src/soc_user.c` according to your algorithm's CPU part or skip this step to build the template project.
12. Load bitstream to FPGA and software code to CPU using Xilinx SDK: 
   `soc_prototype_load('project_name','my_project0','board_name','zedboard','type_eth','udp')`
13. Run hardware-in-the-loop test: `soc_prototype_test('project_name','my_project0','board_name','zedboard','num_test',10)`
14. SoC test results will be logged into [WORKING DIRECTORY]/soc\_prototype/test/results/my\_project0 folder.

##### Xilinx Vivado design flow example design (command line)

1.  [Install](installation) **protoip** application
2.  open command prompt (or terminal window)
2.  create and move to the WORKING DIRECTORY (i.e. C:\test)
3.  `vivado -mode tcl`
5.   Create Protoip project template: `icl::protoip::make_template -type PL -project_name my_project0 -input x0:3:fix:10:6 -input x1:7:fix:10:6 -output y0:4:fix:10:6`
6.   edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project
7.    `icl::protoip::make_rand_stimuli -project_name my_project0`Create random input data for the algorithm. This data will be used by `ip_design_test` command. Data will appear in `ip_design/test/stimuli/`. NOTE: not mandatory command.
7.   `icl::protoip::ip_design_test -project_name my_project0 -type_test c` Simulation results will appear in `ip_design/test/results/`. NOTE: not mandatory command 
10.   Generate HDL code based on the code from `ip_design/src/foo_user.cpp` using Vivado HLS on the underlying level: `icl::protoip::ip_design_build -project_name my_project0`
12.   Generate FPGA bitstream based on HDL code from the pervious step: `icl::protoip::ip_prototype_build -project_name my_project0 -board_name zedboard`
13.    Connect USB-Jtag cable and Ethernet cable. More details on [interface configuration.](bulat_configuring_interfaces)
18. Edit `soc_prototype/src/soc_user.c` according to your algorithm's CPU part or skip this step to build the template project.
19. Load bitstream to FPGA and software code to CPU using Xilinx SDK: `icl::protoip::soc_prototype_load -project_name my_project0 -board_name zedboard`
20. Run hardware-in-the-loop test:
	`icl::protoip::soc_prototype_test -project_name my_project0 -board_name zedboard -num_test 1`
21. SoC test results will be logged into `soc\_prototype/test/results/my\_project0 folder`.



