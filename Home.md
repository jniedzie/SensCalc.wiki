
# SHIFT implementation in SensCalc
This document is a guide with the steps followed for implementing SHIFT in SensCalc which include all the changes which were done in the SensCalc code (parameters guessed, functions modified etc.).

## experiments.nb
In this notebook the facilities and experiments are defined, including their **geometry, materials, luminosity** (or particles in the target for beam dump experiments) and **cross sections**.

We started defining a new facility named as "LHC-fixed-target" and a new experiment "SHIFT-muon-chamber" (we assumed no HCAL or ECAL for the moment, only Muon System).  

### Facility parameters

For "LHC-fixed-target" we added cross sections and average multiplicities for various processed based on Pythia calculations for SHIFT with a $E_{CM} = 113$ GeV (the settings used for these calculations also reproduced the results for LHC, SPS... but they may be modified by almost a factor of 2 to see how the limits change).

 **General cross sections**:

* $\sigma$ ppInPbFacility["LHC-fixed-target"] = $42.5 \times 10^9$  pb
* $\sigma$ ppTobbInpbFacility["LHC-fixed-target"] = $2.878 \times 10^5$ pb
* $\sigma$ ppToccInpbFacility["LHC-fixed-target"] = $3.924 \times 10^7$ pb
* $\sigma$ ppTohInpbFacility["LHC-fixed-target"] = 0
* $\sigma$ ppToWInpbFacility["LHC-fixed-target"] = 1.34

 **Average multiplicities** (fractions per collsion) for light mesons:

* PppTo $\pi$ 0Facility["LHC-fixed-target"] = 12.148
* PppTo $\eta$ Facility["LHC-fixed-target"] = 1.391
* PppTo $\eta$ prFacility["LHC-fixed-target"] = 0.170
* PppTo $\rho$ 0Facility["LHC-fixed-target"] = 1.705
* PppTo $\omega$ Facility["LHC-fixed-target"] = 1.649
* PppToJpsiFacility["LHC-fixed-target"] = 0.00026 
* PppToUpsilonFacility["LHC-fixed-target"] = 0
* PppToPhiFacility["LHC-fixed-target"] = 0.074

Finally we add the **maximum energy available in the facility** wich corresponds to the kinetic energy carried by the proton beam which collides into the target:

* EmaxFacility["LHC-fixed-target"] = 7000 GeV

### Geometry




