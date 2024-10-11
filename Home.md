
# Introduction
This page describes how to run RTL2GDS flow using open lane tool flow.
The first step is generating a netlist file for the given design. The example designs are already provided with the work shop. In the following sections the steps to generate GDS2 file for picorv32a processor design.

# Tool Setup

In this section how to set the tool and necessary files needed to run the open lane flow. The tool is already installed using oracle virtualBox and installation is out of scope for this document.

## Opening tool procedure 
1. Type docker command in the openlane directory.
1. run the flow.tcl using interactive mode
1. set the required package 
1. Prepare the design with necessary tool options which is specified as config.tcl for each design under designs folder.

All the commands are shown in this snippet.

<img width="836" alt="snippet_1" src="https://github.com/user-attachments/assets/b91d5c0f-bf81-4f19-ab6f-076b5ec2c76c">

Run run_synthesis to get the RTL letlist.

<img width="908" alt="snippet_2" src="https://github.com/user-attachments/assets/30e049dc-3664-46a7-8273-2aada255f5c6">


Th flop count ratio from the report is shown in below

 
<img width="218" alt="image" src="https://github.com/user-attachments/assets/f0facef7-fddd-429f-9821-8cd1d61f5393">

The ratio is 1613/14876 and it is 0.108




 
