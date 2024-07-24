## Requirements 
An example script to run GENIE with radiative effects at the FNAL grid is available in \url{https://github.com/e4nu/emMCRadCorr/blob/main/scripts/submit_rad_GENIE_gpvm.py}. The requirements are:
1. Have a defined $EMMCRADCORR location ( `source emMCRadCorr_gpvm_env.sh` )
2. Have a defined $GENIE location
These are needed to include the correct code to generate the submission files. 

The code has different input options available which allows you to run the desired radiative corrections. An important option is, `--directory`, which is used to specify the location of the output files. It must be in one of the `pnfs` areas for it to work. 

## Example to run GENIE H(e,e') at 10.6 GeV with radiative effects 
```
python submit_rad_GENIE_gpvm.py --directory /pnfs/genie/scratch/users/jtenavid/GENIE_e4nu_Generations/2024Generation/Radiated/LarryH/ --ebeam-energy 10.6 --model simc --target 1000010010 --eResolution 0.0001 --genie-git-location https://github.com/e4nu/Generator-NuHepMC.git --genie-git-branch hepmc3 --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-config-files/e4nu-GENIE-config --xsec /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Splines/G18_10a_Dipole_master_eFreeNucleon.xml --nevents 10000000 --tune G18_10a_00_000
```

## Expected output
In that directory we expect the following format after running the script.
<img width="783" alt="image" src="https://github.com/user-attachments/assets/06213f9d-d8ba-4f5b-a98b-26c8c24ccab8">

To submit the jobs to the grid, simply `source fnal_dag_submit.fnal`. After this is finished, you should have a `rad_flux.root`, containing the radiated flux used to compute the GENIE events at the interaction vertex, the GENIE events computed with such flux in `master-routine_validation_01-eScattering/`, and the final fully radiated events in `radcorr/`. 

This script can be extended to other submission systems.