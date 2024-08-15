
# SHIFT implementation in SensCalc
This document is a guide with the steps followed for implementing SHIFT in SensCalc which include all the changes which were done in the SensCalc code (parameters guessed, functions modified etc.).

## experiments.nb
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

### Geometric parameters

In the section: **Implementation of the experiments: geometry and cross-sections**, we added a new subsection **SHIFT@LHC ** where we defined the geometry of our experiment.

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




