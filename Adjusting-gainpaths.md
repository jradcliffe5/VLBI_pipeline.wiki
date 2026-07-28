# Adjusting gainpaths (`adjust_gainpaths.py`)

`helper_scripts/adjust_gainpaths.py` rewrites the directory prefix of every calibration table listed in `vp_gaintables.json`, keeping each table's filename but pointing it at a new directory. This is useful when a pipeline run (and its `cwd`) is copied or transferred to a different machine/path for further processing, since the gaintable paths recorded during calibration are absolute.

The previous, un-adjusted `vp_gaintables.json` is preserved as `vp_gaintables.old.json` before being overwritten, so you can always recover the old paths.

## Usage
Run from (or pointed at) the pipeline's working directory:
```
python / casa -c adjust_gainpaths.py <new_cwd>
```

* `<new_cwd>` - the new directory the calibration tables should be considered to live in (trailing `/` is stripped automatically).
* If no argument is given, it falls back to `params['global']['cwd']` read from the current `vlbi_pipe_params.json` (via `vp_inputs.json`) - i.e. it re-points the tables at whatever `cwd` is currently configured.

## Expected inputs
* `vp_gaintables.json` in the working directory

## Expected outputs
* `vp_gaintables.old.json` - backup of the gaintable list before adjustment
* `vp_gaintables.json` - updated with the new directory prefix
