
# Copy INPUTDATA_ROOT_WW3 to your local directory

So the first thing to do is to work backwards to find the existing UFS WW3 Inputs: 

This variable is called INPUTDATA_ROOT_WW3 in rt.sh  see https://github.com/ufs-community/ufs-weather-model/blob/develop/tests/rt.sh#L1037
Note, these inputs will update, so be sure to make sure you have the latest copy from develop. 

For whatever platform you are on, you will have to figure out what this full path is.  

Then you will copy this entire folder to your directory somewhere. 

For example: 

`cp -r /scratch2/NAGAPE/epic/UFS-WM_RT/NEMSfv3gfs/input-data-20250507/WW3_input_data_20250225 WW3_input_Update_IAUtest`

Again, remember this can change over time, so make sure you grabbed the latest version. 

# Update ww3_grid.inp files as needed. 



