<!--
<script type="text/x-mathjax-config">
  MathJax.Hub.Config({
    tex2jax: {inlineMath: [['$','$'], ['\\(','\\)']]}
  });
</script>
<script type="text/javascript" async
 src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/MathJax.js?config=TeX-MML-AM_CHTML">
</script>
-->

# SHIFT implementation in SensCalc

This document details all the modifications made to the SensCalc code for implementing the SHIFT@LHC setup, including the parameters selected and the functions altered. The document is organized into sections, with each section explaining the specific changes made to the corresponding SensCalc notebook. To fully comprehend these changes, it is recommended to first review the SensCalc documentation, as well as the report from this work, which is available in [https://github.com/jniedzie/SensCalc/blob/devel_alberto/Martinez_Armas_Alberto_report2024.pdf](https://github.com/jniedzie/SensCalc/blob/devel_alberto/Martinez_Armas_Alberto_report2024.pdf)


***

## codes/experiments.nb

In this notebook, the facilities and experiments are defined, including their **geometry, materials, luminosity** (or particles in the target for beam dump experiments), and **cross sections**.

We defined a new facility named "LHC-fixed-target" and a new experiment called "SHIFT-muon-chamber" (we assumed no HCAL or ECAL for the moment, only Muon System).  

### Facility parameters

We started modifying the section: **SM particles production cross-sections at various facilities.** For "LHC-fixed-target" we added cross sections and average multiplicities for various processes based on Pythia calculations for SHIFT with a $E_{CM} = 113$ GeV (the settings used for these calculations also reproduced the results for LHC, SPS... but they may be modified by almost a factor of 2 to see how the limits change).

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


Apart from the ones listed, there were also defined:

* AtargetExperiment = 1 (Atomic number of the target element)
* CascadeFactorbb = 1; CascadeFactorcc = 1

There is also defined the number of protons on target "NPOTexperiment", which represents the effective number of protons that are directed onto the fixed target over a period of time. It is calculated internally assuming 1\% of the HL-LHC luminosity would be collected by SHIFT:

$$
\text{NPOT} = \text{luminosity} \times \text{cross section} = \frac{1}{100}\cdot \text{LHChighLumi} \times \sigma \text{ppInpbFacility} = 1.275 \cdot 10^{15}
$$

Finally, we add the **maximum energy available in the facility** which corresponds to the kinetic energy carried by the proton beam which collides into the target and is used to calculate the center of mass energy.:

* EmaxFacility["LHC-fixed-target"] = 7000 GeV

### Geometric variables

In the section: **Implementation of the experiments: geometry and cross-sections**, we added a new subsection **SHIFT@LHC** where we defined the geometry of our experiment. In our approach we decided to define three different modes to overcome the limitation of SensCalc regarding the stopping power of the material:

* **"SHIFT-empty-decay-volume"**: This was the first attempt at implementing SHIFT, and we kept it as a reference, best-case scenario, despite not being realistic. In this mode, it is assumed that all the products from the LLPs that decay inside the decay volume, which starts just after the target and ends just before the detector, can reach the detector (i.e., if the decay volume was empty, while in reality there is material between the target and detector).

* **"SHIFT-muon"**: In this mode, the full decay volume is kept, as in the previous mode, but the particles detected can only be muons with at least $E> 20\,$ GeV (we assume that muons with such energy can transverse the material).

* **"SHIFT-non-muon"**: In this mode, we kept all the other detectable particles except muons, but we modified the decay volume to a 5 m length cavern in front of CMS (so we assume that any particle which decays  outside of the cavern is undetectable). We also implemented an $E > 2\,$ GeV requirement to account for the minimum energy needed to detect a particle in CMS. While this threshold is somewhat conservative, it ensures that the detection criteria are effective for various charged particles.

We continued defining the following general geometric variables:
* **DetectorPlaneOrientationExperiment** = "Transverse" (relative to the beamline)
* **FacilityExperiment** = "LHC-fixed-target"
* **GeometryExperiment** = "Annular cylinder" (a cylinder with a cylindric hole inside, basically the form of CMS, this geometry is pre-defined in the framework).

The important distances for the **decay volume** are also defined:
* **zToDecayVolumeExperiment** = 
     +   "SHIFT-empty-decay-volume" and "SHIFT-muon" : 0.0001 m (the decay volume starts right next to the p-target collision point, but we set 0.0001 m to avoid a bug in the acceptances calculation).
     +  "SHIFT-non-muon" = 144.2 m (which corresponds to the distance 5 m before the beginning of CMS).
* **dxDecayVolumeExperiment = dyDecayVolumeExperiment** : 0 (because our geometry is not a box nor a cylinder with the detector plane parallel to the beamline)
* **dzDecayVolumeExperiment** = 149.0 m ($\sim$ distance between the collision point and the detector, subtracting half the size of CMS: 160 - 21.6 / 2 = 149.2 m. We also subtract 0.2 m to avoid bugs in acceptances calculations - this value can be reduced)
* **xToDecayVolumeCenterExperiment = yToDecayVolumeCenterExperiment** = 0 (these are the distances between the beamline and the center of the decay volume, we set them to zero but in reality, the beam would collide at the target at some small transversal distance)
* **RinnerDecayVolumeExperiment** = 0.01 m (to avoid bugs in acceptances calculations)
* **RouterDecayVolumeExperiment** = 10 m (we assumed a  20  m  diameter, more  than  CMS  whole  diameter  of 15 m - other  values  to be checked)
* **DecayVolumeAsDetectorExperiment** = "False" (the decay volume is not a detector)

Then, the **detector** variables are set up:
* **dxDetectorExperiment = dyDetectorExperiment** = 0 (only distinct to zero for box geometries)
* **dzDetectorExperiment** = 21.6 m (length of CMS)
* **xToDetectorCenterExperiment = yToDetectorCenterExperiment** = 0 (transversal coordinates of the center of the detector)
* **zToDetectorCenterExperiment** = 160 m (longitudinal coordinate of the center of the detector)
* **RinnerDetectorExperiment** = 1 m (this value corresponds to the innermost layers of the endcaps of the muon system. Particles with an $eta=2.4$ would impact these layers and we expect to detect them)
* **RouterDetectorExperiment** = 7.5 m (radius of CMS)

Next, we define the magnetic field of CMS. The muon system is outside of the magnet, thus the mean magnetic field in this region is smaller than for the tracker/calorimeters.

* **DipoleMagnetOptionExperiment** = "True" (CMS has a dipole magnet)
* **zMagnetMinExperiment** = 149.2 & **zMagnetMaxExperiment** = 170 .8 (these distances correspond to the whole length of CMS and are not real for the magnet but we want a mean magnetic field in the whole system)
* **MagneticFieldExperiment** = 1 T (this corresponds to the mean field we assume. In reality, there are regions with a magnetic field from 0 to 1.8 T depending on the material, so the effect of selecting other values should be checked and later full simulation should be used)

We also assume there is no ECAL:
* **ECALoptionExperiment** = "False"
* **zECALminExperiment** = 0

Finally, we have to choose a plane where the particles should point to be detected. Other experiments use the final plane of the detector. For SHIFT, a distance near the first layers would be enough to reconstruct the track of a particle, so we used the middle of the detector as a conservative first approach - other values should be revised).

* **xLongMuonPlaneExperiment** = xLongMaxDetectorExperiment - 21.6/2 (this is for muons and corresponds to the middle of the detector)
* **xLongNonMuonPlaneExperiment** = xLongMaxDetectorExperiment[exp] - 21.6/2 (the same criteria)

The last variables are the detectable particles in our experiment - we use the main list of particles defined in the framework but eliminate the photon, the long-lived neutral kaon, and the neutron (antineutron):
* **DetectablePDGsExperiment** = detectablepdgs - {22., 130., 2112., -2112.}

Being detectablepdgs = {1., -1., 2., -2., 3., -3., 4., -4., 5., -5., 21., -21., 22., 11., -11., 13., -13., 211., -211., 130., 321., -321., 2112., -2112., 2212., -2212.}. Which corresponds to (the ones in cursive are the subtracted ones):
> *   the quarks and antiquarks except for the top.
> *   the gluon.
> *   _the photon_.
> *   electron (antielectron).
> *   muon(antimuon).
> *   pi charged mesons.
> *   K charged mesons.
> *   _long-lived neutral K_.
> *   _neutron (antineutron)_.
> *   proton(antiproton).

### Cross-section variables

* **NPOTexperiment** = $30 \cdot 10^3 \times \sigma$ ppInpbFacility["LHC-fixed-target"] (Which corresponds to 1% of HL-LHC luminosity)
* **AtargetExperiment** = 1 (atomic number of the target, in our case Hydrogen)
* **CascadeFactorbb = CascadeFactorcc** = 1 (these factors take into account the quarks produced in secondary interactions with the material - setting them to 1 means that there are no quarks produced in secondary interactions. This is not true, but for an estimation of the exact number of quarks that could be produced in the different materials between the target and detector, a whole simulation of the geometry, including materials would be needed)

***

## Acceptances.nb

This notebook calculates the acceptance for a model of LLP and an experiment. It uses the information defined in the previous notebook.

Firstly, we defined the energy grid, which we supposed to be the same as for LHC (same maximum energy). It sums 3 lists, the first one with fixed values between 0.005 and 5 GeV, the second one is generated between 5.5 and 1100 with logarithmically spaced values, and the third one is between 1100 and the maximum energy, also logarithmically spaced.

* **ELLPvaluesFacility["LHC-fixed-target"]** = 
```
Join[{0.005,0.01,0.021,0.05,0.1,0.25,0.5,0.75,1.,1.5,2.,2.5,3.,3.5,4.,4.5,5.},
Table[10^ELLP,{ELLP,Log10[5.5],Log10[1000],(Log10[1000]-Log10[5.5])/50}],
Table[10^ELLP,{ELLP,Log10[1100.],Log10[EmaxFacility["LHC-fixed-target"]],(Log10[EmaxFacility["LHC-fixed-target"]]-Log10[1100.])/30}]]//N
```

The $\theta$ and z grids are automatically generated as for the rest of the experiments, using the values from codes/experiments.nb.

In the section **Azimuthal acceptance calculations**, the decay volume is calculated using the azimuthal acceptance. We had to reduce the Nintegrate (Mathematica numerical integration function) WorkingPrecision (16 decimal digits by default) to 5, because it did not converge, presumably because of the large decay volume.
* `NIntegrate[2*Pi*azacc[th, z]*Sin[th] z^2/Cos[th]^3, {th, thgrid[[1]], thgrid[[-1]]}, {z, zgrid[[1]], zgrid[[-1]]}, WorkingPrecision -> 5] `

In the section **Mass range for the acceptance computation**, we added "LHC-fixed-target" in the same way as LHC for the grid of available masses of Scalars and HNL (for other facilities, a lower upper bound is set because heavier particles can not be produced with the available energy) : 
* **mLLPlist["Scalar"]** = `If[MemberQ[{"LHC","FCC-hh", "LHC-fixed-target"},FacilityGivenExperiment]==False,Select[mLLPlistTemp["Scalar"],#<=5.1&],mLLPlistTemp["Scalar"]]`
* **mLLPlist[LLP]** = `If[MemberQ[{"LHC", "FCC-hh", "LHC-fixed-target"}, FacilityGivenExperiment] == False, Select[mLLPlistTemp[LLP], # <= 5.3 &], mLLPlistTemp[LLP]];, {LLP, {"HNL-mixing-e", "HNL-mixing-mu", "HNL-mixing-tau"}}`

Finally, we reduced the value of "ivaltest" (the number of total simulated decays) for all the experiments to be able to run the notebook quickly. This value should be increased again for the final results to XXX to achieve reasonable precision.
* **ivaltest**=`If[GivenExperiment=="SHiNESS",10^4,If[GivenExperiment=="SHIFT-muon-chamber",100,100]];`

***

## LLP distribution.nb

This notebook computes the distribution of LLPs depending on (m, $\theta$ ,E).

Firstly, we had to define again a new facility and set its maximum energy:
* **FacilitiesList** = `{"FermilabBD","SPS","LHC","FCC-hh","Serpukhov","ESS", "LHC-fixed-target"}`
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

The $\theta$ grids are defined in the same way as for SPS, denser in the forward direction:
* **$\mathbf{\theta}$ Nlist** = **$\mathbf{\theta}$ NlistLight** =
```
Join[{10^-5., 5*10^-5., 10^-4., 3*10^-4., 6*10^-4., 10^-3., 2*10^-3., 4*10^-3., 6*10^-3., 8*10^-3.}, Table[10^\[Theta]N, {\[Theta]N, Log10[10^-2], Log10[0.8], 0.05}], {0.85, 0.95, 1.05, 1.2, 1.4, 1.6, 1.9, 2.2, 2.4, 2.7, 3.,Pi}] // N;
```


We also implement particles in the same way as they are implemented in other experiments:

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

* ** $\mathbf{\theta}$ listBinning["LHC-fixed-target"]** = `Join[{10^-6., 10^-5.,(*3*10^-5.,6*10^-5.,*), 10^-4., 5*10^-4., 10^-3., 2*10^-3., 4*10^-3., 6*10^-3., 8*10^-3.}, Table[10^\[Theta]N, {\[Theta]N, Log10[10^-2], Log10[0.5], 0.025}], Table[10^\[Theta]N, {\[Theta]N, Log10[0.52], Log10[Pi], 0.015}], {Pi}] // N // DeleteDuplicates // Developer`ToPackedArray;`

We have used the same grid as SPS which starts from $10^{-6}$ and ends in $\pi$, but it is denser in the forward direction.

### Chapter: Production via bremsstrahlung: PDF and normalization

We have reduced the WorkingPrecision to 5 decimal

* normdata = 
```
ParallelTable[{mV, 
NIntegrate[distrbrem[mV, \[Theta]V, EV], {\[Theta]V, 0, \[Theta]maxBrem[Facility]}, 
{EV, eminbrem, Max[eminbrem, ELLPmaxBrem[Facility, mV, \[Theta]V]]}, WorkingPrecision -> 5]}, 
{mV, mVminFromBrem, mVmaxFromBrem, (mVmaxFromBrem - mVminFromBrem)/25}];
```

### Chapter: Computing the distributions of LLPs

There is an empirical estimate of the angles below which the distribution is ~ $sin (\theta) df/dE$. We copied these values from SPS as it depends on the type of experiment and $E_{CM}$.

* **$\mathbf{\theta}$ minExtrFacility["LHC-fixed-target", mode]** =` If[StringContainsQ[mode, "Pi0"] || StringContainsQ[mode, "Primakov"] || StringContainsQ[mode, "Eta"] || StringContainsQ[mode, "Rho0"] || StringContainsQ[mode, "Omega"], 0.5*10^-3., 10^-3.]; , {mode, modes}]`

### HNL from W, B, K, $\mu$, $\pi^{\pm}$

Added "LHC-fixed-target". For W and B mixing only LHC and FCC-hh were included. For K only SPS was included. For $\mu$ and $\pi$ charged only ESS was included.


## DP sensitivity.nb

Added "LHC-fixed-target" with the same factor `kfactorNLO = 1` as LHC, because it has only been calculated for SPS and there is not a good estimation for our experiment.

* $\sigma$ DrellYanData[Facility_] 
```
:= Block[{},dat = Import[FileNameJoin[{directory["Production weights"], "sigmaDrellYan_DP_" <> Facility <> ".txt"}], "Table"];
MinMaxMassesDrellYan[Facility] = {Min[dat[[All, 1]]], Max[dat[[All, 1]]]}; 
int[ma_] = If[MinMaxMassesDrellYan[Facility][[1]] <= ma <= MinMaxMassesDrellYan[Facility][[2]], Evaluate[10^(Interpolation[{Log10[#[[1]]], Log10[#[[2]] + 10^-90]} & /@ dat, InterpolationOrder -> 1][Log10[ma]])], 0]; 
PmotherToLLP[mLLP_, \[Epsilon]2_, "DrellYan", Facility] = If[Facility == "SPS", kfactorNLO, 1]*\[Epsilon]2*int[mLLP]/\[Sigma]pNucleonInpb[Atarget]]
```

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

* **PmotherToLLP[mLLP_, $\theta$ 2_, BrhToSS_, "K-mixing", "LHC-fixed-target"]** =
```
\[Theta]2*(fstokplus["LHC-fixed-target"]*intProd["KplustoPiS.dat", mSM["Kplus"], mSM["PiPlus"]] + 
fstok0l["LHC-fixed-target"]*intProd["K0LtoPiS.dat", mSM["Kplus"], mSM["PiPlus"]]);
```


### Cross sections, acceptances
Adapted code including "LHC-fixed-target" in K-mixing.

* **ProbMother["K-mixing"]** = `If[FacilityGivenExperiment == "SPS" || FacilityGivenExperiment == "LHC-fixed-target", fractionDecayInFlightKplusKminus, 0.];`

