# Checking ANTAB files (`check_antab.py`)

`helper_scripts/check_antab.py` is a debugging script that scans an ANTAB file (the Tsys/gaincurve file used by the [`prepare_data`](Preparing-fitsidi-data) step) for some of the most common errors before you feed it into the pipeline.

It currently checks for:
* Errant trailing commas on `POLY` lines
* Tsys placeholder values of `999.9`/`999.0` that should be `-999.9`
* Duplicate antenna (`GAIN`) entries

## Usage
```
python / casa -c check_antab.py -a <antab_file> [-p] [-r <ant1>,<ant2>,...]
```

* `-a <antab_file>` - the ANTAB file to check (required)
* `-p` - also plot the Tsys values against time for each antenna to `<antab_file>_tsys.pdf`, split by spectral window/polarisation
* `-r <ant1>,<ant2>,...` - for the given antenna(s), write out `<antab_file>.edited` with their Tsys values replaced by `1.0` (useful when an antenna's Tsys values are unreliable and you'd rather calibrate its amplitudes from nominal DPFUs instead - see `data/expected_dpfu.json`)

Any errors found are printed to the CASA log; if none are found, you're told the file looks ok to proceed with. This is a heuristic check, not exhaustive - if you hit an ANTAB-related failure later in the pipeline that wasn't caught here, please raise an issue.
