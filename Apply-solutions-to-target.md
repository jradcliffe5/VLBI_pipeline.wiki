# Apply solutions to target (`apply_target`)

This final step is fairly simple and will apply all of the previously generated calibration tables to the target field, split this field out and can optionally image this field. Remember that the `vp_gaintables.json` file specifies what tables will be applied.

## Parameters
```json 
    "apply_target":{
        "flag_target"       : true, #if true, run a tfcrop RFI flag pass on the calibrated target field(s) before splitting
        "statistical_reweigh":{
                "run": false, #if true, run CASA task statwt (see documentation) to rescale weights based upon noise characteristics 
                "minsamp"   :  10 #minimum number of visibility samples per estimate, see statwt documentation
        },
        "weigh_by_ants":{
                "run": false #Not available currently
        },
        "backup_caltables"  : true, #Make a tar bundle of the calibration tables (format <project_code>_caltables.tar)
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :    -1,
            "cpus"          :    -1,
            "mpiprocs"      :    -1,
            "nodetype"      :  "default"
        }
```

**Recommended use**: The default parameters shown here are normally ok for 99% of observations. However, you may want to enable `"statistical_reweigh"` for heterogeneous arrays to ensure that the naturally weighted image is at the best sensitivity. When enabled, `statwt` is run with just `minsamp` (the old `timebin`/`chanbin`/`statalg`/`fitspw` sub-parameters no longer exist), followed by an automatic `flagdata(mode='clip')` pass on the `WEIGHT` column that clips outlier weights above `median + 6*std`.

`flag_target` (default `true`) runs an automatic `tfcrop` RFI-flagging pass on each target field's `CORRECTED` column before it is split out - disable this if you want to handle target flagging entirely yourself.

An image of each target field is **always** produced (there is currently no way to disable it - the parameter block has no `image_target` switch; a previous version of this page documented one but it is not read anywhere in the code).

## Expected inputs
* Measurement set (`<project_code>.ms`)
* Calibration tables (specified in the `vp_gaintables.json`)

## Expected outputs
* Calibrated measurement set (`<project_code>.ms`)
* Split target field (format `<target_field>_calibrated.ms`)
* 1024x1024 pixel image of the target field (format `images/<target_field>-initimage.image`)