# Fixing casampi to work with the `bash` job manager

A problem was found when trying to calibrate multiple phase centres at once using `casampi`. This was found to be due to a cyclical dependency which causes the job to hang. In order to fix this, you must follow the upcoming steps. 

**You must do this only before you run `apply_to_all` otherwise all the previous steps using MMS/casampi will hang** If you wish to conduct / run / re-run previous steps in the pipeline then follow the instructions at the end.

1. Find the location of the `casampi/private` folder within the CASA distribution. 
	* For modular CASA, I found it here `<path to CASA virtual environment>/casa6.5/lib/python3.8/site-packages/casampi/`
	* In the self-contained version it is here `<path to CASA>/casa-6.5.0-15-py3.8/lib/py/lib/python3.8/site-packages/casampi/private`
2. Copy the `MPICommandServer_vpipe.py` to the `private` folder within the `casampi` module/folder
3. Edit line 14: `vpipe_path = '/Users/jackradcliffe/Documents/BD228L/VLBI_pipeline'` of the `MPICommandServer_vpipe.py` you just copied to include the path to your VLBI pipeline instance.
4. Edit line 136 of `server_run.py` within the `casampi/private` folder so that it reads `from . import MPICommandServer_vpipe as MPICS`

Viola. This should fix the issue. If you find that the task still hangs (i.e., you don't see measurement sets being produced), please open a github issue and I will try to get back to you.

### Reverting the changes to previous steps can be run again

If you want to re-run previous steps or a new instance of the pipeline using this version of CASA then you need to revert the previous steps. The best way is to simply to do the following:

1. Edit line 136 of `server_run.py` within the `casampi/private` folder so that it reads `from . import MPICommandServer as MPICS`