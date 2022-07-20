# Initial flagging of the data (`init_flag`)

This step runs a plethora of initial flagging routines that are usually adopted for VLBI observations. These include flagging of RFI (through the `aoflagger` software), flagging of edge channels, quacking of data (where antennae are not on source yet) and the option of manual flagging.

## Parameters
```json
    "init_flag":{
        "AO_flag_strategy"  :  ["VLBI_pipeline/aoflag_strategies/4C.rfis","VLBI_pipeline/aoflag_strategies/faint_sources.rfis"], #Aoflagger rfi strategies to be used
        "AO_flag_fields"    : [["4C39.25","J1011+0106"],["COSMOS-POINT"]], #Fields to be flagged with strategies (in this case '4C39.25" & "J1011+0106" flagged by 4C.rfis and "COSMOS-POINT" with faint_sources.rfis strategy)
        "flag_edge_chans":{
            "run"           :  false, #if true, flag the edge channels
            "edge_chan_flag":  "5%" #percentage of the edge channels to be flagged
        },
        "flag_autocorrs"    :  false, #if true, flag autocorrelations (if you want to run step `scalar_bandpass` keep set to false
        "quack_data":{
            "run"           :  false, #if true, remove start/end of scanes
            "quack_time"    :  {"*":5.0}, #dictionary corresponding to {"field":time}. "*" = all fields. Time is in seconds.
            "quack_mode"    :  "beg" #which part of the scan to flag ("beg" = beginning, "end" = end or "both" = both start and end)
        },
        "manual_flagging":{
            "run"           :  false, #if true, use "flag_file" to manually flag data
            "flag_file"     :  "manual_flagging_bd228a.txt" #flagging file name (CASA flagdata list format)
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
* `<project_code>.ms`
* AOflagger strategies (some located in `VLBI_pipeline/aoflagger_strategies`)

## Expected outputs
* `<project_code>.ms` with adjusted `FLAG` column