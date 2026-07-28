As of version 5.6.1, CASA cannot deal with single polarisations on some antennae when generating a Stokes I image. This results in the telescope being flagged and sensitivity thus lost. To remedy this, the `copy_ms_pols.py` script copies the 'good' polarisation to the non-observed polarisation. 

For Stokes I only, this doesn't artificially affect the sensitivity of the observation as the correlated noise between the two polarisation negates the sqrt(2) factor you would get from having both polarisations available. It is not advised to use this script if you are doing polarisation work. 

> **Largely superseded**: as of CASA v5.8/6.3, the `corrdepflags` parameter in the calibration tasks handles single-polarisation antennae natively, and the pipeline's own calibration steps (`sub_band_delay`, `bandpass_cal`, `phase_referencing`) now pass `corrdepflags=True`. You most likely don't need this script any more - only reach for it if you hit single-polarisation antenna issues that `corrdepflags` doesn't resolve for you.

## Usage 
The script now lives under `helper_scripts/` in the repo. It can be used simply as follows (replacing everything in `<>`):

For self-contained CASA (v5 & 6):
```
casa -c <path_to_vlbi_pipeline_repo>/helper_scripts/copy_ms_pols.py <measurement_set> <input_file>
```

For modular CASA (v6+):
```
python <path_to_vlbi_pipeline_repo>/helper_scripts/copy_ms_pols.py <measurement_set> <input_file>
```

You need to provide an input (ascii) file which tells what polarisation should be copied. Each line corresponds to a new command and should have the format as follows:
```
<antenna>:<pol_from>-><pol_to>
```

e.g., `EF:LL->RR` means transfer polarisation LL to polarisation RR on telescope Effelsberg (EF)