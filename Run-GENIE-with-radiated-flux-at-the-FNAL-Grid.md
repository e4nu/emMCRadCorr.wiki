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
gevgen -p 11 -n 4 -e 3.4,4.35 -f /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Generation/radflux_H_4325MeV_simc.root,hradflux -t 1000010010 -r 1110000100100 --seed 1210931039 --cross-sections /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Splines/G18_10a_Dipole_master_eFreeNucleon.xml --event-generator-list EMQE --tune G18_10a_00_000 -o my_events.ghep.root,ghep,my_events.hepmc3,hepmc3
```