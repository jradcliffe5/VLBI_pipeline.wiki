# Preparing and executing the pipeline

In short, to execute the pipeline you should follow these steps (more details for a step are hyperlinked)

1. Make a working folder where you will calibrate these data and clone the github repository (`git clone https://github.com/jradcliffe5/VLBI_pipeline`).
2. Copy the input and parameter files (`vlbi_pipe_inputs.txt` and `vlbi_pipe_params.json`) to that working folder.
3. [Edit the input and parameter files to set the steps you want to execute and the parameters to run those steps with (see XX and the wiki pages on the individual step).](#edit_input) 
4. Make the bash scripts to run the steps using your chosen CASA executable (e.g., `casa --nologger --log2term -c VLBI_pipeline/run_vlbi_pipe.py` for self-contained CASA, or `python VLBI_pipeline/run_vlbi_pipe.py` for the modular CASA i.e., installed through pip)
5. Run the steps using the runfile via `bash vp_runfile.bash`. This should submit all the jobs to the job manager software if you are using one.
6. Repeat 4. and 5. for the next steps until the end. (`run_vlbi_pipe.py` must be run before new steps are executed so that it can make a new runfile).

Finally, please read the [known issues](#Known-caveats-and-issues) before running the pipeline.

## <a name="edit_input">Editing the input and parameter files</a>

The VLBI pipeline takes two input files, the ascii file (`vlbi_pipe_inputs.txt`) that determines the steps that will be conducted, while the json file (`vlbi_pipe_params.json`), determines the detailed parameters. 

### The input file
The input files tells the pipeline which steps to run. A `1` indicates that the step should be run and a `0` for the step not to be run. Remember that you need to set the steps that you have already run to zero when running further steps.

```
### Inputs for the VLBI pipeline ###
## Extra parameters to be set in vlbi_pipe_params.json

parameter_file_path = vlbi_pipe_params.json

## Steps to run ##
prepare_data = 0
import_fitsidi = 0
make_mms = 0
apriori_cal = 0
init_flag = 0
fit_autocorrs = 0
sub_band_delay = 0
bandpass_cal = 0
phase_referencing = 0
apply_target = 0
## Wide-field steps ##
apply_to_all = 0
mssc = 0
```

### The parameter file

With this set, you then need to edit the parameter file (`vlbi_pipe_params.json`) to get the pipeline working. The parameter file is a json file and errors will occur is you use a different datatype e.g., list, float etc. to what is specified in the default setup

The `global` parameters are the most important to set first. Please look at the other wiki pages on how to set the parameters for the other various steps. The behaviour of the global parameters are explained below:

```
"global":{
   "project_code"      :  "eg078d",   # the project code that each data & calibration product will have.
   "cwd"               :  "/Users/",  # the current working directory where all data processing will be done
   "vlbipipe_path"     :  "VLBI_pipeline", # the path to the VLBI_pipeline git repo from the cwd
   "job_manager"       :  "bash",     # Set this to the job manager you wish to use (options bash | pbs | slurm). 
                                      # If you are running on your personal computer then use bash, or if you are using HPC 
                                      # with a job manager then SLURM and PBS Pro are currently supported
   "HPC_project_code"  :  "ASTR1313", # the HPC account used to track the CPU hours
   "default_partition" :  "normal",   # default HPC partition / queue you want to use
   "default_walltime"  :  "10:00:00", # default expected job wall-time 
   "default_nodes"     :     2,       # default number of nodes to use
   "default_cpus"      :    24,       # default number of cpus to use
   "default_mpiprocs"  :    24,       # default number of mpiprocesses (normally ok to set to same as cpus)
   "default_nodetype"  :  "haswell_reg", # default nodetype to use (important generally for PBS pro)
   "email_progress"    :  "", # email address to set job updates
   "mpicasapath"       :  "", # path to mpicasa executable (if casa v5 this should end in mpicasa while casa v6 will be mpirun)
   "casapath"          :  "python", # path to casa executable (if casa v5 then end in casa while casa v6 will be python)
   "singularity"       :  false,    # use singularity to run casa (if so set casapath to singularity container + casa)
   "AOflag_command"    : ["module load chpc/singularity","singularity exec /mnt/lustre/users/jradcliffe/singularity_ims/kern5-dev.simg aoflagger"],
   "wsclean_command"    : ["/Volumes/HD-LXU3/anaconda2/anaconda2/bin/wsclean"],
   "fitsidi_files"     : ["auto"],
   "fitsidi_path"      :  "raw_UV", 
   "refant"            : ["T6","O8","MC","TR","SV","ZC","BD","UR","NT","JB","CM","DA"],
   "fringe_finders"    : ["3C345","DA193"],
   "phase_calibrators" : ["J1241+602","J1234+619"],
   "targets"           : ["HDFC0155"],
   "do_parang"         :  true
```

### Known caveats and issues
Below are some issues you should be aware about so that you can run the pipeline efficiently so please read them.

* The pipeline is currently *not* end-to-end. This is due to the `init_flag` step currently requiring some metadata from the measurement set to produce the bash scripts to control the jobs. This means that, unless `import_fitsidi` has been run, you need to run everything before `init_flag` and then you can run the rest of the pipeline.
* Sometimes the `make_mms` step causes the data to get corrupted and the resultant images are all nans. Not sure why but good to be aware in case you encounter it
* The `apply_to_all` step needs a modification to casampi if you are using bash rather than a job manager (slurm / PBS Pro). Follow the instructions on the (apply_to_all page)[#apply-to-all].
