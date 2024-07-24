Welcome to the emMCRadCorr wiki!

The main steps to include radiative corrections to an external event generation are are:
The procedure is as follows:
1. Given an incident electron flux (typically mono-chromatic), compute the incoming electron radiation and the resulting modified incident electron flux,
2. Generate electron scattering events on the target and processes of interest using your preferred event generator,
3. Store the events in \texttt{NuHEPMC} data format,
4. Use the event kinematics to calculate the appropriate weight to account for vertex and vacuum polarization-polarization effects,
5. Generate the real photon (if any) radiated by the scattered electron,
6. Modify the \texttt{NuHEPMC} event record to include the incoming and outgoing electron radiation and the weight.