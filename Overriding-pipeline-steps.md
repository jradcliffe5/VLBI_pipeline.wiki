# Overriding which steps run (`--steps` / `set_pipeline_steps.py`)

Normally, which steps `run_vlbi_pipe.py` builds job scripts for is controlled by hand-editing the `0`/`1` flags in the [`## Steps to run ##` block](Home#the-input-file) of `vlbi_pipe_inputs.txt`. Two additions make this easier when you're frequently switching which steps are active.

## `--steps` (transient, no file edits)

`run_vlbi_pipe.py` accepts an optional `--steps` argument after the inputs file. Steps named after it are treated as `1`; every other step is treated as `0` **for that invocation only** - `vlbi_pipe_inputs.txt` on disk is never modified, so a plain re-run without `--steps` goes back to reading the file's own flags.

```
python / casa -c run_vlbi_pipe.py vlbi_pipe_inputs.txt --steps bandpass_cal phase_referencing
```

Two aliases are accepted anywhere a step name is:
* `all` - every step
* `phaseref` - every step except the wide-field `apply_to_all` and `mssc` steps

```
python run_vlbi_pipe.py vlbi_pipe_inputs.txt --steps phaseref
python run_vlbi_pipe.py vlbi_pipe_inputs.txt --steps all
```

Aliases and individual step names can be combined and are deduplicated (e.g. `--steps phaseref qa` is the same as `--steps phaseref`, since `qa` is already included). An unknown step/alias name exits immediately with the list of valid choices, rather than silently doing nothing.

## `set_pipeline_steps.py` (persists to the inputs file)

If you'd rather the change stick - e.g. so `vlbi_pipe_inputs.txt` itself records what a given run was configured to do, or so you can hand it off to someone else - use `helper_scripts/set_pipeline_steps.py` instead. It edits the file in place, only touching the value on each step's line (comments, spacing and every other line are left untouched).

```
./set_pipeline_steps.py vlbi_pipe_inputs.txt --list
./set_pipeline_steps.py vlbi_pipe_inputs.txt --only bandpass_cal phase_referencing
./set_pipeline_steps.py vlbi_pipe_inputs.txt --on qa --off phase_referencing
./set_pipeline_steps.py vlbi_pipe_inputs.txt --only phaseref
```

* `--list` - print the current value of every step and exit
* `--only STEP [STEP ...]` - set exactly these steps (or aliases) to `1`, everything else to `0`
* `--on STEP [STEP ...]` / `--off STEP [STEP ...]` - flip specific steps, leaving the rest exactly as they are
* Defaults to `./vlbi_pipe_inputs.txt` if no file is given
* Accepts the same `all` / `phaseref` aliases as `--steps` above

Both `STEP_KEYS` lists (in `run_vlbi_pipe.py` and `set_pipeline_steps.py`) are kept in sync by hand - if a step is ever renamed or a new one added to the pipeline, update both.
