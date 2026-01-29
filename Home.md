
***
## Welcome to the (preliminary) wiki for the Open Earth System Model (OESM)!

Here, we intended to guide users through basic **model** set-up, editing the parameters for a model run, and an overview of the internal workings of the ESM, ISM, and coupler.

## Create new run

To start a new run, you need to first copy over a template folder (ex: *uvic-pim_11_atmC_template*). The template contains all of the earth system model (ESM) code in the */uvic* folder and the ice model (ISM) in the **_/pim_** folder. It's important to copy a template instead of a model which has already been run, since a folder with a completed model run with contain ~100's of GB of output files, which are not conducive to copying.

When you create a run, or restart an existing run, you need to reset the restart files. Restart files are snapshots of the ESM and ISM which give the coupled model the conditions to start the run on. These files are created at the end of a model run, and can be used to either continue that run (no copying needed) or to start an entirely new run from an existing benchmark. 

The coupled model needs three files to successfully restart, `restart.nc` (for UVic), and `restart_XXXXp` and `restartin` (for the ISM). `restart.nc` sets the initial conditions for UVic, while the last two the initial conditions for the ISM. `restart_XXXXp` and `restartin` are the same file, but different names. Some example code for resetting the restart files is:

```sh
cp /home/mortense/models/fully_coupled/restart_files/rest.08500.01.01.nc ~/model_directory/uvic/data/restart.nc  
cp /home/mortense/models/fully_coupled/restart_files/restart_8501p ~/model_directory/pim/ais/restart_8501p
cp /home/mortense/models/fully_coupled/restart_files/restart_8501p ~/model_directory/pim/ais/restartin
```

## ISM

When performing a coupled run, you need to make sure that your ice model executable (`sheet_loveanom.exe`) which actually runs the model is up to date. If the ice model hasn't been modified (either in the `makeloveanom` instructions or in the model code itself), you are good to go. 

If you have modified either `makeloveanom` or the model files (in our template, found in `/Code_em021623`), you need to recompile the ice model. Once you have made all of your changes, run:

```sh
gmake -f makeloveanom
```

which will create a new sheet_loveanom.exe. Copy this file to `/ais`, and you have finished re-configuring the ice model.

## ESM

To compile a new version of UVic, required when you make any changes to mk.in, run the command:

```sh
mk e
```
in the `/uvic` directory.

