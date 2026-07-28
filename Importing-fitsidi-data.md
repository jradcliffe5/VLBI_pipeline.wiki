# Import fitsidi data to CASA measurement set (`import_fitsidi`)

This step will convert the fitsidi files into a measurement set ready to begin calibration. A listobs file summarising the data (format `<project_code>.listobs.txt`) will also be produced. Check that this file shows all of the data you'd expect to be there. 

## Parameters
```json 
    "import_fitsidi":{
        "const_obs_id"      :  true, #Sets all scans to be part of a single observation
        "scan_gap"          :  15.0, #If the gap between two parts of data is longer than this, set as new scan (in seconds)
        "remove_idi"        :  true, #Delete the fitsidi files in the cwd once the measurement set is made
        "make_backup"       :  true, #Backup the measurement set (makes `<project_code>_backup.tar`)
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

**Resuming from the backup**: if `<project_code>_backup.tar` already exists in the cwd when this step runs, the whole import (find/copy fitsidi files, `importfitsidi`, backup creation) is **skipped entirely** and the measurement set is instead extracted straight from that tar file. This is what `make_backup` is for - it lets you re-run `import_fitsidi` cheaply (e.g. after changing a later step's parameters) without re-importing from the raw FITS-IDI files. Delete or rename the backup tar if you actually want a fresh import.

**Seeding an initial model**: the top-level `global.use_initial_model` parameter (a dict mapping field name to a list of model image(s)/tt-terms, default `{}`) lets you seed the `MODEL_DATA` column for one or more fields straight after import, via `ft()`. This is useful if you already have a good model for a field (e.g. from a previous reduction) and want later steps (bandpass, phase referencing) to start from it rather than a point-source model. Leave as `{}` to skip.

## Expected inputs
* Fitsidifiles (or `<project_code>_backup.tar` in the cwd, if resuming - see above)

## Expected outputs
* Measurement set (format `<project_code>.ms`)