
***
## Welcome to the (preliminary) wiki for the Open Earth System Model (OESM) Open Earth System Model (OESM)!

Here, we intended to guide users through basic **model** set-up, editing the parameters for a model run, and an overview of the internal workings of the ESM, ISM, and coupler.

## Create new run

To start a new run, you need to first copy over a template folder (ex: *uvic-pim_11_atmC_template*). The template contains all of the earth system model (ESM) code in the */uvic* folder and the ice model (ISM) in the */pim* folder. It's important to copy a template instead of a model which has already been run, since a folder with a completed model run with contain ~100's of GB of output files, which are not conducive to copying.

When you create a run, or restart an existing run, you need to reset the restart files. Restart files are snapshots of the ESM and ISM which give the coupled model the conditions to start the run on. These files are created at the end of a model run, and can be used to either continue that run (no copying needed) or to start an entirely new run from an existing benchmark. 

Three restart files need to be copied, *restart.nc*, *restart_XXXXp*, and *restartin*. The first two set the initial conditions for the ESM, while the last sets the initial conditions for the ISM. Some example code for resetting the restart files is:

```
cp /home/mortense/models/fully_coupled/restart_files/rest.08500.01.01.nc /home/SchmittyThompson/fully_coupled_sbt/model_directory/uvic/data/restart.nc
        
cp /home/mortense/models/fully_coupled/restart_files/restart_8501p /home/SchmittyThompson/fully_coupled_sbt/model_directory/pim/ais/restart_8501p

cp /home/mortense/models/fully_coupled/restart_files/restart_8501p /home/SchmittyThompson/fully_coupled_sbt/model_directory/pim/ais/restartin
```



