## Overview

In order for the *OSUVic ESM* and *PSUI ISM* to work together, a mechanism is needed to coordinate and exchange information between the two models. This is often called a coupler. For _OESM_, the coupler is a python script which directs the ESM and ISM runs and, through reading & writing netCDF files, allows the two models to exchange information. 

Here, the coupler is contained in a single python script, typically titled *MODEL_RUN_NAME.py*. This script is called by a .q file (typically run_name.q), which calls the coupler script and provides the necessary user-inputted run parameters. 

The script has three main sections: model parameters and relevant paths, ESM and ISM functions, and running the coupled model. Below, I'll give an overview of each section, go into detail about the components of each sections, and lastly provide a timeline for how the coupled model operates on a single timestep.

## Model Parameters and Relevant Paths

The first section of the coupler sets up all the user inputted model parameters and defines the paths necessary for running OESM. When the .q file calls the coupler, it provides a series of inputs which the coupler parses into the user-inputted parameters required for OESM. An example call is:

```py
python atmC_UVicEvap.py 11 atmC_UVicEvap 13500 15500 1
```

 This line contains a series of inputs:

* `atmC_UVicEvap.py`: This is the name of the coupler python script - this is what actually kicks the model run into gear. You will change this depending on the name of your coupler script, which typically aligns with the name of the model run.

* `atmC_UVicEvap`: This is the name of your run, typically found at the end of your model folder name (ex: `uvic-pim_XX_MODEL-RUN-NAME`). The coupler will use this to locate the appropriate model run folder.

* `11`: This is a series of inputs which turn on/off specific coupled model functions. The first digit tells the model whether ice sheet topography in the ISM can change (`1`) or not (`0`). The second digit indicates whether freshwater flux from the Antarctic ice sheet in is off (`0`), from the ISM (`1`), or set at a control value (`2`). This is also used to locate the appropriate model folder, so it's important your model folder name aligns with this input.

* `13500 15500`: This is the start/end dates of the run. The first number is the model year the run starts at, which should correspond with the model year from the restart files. The second number is the model year the run should end on.

* `1`: This indicates if the model runs is restart (`1`) or not (`0`)

The early sections of the model parse these inputs into variables, which are then used in the coupler to direct the appropriate model behavior. 

The second section of the coupler is a series of functions. Mostly, these are used to exchange information between the ISM and the ESM by transcribing information between files used by the ISM and ESM to determine things like climate information and ice sheet behavior. 

The following section lists each function, with an overview of what each one does and which files are read/written by each function.

## Functions

The following section reviews the major functions defined and used in the coupler, including details on which files are read/written by each function and the basic calculations done on climate/ice model data.


```py
update_climfile(year, trans_icedata=True)
```

This function transcribes climate parameters from the OSUVic model to the ISM by reading (?annually averaged?) output from the *tavg.DATE.nc*  file written by OSUVic and writing it to the *climfile* read by the ISM. From the *tavg.DATE.nc* file, the coupler reads in the following variables:

* latitude & longitude - `lat1` & `lat2` - coordinates for OSUVic
* A_sat - `sat` - surface air temperature
* F_precip - `pre` - precipitation
* F_evap - `eva` - surface evaporation
* O_temp - `t302p` & `t457p` - (ocean temperature twice, at depths 302 & 457 m)

The coupler further processes the ocean temperature variable by getting a weighted average of the two temperatures to represent the ocean temperature at 400 m:

`t400 = t302p * (57.2/155) + t457p * (97.5/155)`

Next, the coupler creates the *climfile* by copying a template netCDF file from `/template/pim/climfile.nc` to `/pim/climfiles/DATE.nc`, where DATE is the current timestep.

Next, it writes the variables above to the climfile:

* `lat = lat1; lato = lat1`
* `lon = lon1; lono=lon1`
* `tair2m = sat`
* `tocean = t400`
* `precip = pre*31536.0` - 31536.0 converting the units from [kg/m2s] to [m/yr]
* `evap = eva*31536.0`- see above

The climfile also writes `pre*31536.0` to the variable `solarflux`, which is not used by the ISM (? Follow up on this)

If `trans_icedata = True` (the default), the coupler also updates the elevation of the surface of the ice sheet in the ISM.

Earlier in the code, it calculates the 

`surfelev = surfelev + dha`

```py
update_rivers(year, FWA)
```

This function takes the different sources which make up ablation from the Antarctic ice sheet (namely freshwater discharge, calving, and surface evaporation) and transcribes them into the correct forms/files needed by OSUVic. 

This function takes two parameters: `year` and `FWA`. `year` is the current model timestep and `FWA` is a user-defined variable configured earlier in the coupler which controls which modeled freshwater flux is being passed from the ISM to OSUVic. 
