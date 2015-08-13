# Energy loss through target

Energy loss in the target has now been added to the functionality. This is done by TDeDx, which is a stripped down class, based on the ELast.C code from Oakridge, using the Ziegler tables where required. 

This allows us to integrate through the target to take into account the energy dependence of the Coulomb excitation cross-sections. In order to do this, one grabs the data as normal:

> TCLX *myclx = new TCLX();

> myclx->GrabData("DataInput");

Then, rather than going through the standard prepare matrix -> integrate theta route, one uses:

> myclx->PerformCalculationWithELoss(2,5);

Where the first input corresponds to the target thickness in mg/cm<sup>2</sup>, and the second corresponds to the number of steps through the target (this is defaulted to 10). Note that for complex calculations, 10 steps may prove excessive, and this will obviously slow things down (you're effectively doing the calculation multiple times). This function then performs the integration in theta in steps through the target, reducing the energy accordingly with each step. 

The yield functions in TExperiment.h have been altered to take into account this, along with the addition of a new function, PlotCrossSectionLabdE(Int_t,Int_t). The first argument corresponds to the state of interest, the second corresponds to the step through the target you want to look at.

To give an idea of the effect of the energy loss inclusion, the figure below shows the yield assuming no energy loss in red, with the yield accounting for energy loss in blue.

![Energy loss demonstration](http://oi58.tinypic.com/2cz6pg5.jpg)