# Welcome to the TCLX wiki!

TCLX is a C++ Coulomb excitation code based on the Fortran CLX code (written by H. Ower and modified by J. Gerl), using similar syntax and the same methodology. It uses the ROOT and GSL libraries to perform the necessary integrations. 

# Compilation requirements

TCLX requires that the MathMore ROOT libraries are compiled on your machine. These include a number of GSL functions, which simplifies things considerably. Instructions on compilation of ROOT with the MathMore libraries can be found online, [here](https://root.cern.ch/drupal/content/installing-root-source).

In order to compile the TCLX libraries, use the makefile. This has been shamelessly modified from the [GRSISort](https://github.com/GRIFFINCollaboration/GRSISort) makefile, and hence looks very similar.

Once the libTCLX.so library has been compiled, one can simply load it in ROOT:
> .L libTCLX.so 

Or alternatively in your rootlogon file.

# Running the TCLX code

TCLX requires a number of inputs from the user in order to be able to calculate Coulomb excitation cross sections. Required information:
Target and projectile A and Z values,
Beam energy (in MeV),
States of interest and associated energies (in MeV), J values and parities,
Transition matrix elements,
Theta range and the steps over which to integrate.


