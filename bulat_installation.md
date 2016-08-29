# Installation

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


In order to use **Protoip** via Matlab interface dedicated toolobox should be installed:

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

