# Generating the parset automatically (`generate_parset.py`)

Rather than filling in the [global parameters](Home#the-parameter-file) by hand, `generate_parset.py` derives them from the FITS-IDI files and/or the vex schedule. It only needs `astropy`, not CASA.

```
python generate_parset.py -i <directory with the FITS-IDI files> --cwd <directory to reduce the data in>
```

It reads the project code, array, correlator, frequency setup and the full scan list, then works out the reference antenna order (by sensitivity) and which sources are fringe finders, phase calibrators (including check sources) and targets from the structure of the schedule. Phase calibrators serving the same field are written out furthest from the target first, so that a chain of phase reference sources is calibrated inwards towards the science field. Independent target/phase-calibrator pairs are instead put in a single `phase_referencing/select_calibrators` pass, since every caltable is applied to every target with `gainfield=''` - one pass per pair would transfer each pair's solutions onto all the other targets. Everything it cannot infer (HPC settings, CASA paths, solution intervals) is inherited from a template parset - by default the `vlbi_pipe_params.json` shipped with the pipeline - so the result is always complete and runnable.

**Always check the source classification table it prints before running the pipeline.**

## Options

| Flag | Description |
|---|---|
| `-i`, `--idi` | FITS-IDI file, or a directory containing them |
| `-v`, `--vex` | vex/vix schedule file (auto-detected next to the data if omitted) |
| `--no-vex` | ignore any vex file, even if one is found |
| `-o`, `--output` | output parset (default: `vlbi_pipe_params.json`) |
| `-t`, `--template` | parset used for everything that cannot be inferred (default: the one shipped with the pipeline) |
| `--cwd` | working directory the pipeline will run in (default: the current directory) |
| `--project-code` | override the project code found in the data |
| `--email` | override `email_progress` |
| `--job-manager` | override `job_manager` (`slurm`, `pbs` or `bash`) |
| `--fringe-finders` | comma-separated list, overrides the automatic classification |
| `--phase-calibrators` | comma-separated list, overrides the automatic classification |
| `--targets` | comma-separated list, overrides the automatic classification |
| `--max-separation` | maximum separation in degrees for two sources to be considered a phase-referencing pair (default: `10.0`) |
| `--dry-run` | print the parset instead of writing it |

## Sizing the solution intervals from the data (`--estimate-snr`)

With `--estimate-snr` it reads one scan of each calibrator and runs a coarse delay/rate FFT per baseline, which gives the SNR a fringe fit would reach without needing a flux scale or Tsys - correlator amplitudes are already normalised correlation coefficients, so `SNR = rho*sqrt(2*bandwidth*time)`.

```
CALIBRATOR             TIME USED SNR/BASELINE    SNR/ANTENNA    WEAKEST
J0530+1331              4.0 min        382.2          734.1         NT
J1031+7441              1.6 min         28.9           45.9         NT
```

The per-antenna value (every baseline to that antenna combined, as a fringe fit does) is scaled by `sqrt(interval)` and by `sqrt(nspw)` if the spws are combined, and any solution interval in the template that cannot reach `1.5 x min_snr` is lengthened until it can. Intervals the calibrators already support are left untouched, `inf` is never shortened, and if a pass only works with the spws combined then `combine` is set to `spw` for it. A calibrator too weak even for a whole scan with every spw combined is reported as needing in-beam calibration or the [`mssc`](Self-calibration-with-MSSC) step. Costs a few seconds per FITS-IDI file.

By default only the single longest scan of each calibrator is measured. Add `--average-scans` (implies `--estimate-snr`) to measure every scan instead and combine their per-baseline SNRs in quadrature - slower, but the result no longer depends on whichever one scan happened to be picked, so an antenna that was off source (parked, slewing, flagged) for just that scan doesn't drop out of the measurement entirely.

`--tune-cal-types` (implies `--estimate-snr`) also drops self-calibration steps the calibrators cannot solve, amplitude steps first (held to twice the SNR of a phase-only solve). Dropped steps are removed from `cal_type`, `sol_interval`, `combine` and `interp_flagged` together so the lists stay aligned, and at least one step is always kept.

`--estimate-cal-types` (implies `--estimate-snr`) goes further and builds each phase-referencing self-cal sequence from scratch from the measured SNR alone (fringe fit, phase align, then amplitude+phase and a final phase realign where the SNR supports them), instead of pruning the template sequence. Where a measurement exists it overrides `--tune-cal-types` for that pass.

`--coherence-time {auto,measured,estimated}` (default `auto`) controls how the coherence-time ceiling that caps phase-bearing solution intervals is set: `auto` prefers an empirical measurement from raw data (needs `--estimate-snr`) and falls back to the frequency-based rule of thumb wherever no calibrator can support one; `measured` uses only the empirical measurement, leaving the ceiling unbounded wherever it cannot be made; `estimated` always uses the frequency-based rule of thumb and skips the raw-data read entirely.

## Frequency-dependent settings

These are applied whether or not the SNR is measured, from the reference frequency in the data:

* `ionex_options/run` is switched on below 8 GHz and off above, where the ionosphere stops mattering.
* `do_disp_delays` is switched on below 5 GHz for [`sub_band_delay`](Instrumental-delay-calibration). For [`phase_referencing`](Phase-referencing) it additionally requires the weakest calibrator to have SNR to spare, since a dispersive term is another free parameter.
* Any solve carrying phase (`f`, `p`, `ap`, `k`) is capped at a rule-of-thumb tropospheric coherence time of roughly `1000/nu_GHz` seconds - about 10 min at L band, 2 min at X band and 20 s at Q band. Averaging phase past this gains nothing, so when a calibrator is too weak the spws are combined rather than the interval stretched further. Pure amplitude solves are not capped.

## Expected inputs
* FITS-IDI file(s) or a directory containing them (`-i`)
* Optionally, a vex/vix schedule (`-v`, auto-detected next to the data otherwise)
* A template parset (`-t`, defaults to the one shipped with the pipeline)

## Expected outputs
* A complete, runnable `vlbi_pipe_params.json` (or whatever `-o` names), unless `--dry-run` is given, in which case it is printed instead of written
