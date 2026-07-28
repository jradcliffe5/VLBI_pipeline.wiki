# Multi-band delay and phase referencing (`phase_referencing`)

## Parameters
```json 
    "phase_referencing":{        
        "select_calibrators": [["J1011+0106"]], #select which calibrators to be used (maps to other 5 parameters w/ nested lists)
        "cal_type"          : [[  "f",  "f",  "f",  "p",   "p", "ap", "ap", "ap",  "ap", "f",   "p"]],  #type of calibration loops to perform
        "sol_interval"      : [["inf","inf","inf","inf","1min","inf","inf","inf","1min","inf","1min"]], #solution interval for each loop
        "combine"           : [["spw","spw",   "",   "",    "","spw",   "",   "", "spw","",    ""]], #combine data across what axes
        "interp_flagged"    : [[ true, true, true, true,  true, true, true, true,  true,  true, true]], #if true, interpolate across failed solutoons
        "pass_ants"         : [[]], #specify which antennae to not be flagged by application
        "do_disp_delays"    : true, #if true, derive disperive delays when fringe fitting (cal_type="f")
        "cal_weights"       : true, #if true, rescale weights based upon calibration corrections
        "fringe_niter"      :  300, #number of iterations for global fringe fitting (default ok!)
        "min_snr"           :  5.0, #min S/N for calibration solutions
        "imager"            :  "tclean", #which imager to use to generate model for self-calibration. Options: "tclean|wsclean"
        "imaging_params"    :  "auto", #currently unused - cell size is always computed automatically, see below
        "masking"           :  "peak", #type of masking to use. Options "peak|auto"
        "thresholding"      :  "offset", #method of determining when to stop deconvolving. Only "offset" is currently implemented - any other value falls back to a generic nsigma=1.2 threshold, see below
        "hpc_options":{
            "partition"     :  "default",
            "walltime"      :  "default",
            "nodes"         :    -1,
            "cpus"          :    -1,
            "mpiprocs"      :    -1,
            "nodetype"      :  "default"
        }
```

**Recommended use**: This section is the most involved step of the entire pipeline and needs significant user input. The following sub-sections will give you an idea on how this step works and how to select the right parameters.

### How this step works

This step derives the time-dependent delay, rates, phases and amplitude corrections that are required to be able to image the target field (as the phase reference source should be near the target). The first loop should always be a multi-band delay (`"cal_type"=["f"]` and `"combine"=["spw"]`) to derive the time-dependent phase corrections. After this, multiple loops of self-calibration is performed (via imaging of the phase reference source) to then provide a model to refine and correct the initial solutions and the amplitude fluctuations. This requires the user to set a parameters which are then executed. For examples, see the [section below](#Examples) 

If `make_mms` was run (i.e. you are working on a multi-MS), fringe-fit (`"cal_type":"f"`) solves are automatically dispatched in parallel across the sub-MSs via `casampi`'s `MPICommandClient` and the resulting per-sub-MS caltables recombined into one - this is transparent to the user and needs no extra parameters, but means you need casampi working (see the [casampi fix page](Fixing-casampi-to-work-with-the-bash-job-manager)) if running with the `bash` job manager.

### Setting the calibration parameters

This section regards the selection of calibration parameters for `"select_calibrators"`, `"cal_type"`,`"sol_interval"`, `"combine"`, `"interp_flags"` and `"pass_ants"`. The information on these parameters are below.

* `"select_calibrators"` - specifies the phase reference sources. The use of nested lists are used to map the needed parameters to the fields specified by the `"select_calibrators"` entries and should also map (i.e., have the same shape) to the other parameters with nested lists (i.e.,`"cal_type"`,`"sol_interval"`, `"combine"`, `"interp_flags"` and `"pass_ants"`). 
    - If two lists of phase calibrators are entered e.g., `"select_calibrators":[["J1011+0106"],["J0239+0242"]]` then the pipeline will assume that we are phase referencing from one phase calibrator (`"J1011+0106"`) to the next (`"J0239+0242"`) and then all are applied to the target field in the next step. This is often used if a bright phase calibrator is not near a target field and you need to move from a bight compact source to a fainter one and then to the target field. 
    - If the phase calibrators are given within the same nested list e.g., `"select_calibrators":[["J1011+0106","J0239+0242"]]`, then the pipeline will assume that you have multiple phase calibrator / target pairs in the measurement set and attempt to derive solutions to both fields simultaneously.

* `"cal_type"` - specifies what sort of calibration is performed at each step. The options are as follows: `"f"` - global fringe fitting (correct for rate, delay & phase), `"k"` - delay calibration (baseline-based; corrects for delay / phase only), `"p"` - phase calibration, `"ap"` - amplitude and phase calibration, `"a"` - amplitude calibration only.

* `"combine"` - specifies what axes of the data should be combined. Most commonly used is the "spw" which combines the frequency axis to increase S/N of solutions. Other options include `"obs"`, `"scan"`, and/or `"field"` and multiple can be specified e.g., `"combine":["spw,field"]` will combine spectral windows and fields.

* `"interp_flagged"` - specifies whether a linear interpolation should be conducted where no solutions can be found. Generally it is good to keep this as `true` but you should ensure that data where the telescopes are off source are already flagged.

* `"pass_ants"` - this parameter allows you to prevent antennae which may not observe all phase calibrator scans to not be flagged. CASA normally flags data when there's no data to be found but you may have the situation where, due to telescope restrictions, an antenna observed a secondary phase calibrator only rather than both. If you derive solutions to the primary, then apply to the secondary, you'd flag this antenna. For example, if we have `"select_calibrators":[["J1011+0106"],["J0239+0242"]]` and a telescope (say Effelsberg - `EF`) doesn't observe the first phase calibrator due to slewing restrictions; the pipeline will derive solutions on `"J1011+0106"` and then apply this to `"J0239+0242"`. This will flag `EF` in the process. To fix this, we set `"pass_ants":[["EF"],[]]`, which will prevent the flagging of `EF` at from first phase calibrator calibration.

> **Known limitation**: as of the current code, `pass_ants` and `interp_flagged` are **not actually applied** - the `pad_antennas()`/`interpgain()` calls that would act on them are commented out in `run_phase_referencing.py`. Setting these parameters currently has no effect; antennae that only observed a subset of calibrators will still get flagged when solutions are applied across the full set. Treat this section as documenting intended, not current, behaviour until this is fixed in code.

### Imaging parameters

After each round of calibration, this step will produce an image of the source in order to generate a model for self-calibration and refinement of the solutions. The method of imaging is controlled by the `"imaging_params"`, `"masking"` and `"thresholding"` parameters. The default parameters are normally ok but how they work and the options available are outlined below:

* `"imager"` - the pipeline supports the use of CASA's in house `"tclean"` imager or the standalone `"wsclean"` imager. The `"wsclean"` imager is generally quicker, and its support has grown substantially since it was first added (multi-term `mtmfs` imaging, `-predict`-based initial-model generation for the next calibrator in a bootstrap chain), but `tclean` remains the better-tested default for production use - test `wsclean` on your data before relying on it. You must also ensure that it is executable through a python `os.system()` command. The wsclean execute command can be specified in the `global` parameters.

* `"imaging_params"` - **currently ignored by the code.** The cell size used for imaging is always computed automatically from `msinfo["IMAGE_PARAMS"]` (derived earlier in the pipeline); there is presently no way to override it via this parameter regardless of what you set it to. It's kept in the parameter file as a placeholder for a future manual-override option.

* `"masking"` - complex masking of VLBI phase reference sources is often not needed as most are point-like. However, the point-spread functions (PSFs) are quite complex making it easy for the deconvolution to go haywire as side-lobes can be targeted. This has been seen to happen sometimes with the automatic masking within CASA task `tclean` (`"masking":"auto"`). A more reliable method of peak thresholding is available (`"masking":"peak"`). This makes an uncleaned image and searches for the peak emission. It then creates a mask around this peak pixel which is the ~size of the restoring beam for use in deconvolution. This generally prevents side-lobes from being deconvolved and ensures the model is fairly accurate.

* `"thresholding"` - the thresholding decides when the deconvolution stops. It is important as deconvolving too deep can cause the self-calibration model to have too much noise and prevent better solutions. Only one option is currently implemented: `"offset"`, which creates an image of the field two arcseconds north in Declination and then measures the noise of this field. This is normally far enough so that side-lobes from the phase calibrator do not affect this field. Then 1.2*noise is used for the threshold for when the deconvolution stops. **Any other value (including `"box"` or `"none"`) falls through to a generic, unmeasured threshold of `nsigma=1.2` with `threshold=0.0`** - there is no implemented "box" mode despite it being a listed option; leave this as `"offset"`.

### Examples

1. Two phase calibrators, bootstrap solutions from phase calibrator 1 to 2 and then to target.

```json
        "select_calibrators": [["J1241+602"],["J1234+619"]],
        "cal_type"          : [[  "f",  "f"  "p",   "ap", "p"],[ "f", "p"]],  
        "sol_interval"      : [["inf","inf","inf","inf","1min"],["inf", "inf"]], 
        "combine"           : [["spw","spw",   "",   "",    ""],["spw", "spw"],
        "interp_flagged"    : [[ true, true, true, true, true],[true, true]], 
        "pass_ants"         : [["JB"],[]],
```

This will perform a multi-band delay fringe fitting to start and then create a model of the source to then refine the multi-band delay (each with a solution derived per scan). Then a per-scan, per-spw phase, then amplitude self-calibration is performed and a final phase-only (per spw with 1 min solution interval) performed. J1241+602 was not observed by antenna `JB` so `pass_ants` was specified so that this antenna is not flagged when these solutions are applied - note the [known limitation above](#Setting-the-calibration-parameters): this currently has no effect in the running pipeline, so in practice you will still need to check for and manually handle any resulting flagging of `JB`.

These solutions are then applied to the secondary phase calibrator and an initial image and odel is made of this calibrator. Using this model a self-calibration of the multi-band delays are derived and a final phase self-calibration per scan and all spw combined is made. The following outputs are expected:

Calibration tables (under `caltables/`):
* `<project_code>-J1241+602.f0` - first multi-band delay calibration
* `<project_code>-J1241+602.f1` - self-calibration of fringe solutions using `J1241+602-f0.model`
* `<project_code>-J1241+602.p2` - self-calibration of phases solutions using `J1241+602-f1.model` etc.
* `<project_code>-J1241+602.ap3`
* `<project_code>-J1241+602.p4`
* `<project_code>-J1234+619.f0` - self-calibration of fringe solutions using `J1234+619-initmodel.model`
* `<project_code>-J1234+619.p1`

Images (under `images/`; also `.model`, `.sumwt`, `.residual`, `.mask`, `.pb` and `.psf` will exist):
* `J1241+602-f0.image`
* `J1241+602-f1.image`
* `J1241+602-p2.image`
* `J1241+602-ap3.image`
* `J1241+602-p4.image`
* `J1234+619.initmodel.image` - initial image of second phase calibrator from phase referencing from J1241+602
* `J1234+619.f0.image`
* `J1234+619.p1.image`

Diagnostic plots (under `plots/`) are also produced for each caltable.

## Expected inputs
* Measurement set (`<project_code>.ms`)

## Expected outputs
* Bunch of images (under `images/`) and calibration tables (under `caltables/`) - see Examples!