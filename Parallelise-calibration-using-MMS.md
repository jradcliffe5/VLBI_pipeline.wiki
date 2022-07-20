# Parallelising calibration using multi-measurement sets

## Parameters 
```json 
    "make_mms":{
        "separationaxis"    :  "auto",
        "numsubms"          :  "auto",
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :    -1,
            "cpus"          :    -1,
            "mpiprocs"      :    -1,
            "nodetype"      :  "default"
        }


**Recommended use**: The default parameters shown here are normally ok for 99% of observations. Check the listobs file to ensure the data is what you expect. If you have the disk space, it is useful to keep `"make_backup":true` as it'll allow you to restart from when the measurement set was made.

If step `prepare_data` has not been run before, as for VLBA data, the fitsidifiles will be copied from the directory set by `fitsidi_path` to the current working directory (cwd) before being converted into a measurement set. Do not worry about keeping `"remove_idi":true` as this will only remove the fitsidi files in the cwd.

## Expected inputs
* Fitsidifiles

## Expected outputs
* Measurement set (format `<project_code>.ms`)