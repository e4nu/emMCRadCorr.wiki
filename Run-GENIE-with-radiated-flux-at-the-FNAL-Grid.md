An example script to run GENIE with radiative effects at the FNAL grid is available in \url{https://github.com/e4nu/emMCRadCorr/blob/main/scripts/submit_rad_GENIE_gpvm.py}. The requirements are:
1. Have a defined $EMMCRADCORR location ( `source emMCRadCorr_gpvm_env.sh` )
2. Have a defined $GENIE location
These are needed to include the correct code to generate the submission files. 

The code has different input options available which allows you to run the desired radiative corrections. An important option is, `--directory`, which is used to specify the location of the output files. In that directory we expect the following format after running the script.
<img width="783" alt="image" src="https://github.com/user-attachments/assets/06213f9d-d8ba-4f5b-a98b-26c8c24ccab8">

To submit the jobs to the grid, simply `source fnal_dag_submit.fnal`. After this is finished, you should have a `rad_flux.root`, containing the radiated flux used to compute the GENIE events at the interaction vertex, the GENIE events computed with such flux in `master-routine_validation_01-eScattering/`, and the final fully radiated events in `radcorr/`. 

This script can be extended to other submission systems.