# Deriving a priori calibration products (`apriori_cal`)

This step will produce the observatory/a priori calibration, apply the observatory flags, and apply these to the data. There is currently support for Tsys, gaincurves, amplitude corrections from auto-correlations (VLBA/LBA correlated data), ionospheric dispersive delay calibration, and Earth Orientation Parameter (EOP) calibration.

## Parameters
```json 
    "apriori_cal":{
        "correlator"        :  "default", #select correlator, if default, information extracted from measurement set (accor is run if TELE_NAME is VLBA or LBA).
        "cal_weights"       :  true, #if true, calibrate weighting based upon relative baseline sensitivities (via Tsys) 
        "accor_options":{   #amplitude corrections from auto-correlations, only run if `correlator:DiFX` or the MS telescope is VLBA/LBA
            "solint"        :  "30s",  #solution interval - should be seconds/minute scales
            "smooth"        :  true,   #smooth accor corrections
            "smoothtime"    : 180.0,   #smoothing timescale
            "interp"        : "linear" #how to interpolate corrections to the data
        },
        "do_observatory_flg": true, #if true, apply observatory flags generated on the `prepare_data` step
        "make_gaincurve"    : true, #generate a gaincurve (keep true). Uses `prepare_data.gaincurve.prep_type` to decide whether to read the `caltables/<project_code>.gc` table (prep_type="convert") or the gaincurve appended to the MS itself (prep_type="append")
        "tsys_options":{            #pipeline expects that the Tsys information (`SYS_CAL`) is in the measurement set and this creates the amplitude scaling table
            "interp_flags"  :  true, #interpolate over flagged entries
            "algorithm"     :  "", #post-processing to apply to the Tsys table: "" (none), or any combination of "smooth"/"filt" as a comma-separated string e.g. "smooth,filt"
            "smooth_type"   :  "mean", #smoothcal smoothtype, only used if "smooth" is in algorithm
            "smooth_time"   :  20, #smoothcal smoothtime (minutes), only used if "smooth" is in algorithm
            "filt_outlierSN": [2.5,2.0], #threshold(s) for outlier filtering, only used if "filt" is in algorithm
            "filt_jump_pc"  :  20, #acceptable percentage jump in Tsys value, only used if "filt" is in algorithm
            "interp"        : "linear,linear" #how to interpolate
        },
        "do_eops"           :  false, #fetch and apply Earth Orientation Parameters from USNO (requires internet connection and CASA > 6.6.4)
        "ionex_options":{
            "run"           :  false, #run ionospheric correction (requires internet connection)
            "ionex_type"    : "final" #type of correction to download (options `final|rapid`). Only change if step fails.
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

**Recommended use**: The default parameters shown here are normally ok for 99% of observations, with `tsys_options.algorithm` left as `""` (no smoothing/filtering applied to the Tsys table by default) and `ionex_options.run`/`do_eops` left `false` unless you specifically need them. If you do enable Tsys smoothing/filtering, take care in checking the resulting table - consistently offset Tsys values can cause the outlier filter to filter the good values instead. In this case, it may be worth replacing the values with expected DPFUs.

`do_eops`, if enabled, downloads `usno_finals.erp` via `curl` and generates an `eop`-type gaincal table from it - useful for older/lower-precision correlator models where the EOPs used at correlation may be stale. This is skipped with a warning on CASA versions <= 6.6.4.

## Expected inputs
* Measurement set (format `<project_code>.ms`)
* (If `prepare_data` step run) - `caltables/<project_code>.gc` (only if `prepare_data.gaincurve.prep_type` was `"convert"`)
* (If `prepare_data` step run) - `<project_code>_casa.flags` 

## Expected outputs
* `<project_code>.ms` with `CORRECTED_DATA` column and observatory flags applied (if `"do_observatory_flg": true`)
* System temperature calibration table (`caltables/<project_code>.tsys`)
* (If `"make_gaincurve":true`) - Gaincurve calibration table (`caltables/<project_code>.gcal`)
* (If `correlator:DiFX` or the MS telescope is VLBA/LBA) - Amplitude normalisation correction calibration table (`caltables/<project_code>.accor`) 
* (If `"do_eops":true`) - Earth orientation parameter calibration table (`caltables/<project_code>.eop`)
* (If `"ionex_options":{"run":true}`) - Ionospheric dispersive delay calibration table (`caltables/<project_code>.tecim`)
* Diagnostic plots under `plots/` (e.g. `<project_code>-tsys_vs_time.pdf`, `<project_code>-tsysfiltered_vs_freq.pdf`, `<project_code>_TEC.pdf`)