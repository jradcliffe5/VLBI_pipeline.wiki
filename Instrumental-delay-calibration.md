# Instrumental / sub-band delay calibration (`sub_band_delay`)

## Parameters
```json 
        "sub_band_delay":{
        "select_calibrators": [["default"]], #If default, use fringe finders otherwise specify field names 
        "time_range"        : [""],
        "sol_interval"      : ["inf"],
        "min_snr"           : [5.0,5.0],
        "fringe_niter"      :  300,
        "do_disp_delays"    :  true,
        "extensive_search"  :  false,
        "modify_sbd":{
            "run"           :  true,
            "spw_passmark"  :  0.5,
            "clip_badtimes" :  0.66
        },       
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :   -1,
            "cpus"          :   -1,
            "mpiprocs"      :   -1,
            "nodetype"      :  "default"
        }
```

**Recommended use**: The default parameters shown here are normally ok for 99% of observations. Check the listobs file to ensure the data is what you expect. If you have the disk space, it is useful to keep `"make_backup":true` as it'll allow you to restart from when the measurement set was made.

If step `prepare_data` has not been run before, as for VLBA data, the fitsidifiles will be copied from the directory set by `fitsidi_path` to the current working directory (cwd) before being converted into a measurement set. Do not worry about keeping `"remove_idi":true` as this will only remove the fitsidi files in the cwd.

## Expected inputs
* Fitsidifiles

## Expected outputs
* Measurement set (format `<project_code>.ms`)