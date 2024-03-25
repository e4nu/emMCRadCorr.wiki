This instructions provide the users with the tools to compute the radiated electron flux, input for event generators

> For instance, one can radiate a 4.32GeV electron beam on a H CLAS6 target using the following command:

```./radiate_flux --output-file radflux_H_4325MeV_simc.root --target 1000010010 --Emin 3.4 --Emax 4.35 --ebeam 4.325 --rad-model "simc" --resolution 0.0001```

> Where the model "simc" includes external radiation via the method explained in [PhysRevC.64.054610](https://journals.aps.org/prc/abstract/10.1103/PhysRevC.64.054610).
> The expected output is: 
<img width="451" alt="image" src="https://github.com/e4nu/emMCRadCorr/assets/36236227/67e7ddf1-8891-4414-91c1-119d4aec6f9b">

> It is stored in the `radflux_H_4325MeV.root` as `hradflux`.
For bookkeeping, the standard fluxes with high precision are computed and stored here:/pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Generation

- radflux_C_1161MeV.root
- radflux_C_2261MeV.root
- radflux_C_4461MeV.root
