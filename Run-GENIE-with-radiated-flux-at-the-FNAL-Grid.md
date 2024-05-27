There are a number of scripts available to run GENIE jobs on the FNAL grid. To use them, clone the GENIE MC code locally:
```
 git clone https://github.com/GENIE-MC/Generator.git -b develop/jtena/HEPMCGrid
```
You do not need to compile GENIE to use the scripts, but you do need to setup the $GENIE environmental variable to point to the new `Generator` repository. This environmental variable is used in the scripts.

To submit the jobs in the grid, with a specific flux file and a pre-generated GENIE spline: 
```
python eAScatteringGridSubmitter.py \
--jobs-topdir /pnfs/<group>/scratch/users/<your_user>/<your_folder> \
--total-xsec <xsec_file>.xml \
--config-dir <possible_configuration_dir> \
--probe-list 11 \
--e-ntotevents <N_Events> \
--flux <flux>.root,hradflux \
--e-minenergy-fluxrange <Min_E> \
--e-maxenergy-fluxrange <Max_E> \
--starting-point 4 \
--no-ghep-output \
--gst-output \
--hepmc3-output \
--tune <YOUR GENIE TUNE TO RUN> \
--e-tgt-list <target_Pdg> \
--store-comitinfo \
--subjob-disk 3GB \
--subjob-memory 3GB \
--mainjob-memory 10GB \
--mainjob-disk 10GB \
--git-location https://github.com/sjgardiner/Generator.git \
--git-branch hepmc3 \
--submit-jobs \
```
It is important your `jobs-topdir` directory is in pnfs `scratch` or `persistent`. You can enable a gst and hepmc3 output. Both will be stored in the specified `jobs-topdir` directory. If you did not pre-generate the splines, set the `--starting-point` to 0. For additional details, check the GENIE scripts itself.

Example, e-H 4.325 GeV events with GENIE G18_10a_00_000:
```
python eAScatteringGridSubmitter.py --jobs-topdir /pnfs/genie/scratch/users/jtenavid/GENIE_e4nu_Generations/2024Generation/HepMC3/ --total-xsec /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Splines/G18_10a_Dipole_master_eFreeNucleon.xml --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-config-files/e4nu-GENIE-config --probe-list 11 --e-ntotevents 300000 --flux /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Generation/radflux_H_4325MeV_simc.root,hradflux --e-minenergy-fluxrange 3.4 --e-maxenergy-fluxrange 4.35 --starting-point 4 --no-ghep-output --gst-output --tune G18_10a_00_000 --e-tgt-list 1000010010 --store-comitinfo --subjob-disk 3GB --subjob-memory 3GB --mainjob-memory 10GB --mainjob-disk 10GB --git-location https://github.com/sjgardiner/Generator.git --git-branch hepmc3 --submit-jobs --event-generator-list EMQE --ghepmc3-output
```

You can now use the ```submit_rad_GENIE_gpvm.py``` script to run the full chain. See an example below:

```
python submit_rad_GENIE_gpvm.py --directory /pnfs/genie/scratch/users/jtenavid/GENIE_e4nu_Generations/2024Generation/Analysis/Carbon/2GeV/ --ebeam-energy 2.261 --model vanderhaghen --target 1000060120 --genie-git-location https://github.com/e4nu/Generator-NuHepMC.git --genie-git-branch hepmc3-Q204 --tune GEM21_11a_00_000 --xsec /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Splines/GEM21_11a_Dipole_Q2_04_eNuclei.xml --nevents 100000000 --gst-output --no-ghep-output  --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-config-files/e4nu-GENIE-config/ --event-gen-list EM
```