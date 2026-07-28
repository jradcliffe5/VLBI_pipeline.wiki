# Parallelising calibration using multi-measurement sets

## Parameters 
```json 
    "make_mms":{
        "separationaxis"    :  "scan",
        "numsubms"          :  "auto",
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :    -1,
            "cpus"          :    -1,
            "mpiprocs"      :    -1,
            "nodetype"      :  "default"
        }
```

**Recommended use**: The default parameters shown here are ok for most observations - `numsubms="auto"` lets CASA optimise the partitioning based upon the number of available cores, split along the `scan` axis. The step will replace the measurement set with a set with the same name but comprising of a number of sub-measurement sets. There should be no change to the current working directory.

## Expected inputs
* Measurement set (format `<project_code>.ms`)

## Expected outputs
* Measurement set (format `<project_code>.ms`)