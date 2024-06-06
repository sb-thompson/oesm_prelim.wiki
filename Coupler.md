## Overview

In order for the *OSUVic ESM* and *PSUI ISM* to work together, a mechanism is needed to coordinate and exchange information between the two models. This is often called a coupler. For _OESM_, the coupler is a python script which directs the ESM and ISM runs and, through reading & writing netCDF files, allows the two models to exchange information. 

Here, the coupler is contained in a single python script, typically titled *run_name.py*. This script is called by a .q file (typically run_name.q), which calls the coupler script and provides the necessary user-inputted run parameters. 

The script has three main sections: model parameters and relevant paths, ESM and ISM functions, and running the coupled model. Below, I'll give an overview of each section, go into detail about the components of each sections, and lastly provide a timeline for how the coupled model operates on a single timestep.

## Model Parameters and Relevant Paths

The first section of the coupler sets up all the user inputted model parameters and defines the paths necessary for running OESM. When the .q file calls the coupler, it provides a series of inputs which the coupler parses into the user-inputted parameters required for OESM. An example call is:

`python atmC_UVicEvap.py 11 atmC_UVicEvap 13500 15500 1`

 


  