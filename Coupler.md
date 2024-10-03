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


### `update_climfile`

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

### `update_rivers`

```py
update_rivers(year, FWA)
```

This function takes the different sources which make up mass loss from the Antarctic ice sheet (namely freshwater discharge, calving, and surface evaporation) and transcribes them into the correct forms/files needed by OSUVic. 

This function takes two parameters: `year` and `FWA`. `year` is the current model timestep and `FWA` is a user-defined variable configured earlier in the coupler which controls which modeled freshwater flux is being passed from the ISM to OSUVic. 

Since this function has to interpolate between the ice model and OSUVic grids, it reads OSUVic latitude and longitude from the `/uvic/data/G_mskt.nc` file, stored as 'lat2` & `lon2` and in meshgrid form as `lats2` and `lons2`. It also calculates the area of the  from the OSUVic grid, (? used in later calculations).

The ISM lat/lon grid is read into `lat1` and `lon1`. Both  the lat/lon grids are used in the interpolation.

The coupler script interpolates the ISM runoff onto the UVic grid manually. To complete it first, it calculates the locations on the ISM grid which will correspond to the UVic grid. It saves this information using arrays of values which correspond to the indices on the UVic grid which need to receive meltwater (`d_cij['ais']`) and True/False masks which store the locations on the ISM grid over which the meltwater needs to be summed up to move onto the UVic grid (`d_cjj['ais']`). 


```py
    areao = np.sum(3.6 * 1.8 * np.cos(lats2 * np.pi / 180) * (6.371e6 * np.pi / 180)**2 * (tmsk == 1))
```

The rest of the function deals with two runoff variables - `runliq` (liquid runoff) and `runfrz` (frozen runoff). Both are calculated in the ice model via different mass loss/gain sources and stored in the `fort.92.nc` file. From the ice model, the function reads in:

* `runliqav` [m/yr] - Liquid runoff
* `runfrozav` [m/yr] - Frozen runoff
* `darea` [m2] - Grid area

It saves these to new variables with associated unit conversions for the mass loss variables:

* `runliq{0/1} [g/cm2s] = runliqav [m/yr] / 31556926. [s/yr] * 100 [cm/m] * area1 [m2] * 1 [g/cm3]`
* `runfrz{0/1} [cm/s] = runfrozav [m/yr] / 31556926. [s/yr] * 100 [cm/m] * area1 [m2]`

Where 0/1 delineates runoff from the control versus current timesteps respectively.

Next, it performs different actions depending on the value of `FWA` (stored as `FWI` in the for loop used in the calculation):

* `if FWI == 0:` Set's both `runliq1` and `runfrz1` equal to 0, i.e. no freshwater flux from the ice sheet
* `elif FWI == 1:` This reads in the current runoff values from the `fort.92.nc` file and saves them to `runliq1` and `runfrz1`
* `elif FWI == 2:` This sets `runliq1 = runliq0` and `runfrz1 = runfrz0`, i.e. the freshwater flux is from the control run
* `else:` FWI wasn't 0/1/2, throws an error and breaks

Next it aggregates the freshwater from the ice model grid onto the UVic grid (see lines 368-372). For-looping through the `d_cij` and `d_cjj` variables calculated earlier, it sums the liquid and frozen runoff (`runliq1` and `runfrz1`) within each True/False mask (`jj`), divides it by the area of the UVic grid cell (`area`), and saves it in the corresponding coastal UVic grid cell. 

```py
if ice_sheet == 'ais':
    for [i, j], jj in zip(d_cij[ice_sheet], d_cjj[ice_sheet]):
        area = 3.6 * 1.8 * np.cos(lats2[i, j] * np.pi / 180) * (6.371e6 * np.pi / 180)**2
        runliq2[i, j] = runliq1[jj].sum() / area
        runfrz2[i, j] = runfrz1[jj].sum() / area
```

It then performs a freshwater flux correction, which is dependent on the `FWC` variable defined at the beginning of the function. If it's 0 (which it is in the code as of writing this section), the correction component is 0 and nothing changes.

Lastly, it saves `runliq2` into `runliq` and `runfrz2` into `runfrz`, then writes them to the current timestep rivers file, copied initially from `/uvic/data/rivers.nc` into `/uvic/rivers/rivers.YEAR.nc`.

### `update_icedata`

```py
update_icedata(year)
```

This reads in data about the ice sheet height/thickness and writes it to the `restart.nc` file used by the earth model. 

If the coupler is running the first model year, 
 


