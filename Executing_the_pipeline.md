# Preparing and executing the pipeline
## Making the input files

The first thing that should be done is to set the input parameters. The VLBI pipeline takes two input files, the ascii file (`vlbi_pipe_inputs.txt`) that determines the steps that will be conducted, while the json file (`vlbi_pipe_params.json`), determines the detailed parameters. These can be renamed and put wherever you like though. Details on how to input parameters for each section are on their appropriate page. 

To prepare the pipeline you need to set the `vlbi_pipe_inputs.txt` file. This is copied below with some comments for each input (denoted by '#'):

```
### Inputs for the VLBI pipeline ###
## Extra parameters to be set in vlbi_pipe_params.json


parameter_file = VLBI_pipeline/vlbi_pipe_params.json # This needs to be set to the path of the parameter file
make_scripts = True                                  # if True, this generates the necessary bash scripts to run the pipeline
run_jobs = True                                      # if True, this generates the runfile (`vp_runfile.bash`) which executes all steps denoted with 1

## Steps to run ## 1 = run, 0 = don't run
prepare_EVN = 0
import_fitsidi = 0
make_mms = 0
apriori_cal = 1
init_flag = 1
fit_autocorrs = 0
sub_band_delay = 1
bandpass_cal = 1
phase_referencing = 1
apply_target = 0
primary_beam_correction = 0
```

### The parameter file

With this set, you then need to edit the parameter file (`vlbi_pipe_params.json`) to get the pipeline working. The parameter file is a json file and errors will occur is you use a different datatype e.g. list, float etc. to what is specified in the default setup

The `global` parameters are the most important to set first. Please look at the other wiki pages on how to set the parameters for the other various steps. The behaviour of the global parameters are explained below:

```
    "global":{
        "project_code"      :  "eg078d",   # the project code that each data & calibration product will have.
        "cwd"               :  "/Users/",  # the current working directory where all data processing will be done
        "vlbipipe_path"     :  "VLBI_pipeline", # the path to the VLBI_pipeline git repo
        "job_manager"       :  "bash",     # Set this to the job manager you wish to use (options bash | pbs | slurm). If you are running on your personal computer then use bash, or if you are using HPC with a job manager then SLURM and PBS Pro are currently supported
        "HPC_project_code"  :  "ASTR1313", # the HPC account used to track the CPU hours
        "default_partition" :  "normal",   # default HPC partition / queue you want to use
        "default_walltime"  :  "10:00:00", # default expected job time 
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

