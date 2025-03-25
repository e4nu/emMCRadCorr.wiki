The GENIE event generator does not account for radiative effects when simulating electron-nucleus interactions. The emMCRadCorr package provides a way to account for this effect. 

# Instructions to run GENIE with emMCRadCorr in the FNAL GPVM
First, open a container to have the correct enviroment:
```
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash -B /cvmfs,/exp,/nashome,/pnfs/genie,/opt,/run/user,/etc/hostname,/etc/hosts --ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```
Source your GENIE environment:
```
cd /exp/genie/app/jtena/GENIE
source genie_env.sh
```
Notice that the local GENIE version is not necessarily the one to be used to run the sample. It simply uses the submission scripts from the specified repository (with the environmental variables defined in genie_env.sh) to run the GENIE jobs. The submission scripts allow the user to use any version of GENIE.

Now, we are ready to use emMCRadCorr. Clone the repository in your machine. 
```
cd /exp/genie/app/jtena/ ; # Change the user, pick any location within the /exp/genie/app/<USER>/ area
git clone https://github.com/e4nu/e4nuanalysiscode.git ;
source emMCRadCorr_gpvm_env.sh;
mkdir build ;
cd build ;
cmake .. ;
make ;
```

The scripts to run GENIE with radiative corrections are in the `scripts/` directory. The script to use is named `submit_rad_GENIE_gpvm.py`. It deals with all the steps specified in https://arxiv.org/pdf/2409.05736 Section 2. 

The script takes in several inputs. You can print out the whole list of inputs with `python submit_rad_GENIE_gpvm.py -h`. The most important input is to use the correct Generator version (GENIE, others) so that it stores the events in GHEPMC format. For GENIE, it is not the default behaviour. 

The correct GENIE version can be found here: https://github.com/e4nu/Generator-NuHepMC.git. This is forked from S.Gardiner's repository. This work will eventually be merged into GENIE. In the e4nu repository, different branches exist so we can run our events with the correct Q2 cut: 

<img width="261" alt="image" src="https://github.com/user-attachments/assets/2503123b-80a1-48e1-8d55-3c3787c9db73" />

Feel free to add new branches if a new Q2 cut must be used in your analysis. 

In this tutorial example, I want to generate 2.261 GeV electron-Carbon events, using a Q2 cut of 0.4 GeV2. We use the `GEM21_11a_00_000` tune (which uses Susa for QE and MEC models). I will use a pre-computed spline (this script does not handle spline generation) from:
```
/pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Splines/GEM21_11a_Rarita_Q2_04_eNuclei.xml
```
A configuration file is needed to mute the info messages from genie and avoid failed jobs due to large outputs. The maximum real photon emission is set to be 0.2 of the beam energy. This is configurable. The target thickness (in radiation lengths) must be provided, as well as the electron resolution for your detector (for CLAS6 we use 0.001). One can limit the generation to a single process, if needed, with `--event-gen-list`. I will not use it here. If you are not running from the geniegpvms, specify your group using the `--group` option. 

My command would look like this:

```
python submit_rad_GENIE_gpvm.py --genie-git-location https://github.com/e4nu/Generator-NuHepMC.git --genie-git-branch hepmc3-Q2_04 --directory /pnfs/genie/scratch/users/jtenavid/GENIE_e4nu_Generations/2024Generation/Analysis/Carbon/Rad_2GeV/ --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-config-files/e4nu-GENIE-config --ebeam-energy 2.261 --tune GEM21_11a_00_000 --nevents 100000000 --xsec /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Splines/GEM21_11a_Rarita_Q2_04_eNuclei.xml --gst-output --no-ghep-output --target 1000060120 --thickness 0.004183 
```

This command creates a number of files and directories within the specified main directory: 
- `emMCRadCorr_gpvm_env.sh` : used to setup the code in each of the sub-job nodes
- `fnal_dag_submit.fnal` : main file containing the leading job requirements
- `grid_submission.xml` : file containing the jobs to submit in the correct order. This can be edited if the user wants to skip a step. 
- `rad_flux.sh` : computes the flux radiated histogram to be used by GENIE or other event generators. It is recommended to run it locally and edit the `grid_submission.xml` to skip this step. This is specially of interest when you plan to reuse the computed flux. Store the file in persistent to refer to it (`--input-radflux`). 
- `master-routine_validation_01-eScattering/` : contains GENIE events generated with the "radiated" flux (before fully including radiative effects!)
- `radcorr/` :  contains fully radiated events. 

To source the jobs, exit the container and run `source fnal_dag_submit.fnal;`

If it is your first time, you will be asked to authenticate from the browser: 

<img width="571" alt="image" src="https://github.com/user-attachments/assets/8ccd85c3-9b73-4601-b426-df56e8984cb5" />

Click on the link and authenticate using your FNAL services password. 

<img width="948" alt="image" src="https://github.com/user-attachments/assets/0c8e6a3c-daf4-453f-b57b-468f942d1895" />

Now, your jobs are running. To check their status: `jobsub_q -G genie`

NOTE: For some unknown reason, the script stops after each block of parallel jobs. So it is necessary to edit the global file to delete each bunch of parallel jobs to complete the chain...