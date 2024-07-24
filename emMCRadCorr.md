This code  treats  the incoming electron radiation, the modification of the cross section due to virtual photon emission, and the outgoing electron radiation separately.  The probability of the incoming electron emitting a bremsstrahlung photon depends only on the electron energy and direction.

The main steps to include radiative effects to an external event generator are are:
The procedure is as follows:
1. Given an incident electron flux (typically mono-chromatic), compute the incoming electron radiation and the resulting modified incident electron flux,
2. Generate electron scattering events on the target and processes of interest using your preferred event generator,
3. Store the events in NuHEPMC data format,
4. Use the event kinematics to calculate the appropriate weight to account for vertex and vacuum polarization-polarization effects,
5. Generate the real photon (if any) radiated by the scattered electron,
6. Modify the NuHEPMC event record to include the incoming and outgoing electron radiation and the weight.