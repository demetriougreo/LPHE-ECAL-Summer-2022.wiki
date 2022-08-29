The ECAL Dector, uses a scintillation structure. This old-fashioned technic, is based upon the detection of ionizing radiation - in this case muons -  in the form of scintillation light produced by certain materials. A perfect scintillation material should satisfy the following criteria:
* It should convert the kinetic energy of charged particles into detectable light with a
high scintillation efficiency
* This conversion should be linear-the light yield should be proportional to deposited
energy over as wide a range as possible
* The medium should be transparent to the wavelength of its own emission, for good
light collection. 
* The decay time of the induced luminescence should be short so that fast signal
pulses can be generated. 
* The material should be of good optical quality and subject to manufacture in sizes
large enough to be of interest as a practical detector. 
*  Its index of refraction should be near that of glass (-1.5) to permit efficient coupling
of the scintillation light to a photomultiplier tube or other light sensor. 

However, there is no such material that would satisfy all criteria, and the choice depends on the experiment. In the case of the ECAL Detector, the Kuraray Y-11 fibre was used. It is a special type of plastic fibre, consisting of a metallic cladding shell, and polystyrene core. Y-11 has been specifically chosen, for its main characteristics, it has a peak wavelength of 476 nm, but most importantly has a high luminescence, and high attenuation length (therefore a strong signal reception by the SiPMs is ensured). 

## Scintillation Mechanism in Organic Crystals ##
Polystyrene fibres consist primarily by organic materials. The physical process lying beneath the emission of light is the de-excitation of the organic molecules through a process known as π-electronic bond(refernce): 

![](https://github.com/demetriougreo/LPHE-ECAL-Summer-2022/blob/main/pi-electrons.png)

The molecules in π-bond, can be separated into two different categories, the singlet and triplet. Singlet that in the image above are described by S are all states of spin 0, while triplets are all energy states of spin 1. S<sub>i,j</sub> where i describes the primary quantum state number, while j describes the vibration mode of the molecule. The spacing between state S<sub>0</sub> to <sub>1</sub> is about 3 to 4 eV. While the finer structure energy levels, due to the vibration mode, have a spacing of about 0.15 eV. As the particle suspect to detection, as it penetrates the scintillating layers, deposits a certain amount of kinetic energy, usually about 0.025 eV. In the case of the plastic organic material, the wave function, favours the S<sub>1,0</sub> quantum state. That is true for vibrational states as well, as the molecule is not in thermal equilibrium with its neighbours, rejects the excessive vibrational energy, falling back to the S<sub>1,0</sub> state. However, those de-excitation processes have no light output. Light comes, in the form of prompt - fluorescence during the S<sub>1,0</sub> to S<sub>0,0</sub> transition. Similar transition processes take place for the triplets quantum states, however, the lifetime of T<sub>i</sub> state is of the order of ms, enabling to distinguish them from the prompt - fluorescence radiation. 

## Self-emission transparency ##
A good question that could arise is the self-absorption factor. If emitted light is then re-absorbed by the scintillator creating a frustrated loop. In fact, the de-excitation process yields a small amount of energy, that is not sufficient for subsequent excitation. Therefore, the scintillating structure is the one that verifies that the light is due to the particles and not the scintillator itself. 

## We need to add an image here ##
## Light Output ##

The light output, due to the incidence of a charged particle on a scintillator, is a relatively inefficient process. With regard to organic scintillators, we have at most a 40% conversion. Most of the energy is lost in the form of heat dissipation and lattice vibration, also referred to as quenching. The conversion efficiency, depends both on the type of the particle and its energy. In the case of energy invariance, then the light output is directly proportional to the energy of the particle itself. There are two parameters that characterize the regime of fluorescence. The fundamental quantities under question are the ratios $$\huge{\frac{dL}{dx} = \text{fluorescent energy emitted per unit length} }$$ and $$\huge{\frac{dE}{dx} = \text{the specific energy loss of the charged particle}}$$

 Under the assumption that the conversion efficiency is isotropic over the scintillator (in literature, this is referred as absence of damaged molecules that promote quenching). Then they are directly proportional quantities:

<p align="center"> $\huge{\frac{dL}{dx}=S\frac{dE}{dx} -> L=SE}$

Where S is a proportionality constant depending on the special configuration of the detector. In fact, this equation is post-deterministic. The parameter S is a variable that is determined based on the amassed data. The general expression, however, accounts for damaged molecules, which diminish the conversion efficiency along the propagation path: 

<p align="center"> $\huge{\frac{dL}{dx}=\frac{S\frac{dE}{dx}}{1+kB\frac{dE}{dX}}}$

which in the case of specific energy much greater than 1 is recasted as: 

<p align="center"> $\huge{\frac{dL}{dx}=\frac{S}{kB}}$
 
In real life, however, the light-output as a function of the incident particle does not follow the same behaviour for different energy levels of the detected particle. 

An experiment that can be easily carried out, is to determine the attenuation factor of the fibre path. In other words, to translate the actual value of the deposited energy based on the total charge accredited by the SiPM. The formula enclosing all relevant information is:

<p align="center"> $I=I_0e^{-\mu x}$ 

with $\mu$ the attenuation parameter defined uniquely for each fibre type.
