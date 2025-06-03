New inputs for WW3 for the UFS regression tests are needed when the model updates and there has been an update to mod_def files, or if you would like to update other things, such as time steps, physics settings, add a new grid, etc.  

# Copy INPUTDATA_ROOT_WW3 to your local directory

So the first thing to do is to work backwards to find the existing UFS WW3 Inputs: 

This variable is called INPUTDATA_ROOT_WW3 in rt.sh  see https://github.com/ufs-community/ufs-weather-model/blob/develop/tests/rt.sh#L1037
Note, these inputs will update, so be sure to make sure you have the latest copy from develop. 

For whatever platform you are on, you will have to figure out what this full path is.  

Then you will copy this entire folder to your directory somewhere. 

For example: 

`cp -r /scratch2/NAGAPE/epic/UFS-WM_RT/NEMSfv3gfs/input-data-20250507/WW3_input_data_20250225 WW3_input_Update_IAUtest`

Again, remember this can change over time, so make sure you grabbed the latest version. 

# What is in INPUTDATA_ROOT_WW3

INPUTDATA_ROOT_WW3 contains 
* a folder called createmoddefs
* mod_def.${grid} files used in RT tests 
* rmp_src_*.nc files used for multi-grid tests (should check if these are even still used..) 
* wind.natl_6m an input file used for HAFS which is the wind outside of the main domain. 

 createmoddefs contains
* creategridfiles.sh a shell script that is used to create new mod_defs 
* ww3_grid.inp.${grid} input files 
* ${grid}.msh mesh files for unstructured grids. 


# Update ww3_grid.inp files as needed in createmoddefs

The mod_defs are created by the ww3_grid.inp files in createmoddefs.  Update the ww3_grid.inp as required.  A few things to remember: 
* To couple to MOM6, the inp file should have `&OUTS USSP = 1, IUSSP = 3, STK_WN = 0.04, 0.110, 0.3305 /`
* The global WW3 time step needs should be an even divider of (or the same as) the coupling time step.

  
# Create new mod_defs 

To create new mod_defs, you will use the creategridfiles.sh file.    You will need to update a few variables at the top of the script: 

```
#export UFSMODELDIR=<pathto>/ufs-weather-model
#export OUTDIR=<pathtoinputdata>/WW3_input_data
#export SRCDIR=<pathtoinputdata>/WW3_input_data/createmoddefs
#export WORKDIR=<pathtoworkdir>/workdir 
```

Note in these the OUTDIR is the path to where you copied the INPUTDATA_ROOT_WW3 in your local space. 
WORKDIR is your working directory where intermediate files are saved and log files from the various ww3_grid exes are stored.  The UFSMODELDIR is a path to your clone of UFS that you would like to use.  Note if you need to update WW3, it should be updated in this path. 

Once these are updated run the creategridfiles.sh executable. 


# Clean up 

Remove your "workdir" and clean up any updates to createmoddefs/creategridfiles.sh It should not point to your local copies, although we sometimes forget to do this. 

# Run UFS regression tests 

Don't forget to point to your new files in your rt.sh for the INPUTDATA_ROOT_WW3 while testing your new updates. Address issues as they arrise and when creating a PR to UFS, make sure to mark in the PR template that you have new input data. 




