# Target self-calibration using MSSC (`mssc`)

> **Experimental / not commissioned.** This step is under active development. The source-cataloguing stage described below works conceptually, but the self-calibration/imaging stages it is meant to feed into are not yet implemented, and the script as currently written **cannot run to completion** (see [Current status and limitations](#Current-status-and-limitations)). Do not rely on this step for production calibration yet - it is documented here so that contributors have an accurate picture of what exists.

Multi-Source Self-Calibration (MSSC) is intended to self-calibrate wide-field VLBI target pointings using sources detected in their own quick-look images, rather than requiring a nearby phase-referencing calibrator. It is the pipeline's answer to self-calibrating target fields in multi-phase-centre (wide-field) observations, and is meant to be run **after** [`apply_to_all`](Apply-to-all-targets), reusing that step's outputs.

## Parameters
```json
    "mssc":{
        "source_finder"     : "pybdsf", #source-finding backend. Only "pybdsf" is currently supported - anything else exits the pipeline.
        "detection_thresh"  : 5, #S/N detection threshold passed to PyBDSF (thresh_pix)
        "cal_type"          : [ "p",   "p",  "p"], #NOT YET USED - scaffolding for a future self-cal round sequence (mirrors phase_referencing's cal_type)
        "sol_interval"      : ["inf","inf","inf"], #NOT YET USED
        "combine"           : ["spw","spw",   ""], #NOT YET USED
        "interp_flagged"    : [ true, true, true], #NOT YET USED
        "weigh_by_rms"      : true, #NOT YET USED
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :    -1,
            "cpus"          :    -1,
            "mpiprocs"      :    -1,
            "mem"           :    -1,
            "nodetype"      :  "default",
            "max_jobs"      : 24
        }
    }
```

Only `source_finder` and `detection_thresh` are actually read by the current code. `cal_type`, `sol_interval`, `combine`, `interp_flagged` and `weigh_by_rms` exist in the schema (with a shape mirroring the per-round self-cal parameters in [`phase_referencing`](Phase-referencing)) but have no effect yet - they're placeholders for the self-calibration loop that hasn't been written.

## How this step (currently) works

Unlike the other steps, `mssc` is dispatched as a single, non-array job (not per-target, unlike `apply_to_all`), using `params['mssc']['hpc_options']` for job resources.

1. Reads `target_files.txt` from the cwd - the same target list file produced when the `apply_to_all` step is set up - to get the list of phase-centre targets to process.
2. For each target, extracts its `apply_to_all` quick-look image(s) into the cwd and converts them to FITS (`<prefix>_premssc_<n>.fits`):
   - if `apply_to_all.tar_ms_only` was `true`, it copies the `*_initial.image` images straight out of `apply_to_all.target_outpath`.
   - otherwise, it extracts them from that target's `<prefix>.ms.tar.gz` bundle.
3. Runs PyBDSF source cataloguing (`thresh_pix=detection_thresh, thresh='hard', thresh_isl=2.9`) across all the FITS images produced, writing per-image source-list catalogs plus residual/model/rms FITS, and combines all the per-image catalogs into a single `catalogue_PYBDSF_premssc.csv`.
4. **Stops.** The rest of the intended workflow exists only as comments in `run_mssc.py`:
   ```
   ## Then to image all of the data sets and uvsub the uv data
   ## Then to concat data sets and image again.
   ```
   No self-calibration solve, `uvsub`, re-imaging, or dataset concatenation is implemented yet.

There is also a standalone script, `mssc_testing.py`, in the repo root. It is **not called from anywhere in the pipeline** - it's a disconnected exploratory script (hardcoded to a relative `../output_nopbcor/*image` path, assumes an interactive CASA session) that computes a summed per-image S/N using `ia.findsources`, seemingly prototyping the idea behind the still-unused `weigh_by_rms` parameter. It isn't part of the executed pipeline and shouldn't be treated as documentation of current behaviour.

## Current status and limitations

* **The script cannot currently run to completion.** The loops over targets and images use `for i in len(target_files):` / `for j in len(image):` instead of `for i in range(len(target_files)):` / `for j in range(len(image)):`. Iterating over an `int` raises `TypeError: 'int' object is not iterable`, so the step fails on its very first loop.
* Only the cataloguing stage (steps 1-3 above) has any real implementation; the self-calibration/imaging loop is unwritten.
* `cal_type`, `sol_interval`, `combine`, `interp_flagged`, `weigh_by_rms` are accepted in the parameter file but do nothing.

## Expected inputs
* `apply_to_all` completed for all targets (with `image_target.run=true`, since the default `tar_ms_only=true` path relies on the `*_initial.image` quick-look images it produces)
* `target_files.txt` in the cwd
* `pybdsf` (`import bdsf`) importable in the CASA/python environment being used

## Expected outputs (as far as the current code goes)
* `<prefix>_premssc_<n>.fits` per target/image
* PyBDSF per-image source-list catalogs, residual/model/rms FITS
* Combined `catalogue_PYBDSF_premssc.csv`
* No self-calibrated measurement set or image is produced yet
