# Welcome to the TCLX wiki!

TCLX is a C++ Coulomb excitation code based on the Fortran CLX code written by H. Ower and modified by J. Gerl, using similar syntax and the same methodology. It uses the ROOT and GSL libraries to perform the necessary integrations. 

# Compilation requirements

TCLX requires that the MathMore ROOT libraries are compiled on your machine. These include a number of GSL functions, which simplifies things considerably. Instructions on compilation of ROOT with the MathMore libraries can be found online, [here](https://root.cern.ch/drupal/content/installing-root-source).

In order to successfully compile TCLX, the MathMore libraries must be explicitly loaded on ROOT startup. This can most simply be achieved by adding the lines:
 
`gsystem->Load("libMathMore.so")
gsystem->Load("libMathCore.so")`

to your rootlogon file. 

# Running the TCLX code

TCLX requires a number of inputs from the user in order to be able to calculate Coulomb excitation cross sections. Required information:
Target and projectile A and Z values,
Beam energy (in MeV),
States of interest and associated energies (in MeV), J values and parities,
Transition matrix elements,
Theta range and the steps over which to integrate.


