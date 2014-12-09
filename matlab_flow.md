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

	
	

NOTE: it is recommended to check periodically if there is available a new protoip **release**.

----------
## Design goal:



----------
## Design steps: