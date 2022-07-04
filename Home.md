# Introduction
Welcome to the VPIPE wiki! This wiki outlines how to use the VLBI pipeline built by Jack Radcliffe. If you have any issues with the code feel free to create and issue or generate a pull request. This pipeline was built mostly by me so mistakes are probably there!

The wiki is designed to explain and guide the user through the steps conducted by the pipeline. Each step has a page to itself and you can use this page to get to these. This will give you help in completing the parameter file. This home page provides an overview of the pipeline and includes some future directions. Currently (as of 04-07-2022), the pipeline has been tested on continuum data sets from the European VLBI Network (EVN), Very Long Baseline Array (VLBA) and the Long Baseline Array (LBA), however, it can easily be adapted for other arrays. 

The pipeline was built to accommodate the many large VLBI data sets on the horizon along with promoting and transitioning VLBI data processing from AIPS to CASA. This pipeline includes some wide-field VLBI specialist codes such as primary beam correction, the casting of calibration solutions to multiple phase centres and multi-source self-calibration. 

# Executing the pipeline

To start, I recommend learning how to execute the pipeline and what input files are required for execution. 

[Preparing and executing the pipeline](Preparing%20and%20executing%20the%20pipeline)

# Setting the correct parameters for each step
This section outlines the steps in order of execution and you can visit each of these pages on how to input the correct parameters. 

Now that you know the ropes, follow the upcoming pages so you can set the appropriate parameters (in `vlbi_pipe_params.json`) and calibrate your VLBI data. Note that the brackets corresponds to the step within the `vlbi_pipe_inputs.txt` file. For the first time, it is **recommended** to run each step individually.

*Standard VLBI steps*

0. [Preparing fitsidi data - EVN/LBA only (`prepare_data`)](Preparing%20fitsidi%20data) 
1. [Import fitsidi data to CASA measurement set (`import_fitsidi`)]((Importing%20fitsidi%20data))
2. [Parallelise calibration using multi-MS (`make_mms`)](Parallelise%20calibration%20using%20MMS)
3. [Derive a-priori calibration products (`apriori_cal`)](Derive%20a-priori%20calibration%20products) 
4. [Flag RFI and other unwanted/bad data (`init_flag`)](`Flagging%20the%20data`)
5. [Scalar bandpass correction using autocorrelations (`fit_autocorrs`)](Scalar%20bandpass%20correction) 
6. [Instrumental / sub-band delay calibration (`sub_band_delay`)](Instrumental%20delay%20calibration) 
7. [Bandpass calibration (`bandpass_cal`)](Bandpass%20calibration)
8. [Multi-band delay and phase referencing (`phase_referencing`)](Phase%20referencing) 
9. [Apply solutions to target (`apply_target`)](Apply%20solutions%20to%20target)

*Wide-field steps*

10. [Apply calibration to all targets (`apply_to_all`)](Apply%20to%20all%20targets)
11. (**experimental**) [Target self-calibration using MSSC  (`mssc`)](Self-calibration%20with%20MSSC) 

# Additional Scripts
The pipeline also comes with some additional scripts that can help you obtain better results from the pipeline. Please follow the links for information on the codes:

* [copy_ms_pols.py](copying%20polarisations) - copies one polarisation to the other, useful as CASA cannot deal with single pols 