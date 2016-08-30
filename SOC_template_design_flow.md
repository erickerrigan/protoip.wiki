##### Matlab design flow example design

1.  [Install](matlab_flow) **protoip** application
2.  Open Matlab
3.  Create and move to the WORKING DIRECTORY (i.e. C:\test)  
4. `make_template('type','SOC','project_name','my_project0','input','x0:3:fix:10:10','input','x1:1:fix:9:9','output','y0:2:fix:5:5','soc_input','a:8','soc_output','b:28')` 
5.   edit `ip_design/src/foo_user.cpp` file according to your algorithm or skip this step to build the template project 
6.   `ip_design_test('project_name','my_project0','type_test','c','num_test',1)` (NOTE: not mandatory command) 
7.   `ip_design_test('project_name','my_project0','type_test','xsim','num_test',1)` (NOTE: not mandatory command) 
8. `ip_design_build('project_name','my_project0')` 
9. `ip_prototype_build('project_name','my_project0','board_name','zedboard')`
10. [Configure interfaces.](bulat_configuring_interfaces.md)
11. `ip_prototype_load('project_name','my_project0','board_name','zedboard','type_eth','udp')`
12. The following messages will be shown on the serial terminal if opened (UDP/IP server configuration is selected by default)
	<br><br>
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/console.jpg" width="600px" />
	</div>
	<br><br>
13. `ip_prototype_test('project_name','my_project0','board_name','zedboard','num_test',10)`
14. IP prototype test results will be logged into [WORKING DIRECTORY]/ip\_prototype/test/results/my\_project0 folder.
15. edit `soc_prototype/src/soc_user.c` file according to your algorithm
16. `soc_prototype_load('project_name','my_project0','board_name','zedboard','type_eth','udp')`
17. `soc_prototype_test('project_name','my_project0','board_name','zedboard','num_test',1)`
18. SoC test results will be logged into [WORKING DIRECTORY]/soc\_prototype/test/results/my\_project0 folder.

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
13.   [Configure interfaces.](bulat_configuring_interfaces.md)
14.   `icl::protoip::ip_prototype_load -project_name my_project0 -board_name zedboard -type_eth udp`
15.   The following messages will be shown on the serial terminal if opened (UDP/IP server configuration is selected by default)
	<br><br>
	<div style="text-align:center" markdown="1">
	<img src="https://github.com/asuardi/protoip/wiki/figures/console.jpg" width="600px" />
	</div>
	<br><br>
16.   `icl::protoip::ip_prototype_test -project_name my_project0 -board_name zedboard -num_test 10`
17.   IP prototype test results will be logged into [WORKING DIRECTORY]/ip\_prototype/test/results/my\_project0 folder.
18. edit `soc_prototype/src/soc_user.c` file according to your algorithm
19. `icl::protoip::soc_prototype_load -project_name my_project0 -board_name zedboard`
20. `icl::protoip::soc_prototype_test -project_name my_project0 -board_name zedboard -num_test 1`
21. SoC test results will be logged into [WORKING DIRECTORY]/soc\_prototype/test/results/my\_project0 folder.



