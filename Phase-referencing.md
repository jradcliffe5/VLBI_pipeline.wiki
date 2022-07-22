# Multi-band delay and phase referencing (`phase_referencing`)

## Parameters
```json 
    "phase_referencing":{        
        "select_calibrators":  [["J1011+0106"]],
        "cal_type"          : [[  "f",  "f",  "f",  "p",   "p", "ap", "ap", "ap",  "ap", "f",   "p"]],   
        "sol_interval"      : [["inf","inf","inf","inf","1min","inf","inf","inf","1min","inf","1min"]],
        "combine"           : [["spw","spw",   "",   "",    "","spw",   "",   "", "spw","",    ""]],
        "interp_flagged"    : [[ true, true, true, true,  true, true, true, true,  true,  true, true]],
        "pass_ants"         : [[]],
        "do_disp_delays"    : true,
        "cal_weights"       : true,
        "imager"            :  "tclean",
        "fringe_niter"      :  300,
        "min_snr"           :  5.0,
        "imaging_params"    :  "auto",
        "masking"           :  "peak",
        "thresholding"      :  "offset",
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :    -1,
            "cpus"          :    -1,
            "mpiprocs"      :    -1,
            "nodetype"      :  "default"
        }
```

**Recommended use**: The default parameters shown here are normally ok for 99% of observations. Check the listobs file to ensure the data is what you expect. If you have the disk space, it is useful to keep `"make_backup":true` as it'll allow you to restart from when the measurement set was made.

If step `prepare_data` has not been run before, as for VLBA data, the fitsidifiles will be copied from the directory set by `fitsidi_path` to the current working directory (cwd) before being converted into a measurement set. Do not worry about keeping `"remove_idi":true` as this will only remove the fitsidi files in the cwd.

## Expected inputs
* Fitsidifiles

## Expected outputs
* Measurement set (format `<project_code>.ms`)