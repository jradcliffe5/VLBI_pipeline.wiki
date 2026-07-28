# Plotting calibration tables (`plotcaltable_standalone.py`)

`helper_scripts/plotcaltable_standalone.py` is a standalone CASA v6 script that plots a CASA calibration table using matplotlib, split by antenna and spectral window, and saved to a multi-page PDF. This is the same plotting routine the pipeline itself calls after every calibration step (e.g. the `plots/*.pdf` files produced by `apriori_cal`, `bandpass_cal`, `phase_referencing`, etc.) - this script lets you re-run or customise those plots outside of the pipeline, or plot a table the pipeline hasn't plotted for you.

Requires CASA v6 (self-contained or modular) - it will exit immediately under CASA v5.

## Usage
```
python <path_to_vlbi_pipeline_repo>/helper_scripts/plotcaltable_standalone.py -c <caltable> -x <xaxis> -y <yaxis> -m <msinfo> [-o <outfile>] [-f]
```

* `-c, --caltab` - the calibration table to plot (required)
* `-x, --xaxis` - `time` or `freq`
* `-y, --yaxis` - `amp`, `phase`, `delay`, `rate` or `disp`
* `-m, --msinfo` - the `<project_code>_msinfo.json` file produced earlier in the pipeline (needed to map antenna/field IDs to names)
* `-o, --outfile` - output PDF filename (defaults to a name derived from the caltable/axes if not given)
* `-f, --flag` - if set, flagged solutions are shown (greyed out) rather than omitted

## Expected inputs
* A CASA calibration table
* The corresponding `<project_code>_msinfo.json`

## Expected outputs
* A multi-page PDF, one page per antenna, plotting the requested column against the requested axis
