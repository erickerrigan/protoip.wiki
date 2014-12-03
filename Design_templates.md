#Design templates 


**protoip** provides templates and scripts to support the users' design.

Here below there is a list of the available templates. We are committed to provide new ones, but also users are welcome to contribute.

- [Programmable Logic (PL) based template](#template_PL)


<a name="template_PL"></a>
----------
### Algorithm targeting FPGA programmable logic (PL):

This template targets users who would like to implement an algorithm using the FPGA programmable logic (PL). Using PL, the algorithm will be mapped to an "ah-hoc" electronic circuit, therefore custom data representation, parallelism, pipeline can be exploited to speed up the algorithm execution time compared to an analogous implementation using CPUs based systems.

As algorithm, it is intended to be a mathematical or logical function that:

1.  receives input data in the form of **vectors or scalars (NO matrices)**
2.  performs computation
3.  returns the results data in the form of **vectors or scalars (NO matrices)**

<br>
<br>
<div style="text-align:center" markdown="1">
<img src="https://github.com/asuardi/protoip/wiki/figures/UG001.003.jpg" />
</div>
<br>
<br>


**NOTE:** data in matrix format are supported only within the user function !  

To use this template:

**Xilinx Vivado design flow**

*Example 1:*

Algorithm with 2 inputs vectors:
 
- x0[10] is fixed-point (integer length 4 and fraction length 2)
- x1[2] is fixed-point (integer length 6 and fraction length 2)
  
and 1 output vector: 

- y0[3] fixed point (integer length 3 and fraction length 2)
  
`make_template -type PL -project_name my_project0 -input x0:1:fix:4:2 -input x1:2:fix:6:4 -output y0:3:fix:3:2`
  
*Example 2:*

Algorithm with 2 inputs vectors: 

- x0[1] floating point
- x1[2] floating point
  
and 1 output vector:
 
- y0[4] floating point
  
`make_template -type PL -project_name my_project0 -input x0:1:float -input x1:2:float -output y0:4:float`

**Matlab design flow**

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