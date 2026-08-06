# Quality assessment (`qa`)

`qa` (`run_qa.py`) is a pipeline step like any other - toggle it on in `vlbi_pipe_inputs.txt` wherever in the step list you want a QA snapshot taken. Unlike the calibration steps it produces no gaintables, so it doesn't interact with the calibration chain at all - it's safe to drop in anywhere, run repeatedly, or skip entirely.

**Requires [shadeMS](https://github.com/ratt-ru/shadeMS) to be installed first** - the step fails immediately (shadeMS not found on `PATH`) if it isn't. Install it into either CASA environment with:
```
./helper_scripts/install_shadems.sh /path/to/casa-6.x.x-pyX.Y.elJ   # self-contained CASA
./helper_scripts/install_shadems.sh                                  # modular CASA (activate your env first)
```
This pulls in shadeMS's full dependency chain (dask, numba, bokeh, pandas, python-casacore, etc.), which can take 10-20+ minutes on networked/parallel filesystems - that's I/O time, not a hang.

It follows the same before/after, per-field idea as the [e-MERLIN CASA pipeline](https://github.com/e-merlin/eMERLIN_CASA_pipeline) (eMCP)'s `plot_data`/`plot_corrected` steps, but as a single step rather than two.

## Parameters
```json
    "qa":{
        "ms_path"         :  "default", # MS to plot; "default" resolves to <cwd>/<project_code>.ms
        "outdir"          :  "plots/qa", # where plots land (relative to cwd unless absolute); each shadeMS call's own log goes to <outdir>/call_logs/
        "corr"            :  "default", # "default" = whichever parallel-hand pols are present (RR,LL or XX,YY), not cross-hand - override for a polarization-specific check
        "fields"          :  ["default"], # "default" = all fields (per_field then splits them out)
        "per_field"       :  true, # one plot per field - NOT shadeMS's own --iter-field (see below)
        "colour_by"       :  "CORR", # shadeMS --colour-by, used for plots that don't override it themselves
        "columns"         :  ["DATA","CORRECTED_DATA"], # each present column gets its own labelled batch of plots; columns not yet in the MS are skipped with a WARN, not a failure
        "row_chunk_size"  :  "", # maps to shadeMS's --row-chunk-size; empty = shadeMS's own default (currently 5000 rows/task)
        "max_parallel"    :  1, # number of shadeMS calls to run concurrently (1 = sequential)
        "extra_args"      :  "", # any extra flags appended verbatim to every shadeMS call
        "plots":[
            {"xaxis":"TIME","yaxis":"amp"},
            {"xaxis":"TIME","yaxis":"phase"},
            {"xaxis":"FREQ","yaxis":"amp"},
            {"xaxis":"FREQ","yaxis":"phase"},
            {"xaxis":"u","yaxis":"v","colour_by":"none"} # per-plot corr/field/colour_by/per_field overrides are allowed
        ],
        "hpc_options":{
            "partition"   :  "default",
            "walltime"    :  "default",
            "nodes"       :   -1,
            "cpus"        :   -1,
            "mpiprocs"    :   -1,
            "mem"         :   -1,
            "nodetype"    :  "default"
        }
    }
```

## Notes

* **Before/after**: `columns` (default `["DATA","CORRECTED_DATA"]`) is looped over - each column present in the MS gets its own labelled batch of plots (`--suffix data` / `--suffix corrected_data`). `CORRECTED_DATA` only exists once something has run `applycal`, so run this step early (`DATA` only, a WARN in the log notes `CORRECTED_DATA` isn't there yet) and again later once calibration has been applied, for an instant before/after comparison.
* **Per field**: `per_field` (default `true`) gives one plot per field. This is *not* shadeMS's own `--iter-field` - shadeMS always groups/indexes internally by `FIELD_ID` regardless of that flag, so `--iter-field` only changes whether output is split per field or combined at the end, not how much work it takes to get there. Instead this step calls shadeMS once per field (`--field <id>`, no `--iter-field`) for the same total work, but a stall or failure on one field doesn't lose the plots already written for the others - unlike a single `--iter-field` call, which loses everything built up so far.
* Unlike `plotms` (which eMCP has to iterate per-baseline to stay legible), shadeMS rasterises via `datashader`, so by default all baselines/antennas are overlaid in one panel, coloured by correlation (`colour_by`) - no per-baseline panel grid needed.
* The default plot set mirrors eMCP's `make_4plots` (amp/phase vs time and amp/phase vs frequency) plus its `make_uvcov`. Add or remove entries in `plots` freely - anything valid for shadeMS's `--xaxis`/`--yaxis` works (e.g. `chan`, `real`, `imag`). eMCP's elevation-vs-time plot has no equivalent here - elevation isn't an MS column, it needs an ephemeris calculation shadeMS doesn't do. Plots sharing the same `corr`/`field`/`per_field`/`colour_by`-or-not (per column) are batched into a single shadeMS call rather than one call per plot, since shadeMS indexes the MS once per invocation and reuses that for every axis pair given.
* `row_chunk_size`: on a large MS the default can fan out into thousands of concurrent dask tasks/file reads; on a networked filesystem under metadata pressure that can stall on a single stuck request for a very long time rather than erroring - it looks exactly like a hang (all shadeMS threads idle except one blocked in the kernel, e.g. `wchan ceph_mdsc_wait_request` on CephFS - check with `ps -T -p <pid>`). If a run stalls like that, set this to something larger (e.g. `50000`-`100000`) to cut the task count down.
* `max_parallel` is a real wall-clock speedup (each field/column/selection-group is an independent shadeMS call), not just avoiding redundant work. Keep it modest - each shadeMS call already parallelises its own reads internally via dask, and the stalls `row_chunk_size` addresses come from too much concurrent I/O against the same networked filesystem, not too little.

## Expected inputs
* `<project_code>.ms` (or `ms_path` if overridden)
* `<project_code>_msinfo.json` - generated automatically if not already cached

## Expected outputs
* Plots under `outdir` (default `plots/qa`), plus per-call shadeMS logs under `<outdir>/call_logs/`
