
# SHIFT implementation in SensCalc
This document is a guide with the steps followed for implementing SHIFT in SensCalc which include all the changes which were done in the SensCalc code (parameters guessed, functions modified etc.).


***

## codes/experiments.nb

In this notebook the facilities and experiments are defined, including their **geometry, materials, luminosity** (or particles in the target for beam dump experiments) and **cross sections**.

We defined a new facility named as "LHC-fixed-target" and a new experiment "SHIFT-muon-chamber" (we assumed no HCAL or ECAL for the moment, only Muon System).  

### Facility parameters

We started modifying the section: **SM particles production cross-sections  at various facilities.** For "LHC-fixed-target" we added cross sections and average multiplicities for various processed based on Pythia calculations for SHIFT with a $E_{CM} = 113$ GeV (the settings used for these calculations also reproduced the results for LHC, SPS... but they may be modified by almost a factor of 2 to see how the limits change).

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

### Geometric variables

In the section: **Implementation of the experiments: geometry and cross-sections**, we added a new subsection **SHIFT@LHC** where we defined the geometry of our experiment.

The first variable set up is **explistshift = {"SHIFT-muon-chamber"}** which is a list of the possible different configurations of the experiment, in our case we defined only one and the name is due to the fact that we took into account only the muon stations for a first easier approach.

We continued defining the following general geometric variables: 
* **DetectorPlaneOrientationExperiment** = "Transverse" (in relation with the beamline)
* **FacilityExperiment** = "LHC-fixed-target"
* **GeometryExperiment** = "Annular cylinder" (it means a cylinder with a cylindric hole inside, basically the form of CMS, this geometry is pre-defined in the framework).

The important distances for the **decay volume** are also defined:
* **zToDecayVolumeExperiment** = 0.01 m (the decay volume starts right next to the p-target collision point, we set 0.01 m for avoiding a bug in the acceptances calculation and because the distance to the detector is large (160 m), but this value can be set lower.
* **dxDecayVolumeExperiment = dyDecayVolumeExperiment** = 0 (because our geometry is not a box neither a cylinder with the detector plane parallel to the beamline)
* **dzDecayVolumeExperiment** = 149.0 m ($\sim$ distance between the collision point and the detector: 160 - 21.6 / 2 = 149.2 m, we also substract 0.2 m to avoid bugs in acceptances calculations but again, this value can be reduced)
* **xToDecayVolumeCenterExperiment = yToDecayVolumeCenterExperiment** = 0 (these are the distances between the beamline and the center of the decay volume, we set them to zero but in reality the beam would be extracted from the beamline to collide into the target at some small transversal distance)
* **RinnerDecayVolumeExperiment** = 0.01 m (to avoid bugs in acceptances calculations)
* **RouterDecayVolumeExperiment** = 10 m (we  asumed a  20  m  diameter, more  than  CMS  whole  diameter  (15 m),but other  values  must  be also checked)
* **DecayVolumeAsDetectorExperiment** = "False" (the decay volume is not a detector)

Then, the **detector** variables are set up:
* **dxDetectorExperiment = dyDetectorExperiment** = 0 (only distinct to zero for box geometries)
* **dzDetectorExperiment** = 21.6 m (length of CMS)
* **xToDetectorCenterExperiment = yToDetectorCenterExperiment** = 0 (transversal coordinates of the center of the detector)
* **zToDetectorCenterExperiment** = 160 m (longitudinal coordinate of the center of the detector)
* **RinnerDetectorExperiment** = 1 m (this value corresponds to the first layers of the endcaps of the muon system. Particles with an $eta=2.4$ would impact these layers and we expect to detect them)
* **RouterDetectorExperiment** = 7.5 m (radious of CMS)

Now we defined the magnet in CMS, as we want to take into account the effect of the magnet in the muon system, which is a residual effect (the muon system is out of the magnet), we will define its parameters in a way that we obtain a mean magnetic field in the whole sistem which corresponds to reality.

* **DipoleMagnetOptionExperiment** = "True" (CMS has a dipole magnet)
* **zMagnetMinExperiment** = 149.2 & **zMagnetMaxExperiment** = 170 .8 (this distances corresponds to the whole length of CMS and are not real for the magnet but we want a mean magnetic field in the whole system)
* **MagneticFieldExperiment** = 1 T (this corresponds to the mean field that we assume. In reality, there are regions with a magnetic field from 0 to 1.8 T depending on the material, so the effect of selecting other values should be checked)

We also set the values for the calorimeter variables:
* **ECALoptionExperiment** = "False" (we assume there is not ECAL)
* **zECALminExperiment** = 0

Finally, we have to choose a plane where the particles should point to be detected, normally the other experiemnts use the final plane of the detector. For SHIFT, a distance near the first layers would be enough to reconstruct the track of a particle, so we used the middle of the deetctor as a conservative first approach, other values should be revised)

* **xLongMuonPlaneExperiment** = xLongMaxDetectorExperiment - 21.6/2 (this is for muons and corresponds to the middle of the detector)
* **xLongNonMuonPlaneExperiment** = xLongMaxDetectorExperiment[exp] - 21.6/2 (the same criteria)

The last variables is the detectable particles in our experiment, we use the main list of particles defined in the framework but eliminating the photon, the long-lived neutral kaon and the neutron (antineutron):
* **DetectablePDGsExperiment** = detectablepdgs - {22., 130., 2112., -2112.}

Being detectablepdgs = {1., -1., 2., -2., 3., -3., 4., -4., 5., -5., 21., -21., 22., 11., -11., 13., -13., 211., -211., 130., 321., -321., 2112., -2112., 2212., -2212.}. Which corresponds to (the ones in cursive are the substracted ones):
> *   the quarks and antiquarks except the top.
> *   the gluon.
> *   _the photon_.
> *   electron (antielectron).
> *   muon(antimuon).
> *   pi charged mesons.
> *   K charged mesons.
> *   _long-lived neutral K_.
> *   _neutron (antineutron)_.
> *   proton(antiproton).

### Cross section variables

* **NPOTexperiment** = $30 \cdot 10^3 \times \sigma$ ppInpbFacility["LHC-fixed-target"] (Which corresponds to 1% of LHC Run4 luminosity)
* **AtargetExperiment** = 1 (atomic number of the target, in our case Hydrogen)
* **CascadeFactorbb = CascadeFactorcc** = 1 (this factors take into account the quarks produced in secondary interactions with the material, setting them to 1 means that there are not quarks produced in secondary interactions. This is not true, but for an estimation pf the exact number of quarks that could be produced in the different materials between traget and detector, a whole simulation of the geometry, including materials would be needed)

***

## Acceptances.nb

This notebook calculates the acceptance for a model of LLP and an experiment. It uses the information defined in the previous notebook.

Firstly, we defined the energy grid, which we supposed to be the same as for LHC (same maximum energy). It sums 3 lists, the first one with some fixed values between 0.005 and 5 (GeV), the second one is generated between 5.5 and 1100 with logarithmically spaced values; and the third one is between 1100 and the maximum energy, also logarithmically spaced.

* **ELLPvaluesFacility["LHC-fixed-target"]** = `Join[{0.005,0.01,0.021,0.05,0.1,0.25,0.5,0.75,1.,1.5,2.,2.5,3.,3.5,4.,4.5,5.},Table[10^ELLP,{ELLP,Log10[5.5],Log10[1000],(Log10[1000]-Log10[5.5])/50}],Table[10^ELLP,{ELLP,Log10[1100.],Log10[EmaxFacility["LHC-fixed-target"]],(Log10[EmaxFacility["LHC-fixed-target"]]-Log10[1100.])/30}]]//N `

The $\theta$ and z grids are atomathically generated as for the rest of the experiments, using the values from codes/experiments.nb.

In the section **Azimuthal acceptance calculations**, the decay volume is calculated using the azimutal acceptance, we had to reduce the Nintegrate (Mathematica numerical integration function) WorkingPrecision (16 decimal digits by default) to 5, because it did not converge, presumably because of the large decay volume.
* `NIntegrate[2*Pi*azacc[th, z]*Sin[th] z^2/Cos[th]^3, {th, thgrid[[1]], thgrid[[-1]]}, {z, zgrid[[1]], zgrid[[-1]]}, WorkingPrecision -> 5] `

In the section **Mass range for the acceptance computation**, we added "LHC-fixed-target" in the same way as LHC for the grid of available masses of Scalars and HNL (for other facilities, a lower upper bound is set because heavier particles can not be produced with the available energy) : 
* **mLLPlist["Scalar"]** = `If[MemberQ[{"LHC","FCC-hh", "LHC-fixed-target"},FacilityGivenExperiment]==False,Select[mLLPlistTemp["Scalar"],#<=5.1&],mLLPlistTemp["Scalar"]]`
* **mLLPlist[LLP]** = `If[MemberQ[{"LHC", "FCC-hh", "LHC-fixed-target"}, FacilityGivenExperiment] == False, Select[mLLPlistTemp[LLP], # <= 5.3 &], mLLPlistTemp[LLP]];, {LLP, {"HNL-mixing-e", "HNL-mixing-mu", "HNL-mixing-tau"}}`

Finally we reduced the value of ivaltest, the number of total simulated decays, for all the experiments to be able to run quickly the notebook:
* **ivaltest**=`If[GivenExperiment=="SHiNESS",10^4,If[GivenExperiment=="SHIFT-muon-chamber",100,100]];`

***

## LLP distribution.nb

This notebook computes the distribution of LLPs depending on (m, $\theta$ ,E).

Firstly, we had to define again a new facility and set its maximum energy:
* **FacilitiesList** = {"FermilabBD","SPS","LHC","FCC-hh","Serpukhov","ESS", "LHC-fixed-target"}
* **EmaxFacility["LHC-fixed-target"]** = 7000 GeV

Then we added "LHC-fixed-target" to the list of beam dump facilities for the calculation of the center of mass energy:
* **EcmFacility[Fac]** = `Sqrt[(EmaxFacility[Fac]+0.938)^2-(EmaxFacility[Fac]^2-0.938^2)],{Fac,{"Serpukhov","SPS","FermilabBD","ESS", "LHC-fixed-target"}}]`

### Fragmentation fractions of quarks into different mesons:
>  Calculated with Pythia for c quarks
*  fctod0["LHC-fixed-target"]= 0.593
*  fctodplus["LHC-fixed-target"]=0.287
*  fctods["LHC-fixed-target"]=0.086
>  Copied for b quarks from SPS
*  fbtobplus["LHC-fixed-target"]=0.4
*  fbtob0["LHC-fixed-target"]=0.4
*  fbtobc["LHC-fixed-target"]=0.

### Parameters of the target nucleus:
* **Mass, A, Z** : `{mnucleus["H"],anucleus["H"],znucleus["H"]}={1.0078,1,1}`
* **Photon absorption cross-sections in pb** : $\sigma \gamma$ Abs["H"] = $10^{-14}$ (approximation obtained from NIST plots)
* **Nucleus-proton cross-section in pb** : `Do[sigmaNucleus[Z]=If[Z=="H",42.5*10^9,53*10^9*anucleus[Z]^0.77],{Z,{"Mo","Fe","C","H"}}]`
* **proton-proton cross-section in pb** : $\sigma$ pp["LHC-fixed-target"] = $42.5 \cdot 10^9$


###  Energy-angle grid for the distribution function :
* **ENlist["LHC-fixed-target"]** = `Join[With[{start = 0.02, end = EmaxFacility["LHC-fixed-target"]},NestWhileList[# + StepEtemp[#] &, start, # <= end &, 1, \[Infinity], -1]], {EmaxFacility["LHC-fixed-target"]}] // N;`. (implemented in the same way as the other experiments)
* **$\mathbf{\theta}$ Nlist["LHC-fixed-target"]** = `SortBy[Partition[Join[\[Theta]NlistTemp, Pi - \[Theta]NlistTemp], 1], 1] // Flatten;`
* **$\mathbf{\theta}$ NlistLight["LHC-fixed-target"] = $\mathbf{\theta}$ NlistB["LHC-fixed-target"]** =  `SortBy[Partition[Join[\[Theta]NlistLightTemp, Pi - \[Theta]NlistLightTemp], 1], 1] // Flatten;`

The $\theta$ grids are defined in the same way as for LHC. $\theta$ NlistTemp is:
* **$\mathbf{\theta}$ NlistTemp** = `Join[{10^-5., 3*10^-5.,(*6*10^-5.,*)6*10^-5., 10^-4., 2*10^-4., 4*10^-4., 6*10^-4., 10^-3., 2*10^-3., 3*10^-3., 4*10^-3., 5*10^-3., 6*10^-3., 8*10^-3., 9*10^-3.}, Table[10^\[Theta]N, {\[Theta]N, Log10[10^-2], Log10[0.5], 0.025}], Table[10^\[Theta]N, {\[Theta]N, Log10[0.52], Log10[1.55], 0.015}], {1.57}];`

This grid is simetric around $\pi/2$, reducing the grid in the backwards direction could be implemented as for SPS.

We also implemented some absent distributions in the same way as they are implemented in other experiments:

* `SimilarParticle["FCC-hh", "Bc"] = SimilarParticle["LHC", "Bc"] = SimilarParticle["SPS", "Bc"] = SimilarParticle["FermilabBD", "Bc"] = SimilarParticle["LHC-fixed-target", "Bc"] = "Bplus";`
* `SimilarParticle["FCC-hh", "B0"] = SimilarParticle["LHC", "B0"] = SimilarParticle["SPS", "B0"] = SimilarParticle["FermilabBD", "B0"] = SimilarParticle["LHC-fixed-target", "B0"] = "Bplus";`
* `SimilarParticle["FCC-hh", "Bs"] = SimilarParticle["LHC", "Bs"] = SimilarParticle["SPS", "Bs"] = SimilarParticle["FermilabBD", "Bs"] = SimilarParticle["LHC-fixed-target", "Bs"] = "Bplus";`
* `SimilarParticle["FCC-hh", "tau"] = SimilarParticle["LHC", "tau"] = SimilarParticle["SPS", "tau"] = SimilarParticle["FermilabBD", "tau"] = SimilarParticle["LHC-fixed-target", "tau"] = "Ds";`

###  Bremsstrahlung parameters :

 * `{pTmaxBrem["FermilabBD"],pTmaxBrem["SPS"],pTmaxBrem["LHC"],pTmaxBrem["FCC-hh"],pTmaxBrem["Serpukhov"],pTmaxBrem["ESS"],pTmaxBrem["LHC-fixed-target"]}={1.,1.,1.,1.,1.,1.,1.};`
 * `{zMinBrem["FermilabBD"],zMinBrem["SPS"],zMinBrem["LHC"],zMinBrem["FCC-hh"],zMinBrem["Serpukhov"],zMinBrem["ESS"],zMinBrem["LHC-fixed-target"]}={0.1,0.1,0.005,0.001,0.1,0.4,0.005};` (same as for LHC)
 * `{zMaxBrem["FermilabBD"],zMaxBrem["SPS"],zMaxBrem["LHC"],zMaxBrem["FCC-hh"],zMaxBrem["Serpukhov"],zMaxBrem["ESS"],zMaxBrem["LHC-fixed-target"]}={0.9,0.95,0.99,0.99,0.9,0.6,0.99};` (same as for LHC)

### Boosting 

We use the same boosting as for SPS and other beam dump experiments:

* `datafinal = BoostedLLPsAngleEnergyData[DataBoosted, mLLP, If[MemberQ[{"LHC", "FCC-hh"}, Facility] == True, 1, 0]];`

### Converting data Log[ $\theta$ ], Log[E] into PDF

* **$\mathbf{\theta}$ listBinning["LHC"] = $\mathbf{\theta}$ listBinning["LHC-fixed-target"]** = `Join[{10^-6., 10^-5.,(*3*10^-5.,6*10^-5.,*)5*10^-5., 10^-4., 3*10^-4., 6*10^-4., 10^-3., 2*10^-3., 4*10^-3., 6*10^-3., 8*10^-3.}, Table[10^\[Theta]N, {\[Theta]N, Log10[10^-2.], Log10[0.5], 0.025}], Table[10^\[Theta]N, {\[Theta]N, Log10[0.52], Log10[1.], 0.015}], Table[10^\[Theta]N, {\[Theta]N, Log10[1.02], Log10[Pi/2], 0.01}], {Pi/2}] // N // DeleteDuplicates // DeveloperToPackedArray;`

We have used the same grid as LHC which starts from $10^{-6}$ and ends in $\pi/2$, we should try with the SPS grid which ends at $\pi$ (because beam dumps are not symmetric so the program may need a grid which covers all the angles instead of duplicating the values from 0 to $pi/2$ ) 

### Chapter: Production via bremsstrahlung: PDF and normalization

We have reduced the WorkingPrecision to 5 decimal

* normdata = `ParallelTable[{mV, NIntegrate[distrbrem[mV, \[Theta]V, EV], {\[Theta]V, 0, \[Theta]maxBrem[Facility]}, {EV, eminbrem, Max[eminbrem, ELLPmaxBrem[Facility, mV, \[Theta]V]]}, WorkingPrecision -> 5]}, {mV, mVminFromBrem, mVmaxFromBrem, (mVmaxFromBrem - mVminFromBrem)/25}];`

### Chapter: Computing the distributions of LLPs

There is an empirical estimate of the angles below which the distribution  ~ $sin (\theta]) df/dE$. We copied this values from SPS as it depends on the type of experiment and $E_{CM}$.

* **$\mathbf{\theta}$ minExtrFacility["LHC-fixed-target", mode]** =` If[StringContainsQ[mode, "Pi0"] || StringContainsQ[mode, "Primakov"] || StringContainsQ[mode, "Eta"] || StringContainsQ[mode, "Rho0"] || StringContainsQ[mode, "Omega"], 0.5*10^-3., 10^-3.]; , {mode, modes}]`

### HNL from W, B, K, $\mu$, $\pi^{\pm}$

Added "LHC-fixed-target". For W and B mixing there were including only LHC and FCC-hh. For K it was only included SPS. For  $\mu$ and $\pi$ charged only ESS was included.


## DP sensitivity.nb

Added "LHC-fixed-target" with the same factor `kfactorNLO = 1.7` as SPS.

* $\sigma$ DrellYanData[Facility_] `:= Block[{},dat = Import[FileNameJoin[{directory["Production weights"], "sigmaDrellYan_DP_" <> Facility <> ".txt"}], "Table"]; MinMaxMassesDrellYan[Facility] = {Min[dat[[All, 1]]], Max[dat[[All, 1]]]}; int[ma_] = If[MinMaxMassesDrellYan[Facility][[1]] <= ma <= MinMaxMassesDrellYan[Facility][[2]], Evaluate[10^(Interpolation[{Log10[#[[1]]], Log10[#[[2]] + 10^-90]} & /@ dat, InterpolationOrder -> 1][Log10[ma]])], 0]; PmotherToLLP[mLLP_, \[Epsilon]2_, "DrellYan", Facility] = If[Facility == "SPS" || Facility == "LHC-fixed-target", kfactorNLO, 1]*\[Epsilon]2*int[mLLP]/\[Sigma]pNucleonInpb[Atarget]]`

## Scalar sensitivity.nb

### Fragmentation fractions

Copied from SPS:

* fbtobplus["LHC-fixed-target"] = 0.4;
* fbtob0["LHC-fixed-target"] = 0.4;
* fbtobs["LHC-fixed-target"] = 0.1; 
* fstokplus["LHC-fixed-target"] = 0.5;
* fstok0l["LHC-fixed-target"] = 0.25;

### Production weights

The same procedure as in SPS for "K-mixing":

* **PmotherToLLP[mLLP_, $\theta$ 2_, BrhToSS_, "K-mixing", "LHC-fixed-target"]** =`\[Theta]2*(fstokplus["LHC-fixed-target"]*intProd["KplustoPiS.dat", mSM["Kplus"], mSM["PiPlus"]] + fstok0l["LHC-fixed-target"]*intProd["K0LtoPiS.dat", mSM["Kplus"], mSM["PiPlus"]]);`


### Cross sections, acceptances
Adapted code including "LHC-fixed-target" in K-mixing.

* **ProbMother["K-mixing"]** = `If[FacilityGivenExperiment == "SPS" || FacilityGivenExperiment == "LHC-fixed-target", fractionDecayInFlightKplusKminus, 0.];`

