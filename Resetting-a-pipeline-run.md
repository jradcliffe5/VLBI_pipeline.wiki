# Resetting a pipeline run (`reset_pipeline_run.py`)

`helper_scripts/reset_pipeline_run.py` clears out the run-bookkeeping files `run_vlbi_pipe.py` writes into a project directory, so the next invocation starts as if no steps had ever been run.

This is exactly what `run_vlbi_pipe.py` already does *automatically* the first time it doesn't find `vp_steps_run.json` in the working directory (it wipes `logs`/`plots`/`caltables`/`images` and reinitialises the step tracker via `init_pipe_run()`) - this script just lets you trigger that on demand, with a preview of what will be removed before anything is deleted.

## Usage
```
./reset_pipeline_run.py [cwd]              # preview only - nothing is deleted
./reset_pipeline_run.py [cwd] --yes        # actually delete
./reset_pipeline_run.py [cwd] --products --yes   # also empty logs/plots/caltables/images
```

* `cwd` - the pipeline project directory (default: current directory)
* `--yes` - required to actually delete anything; without it the script only prints what it would do
* `--products` - additionally empty (not delete) the `logs/`, `plots/`, `caltables/` and `images/` directories, recreated empty afterwards. This is real pipeline output (calibration solutions, images, plots), still regenerable by rerunning steps but not free, hence opt-in

## What it removes
* `vp_steps_run.json`, `vp_gaintables.json`, `vp_gaintables.last.json`, `vp_inputs.json`, `vp_runfile.bash`
* `job_*.slurm` / `job_*.pbs` / `job_*.bash`
* with `--products`: contents of `logs/`, `plots/`, `caltables/`, `images/`

## What it deliberately never touches
No flag exposes these - if you want them gone, remove them by hand:
* Measurement sets and `.flagversions` (`<project>.ms`, `*_calibrated.ms`, ...)
* Raw-data safety backups (`*_backup.tar`) and `.antab`/`.uvflg`/`.flags`/`.listobs.txt` products from [`prepare_data`](Preparing-fitsidi-data)/[`import_fitsidi`](Importing-fitsidi-data)
* `*_msinfo.json` (used by [`apply_to_all`](Apply-to-all-targets))
* `vlbi_pipe_inputs.txt` / `vlbi_pipe_params.json` - your configuration
* CASA's own `casa-<timestamp>.log` files

This scoping is intentional: a "reset" here means clearing the pipeline's *own* run-state so it forgets what it's already done, not deleting data - measurement sets and backups can represent hours of processing/transfer and shouldn't be one flag away from deletion.
