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
source emMCRadCorr_gpvm_env.sh ;
```

The scripts to run GENIE with radiative corrections are in the `scripts/` directory. The script to use is named `submit_rad_GENIE_gpvm.py`. It deals with all the steps specified in https://arxiv.org/pdf/2409.05736 Section 2. 
