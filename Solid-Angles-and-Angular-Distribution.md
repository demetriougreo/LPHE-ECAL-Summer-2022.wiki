Solid angles constitute an important aspect of modern physics. In the case, of particle detection using an Electromagnetic Calorimeter, it has an impact on the probability of observing a particle penetrating the detector at different angles. 

![Illustration of Solid Angles](https://www.google.com/imgres?imgurl=https%3A%2F%2Fseos-project.eu%2Flaser-rs%2Fimages%2Fsolid-angle.png&imgrefurl=https%3A%2F%2Fseos-project.eu%2Flaser-rs%2Flaser-rs-c03-s02-p02.html&tbnid=dD_vwy6X7jtaUM&vet=12ahUKEwjfyIPOitr5AhVM3hoKHUMLDZsQMygCegUIARDSAQ..i&docid=LZPnpwNBcJK45M&w=2400&h=1800&q=solid%20angles&ved=2ahUKEwjfyIPOitr5AhVM3hoKHUMLDZsQMygCegUIARDSAQ)

The perpendicular direction to the surface of the detector is advantageous with respect to the other directions. A review of the notion of solid angles would be necessary to really grasp the mathematical background (This section of the Wiki is inspired by Nicholaos Tsoulfanidis book "Measurement and Detection of Radiation"). Before, plunging into the mathematical expressions, it should be helpful, to intuitively reconstruct an image of the radiation aspect, using a point source. Consider a point source at a distance d from the detector plane. The source is radiating isotropically in all direction, with an intensity S0. As it reaches the detector plane, the cumulative distances to the detector are uniformly distributed in order to minimize the total distance. Therefore, the intensity of radiation which is inversely proportional to detector's plane distance, would be maximized, yielding a detection favouritism towards the vertical direction. 

Definition of Solid-Angles and the Circular example:
Solid angles are defined to be the number of particles passing through the detection plane, divided by the number of particles released from (for simplicity) an isotropic source of particles. This basic notion can be analytically expressed as:

<p align="center"> ${\huge{\frac{\int_{A_s}\int_{A_d}\frac{S}{4\pi r^2}{d}A_s{d}A_d \vec{n}\cdot\vec{r}}{S \cdot A_s}}}$

Reflecting upon the equation, it is easy to release, that the nominator represents the amount of particles through the source surface, through the detection plate, while the denominator is simply the total number of particles under question. Yet there is a more compact form of the equation under question, which is usually referred to as the solid angles integral.

<p align="center"> ${\huge{\Omega =\frac{1}{4\pi A_s}\int_{A_s}{d}A_s\int_{A_d}{d}A_d\frac{cos(\theta)}{r^2}}}$

In the following lines, it would be presented two particular solutions to the problem, as there is no definite solution, as many times, numerical integration schemes are deployed for the evaluation of $\Omega$.

**Point source with a circular detector plate**:
In that scenario, the source is directly above the centre of the circular detecting plate, with the only variable being the distance between the plane and the source. The solid angles integral form takes the form:
<p align="center"> ${\huge{\Omega =\frac{1}{4\pi A_s}\int_{A_s}{d}A_s\int_{A_d}{d}A_d\frac{d}{r^3}}}$

which can be easily calculated, yielding as a result: 
<p align="center"> $\Omega = 2\pi(1-cos(\theta_0))$

Reflecting on the above equation, it could be inferred that the solid angle vanishes as the distance between the source and the plate tends to infinity. That shouldn't come as a surprise. It is the same principle encountered, when treating angular resolution of distant exoplanets. While, as the source approaches the plane, the angle tends to $\frac{\pi}{2}$ which signifies maximum probability. 

**Rectangular Surface** To treat any possible configuration of a rectangular surface, the source is placed at the corner. In this case, it should be assumed that the sourced is contained within a disk. The corresponding solid angle of any possible position of the source, can be defined by rescaling the initial size of the rectangle and adding any supplementary fitting pieces, such that they mesh together at their corners. The integral solid angle is the same as before, with the only difference the expression regarding r. In fact, it can be obtained that:

<p align="center"> $r = d^2+r^2_s+x^2+y^2-2r_s\sqrt{x^2+y^2}cos(\phi_s+arccos(\frac{x}{\sqrt{x^2+y^2}}))$

Thereby, the integral takes the explicit form:

<p align="center"> $\Omega = \huge{\frac{1}{4\pi A_s d^2}\int_0^{R_s}{d}{r_s}r_s\int_0^{2\pi}{d}{\phi_s}\int_0^a{d}x\int_0^b{d}y[1+\frac{r^2_s}{d^2}+\frac{x^2}{d^2}+\frac{y^2}{d^2}-\frac{2r_s\sqrt{x^2+y^2}}{d}cos(\phi _s-arccos(\frac{x}{\sqrt{x^2+y^2}}))]}$

The integral above, has no concrete solution, yet the answer can be approximated using a Taylor Series expansion, for the terms in brackets. The final answer is given by the following long and painful expression:

<p align="center"> $\huge{\Omega = \frac{\omega_1 \omega_2}{4\pi}[1-\frac{3}{4}\psi^2-\frac{1}{2}(\omega^2_1+\omega^2_2)+\frac{1}{8}(5\psi^2+3\omega^4_1+3\omega^2_2)+\frac{5}{4}(\omega^2_1+\omega^2_2)...}$

<p align="center"> $\huge{-\frac{35}{64}\psi^6+\frac{5}{12}\omega^2_1\omega^2_2-\frac{35}{16}\psi^4(\omega^2_1+\omega^2_2)-\frac{7}{32}\psi^2(9\omega^4_1+9\omega^4_2+10\omega^2_1\omega^2_2)-\frac{7}{16}\omega^2_1\omega^2_2(\omega^2_1+\omega^2_2)-\frac{5}{16}(\omega^6_1+\omega^6_2)]}$

with $\huge{\omega_1=\frac{a}{d}, \omega_2=\frac{b}{d}, \psi=\frac{R_s}{d}}$

This expression is quite a struggle to implement, nonetheless to derive. Nevertheless, its complexity can be drastically reduced, replacing the non singular source with a singular one, such that now there is an isotropic point source. In this scenario, the solid angle is given by:

<p align="center"> $\Omega= \Huge{\frac{1}{4\pi}arctan(\frac{ab}{d\sqrt{a^2+b^2+d^2}})}$

This expression has some intrinsic limitations, as it does not allow to accurately evaluate all azimuthal spectrum. Therefore, a trench of the detector is extracted, enabling the implementation of a cylindrical transformation, yielding a new form for the forementioned equation:
<p align="center"> $\Omega= \Huge{\frac{1}{4\pi}arctan(\frac{arccos(\theta)}{sin(\theta)\sqrt{a^2+r^2}})}$. 

In fact, this method enables, to move along a geodesic of a sphere of radius r and determine the corresponding solid angle of the system, in the case of rectangular detecting aperture (as it is the case with the LPHE prototype ECAL Detector). The evolution of the solid angle as a function of the azimuthal angle is given below:


![](https://github.com/demetriougreo/LPHE-ECAL-Summer-2022/blob/main/SolidAngles.png)

Still, this graph, presents a pre-taste of the expected graph. Possible parameters like, absorption coefficients, several other obstacles, and detector effects, are neglected. The obtained histogram, regarding the angle of incidence verifies the predictions, yet it stills shares similar characteristics with the previous theoretical approximation.

Mathematically, at first level, we can consider the topological space of a sphere around the centre of the rectangular detector. The polar angle is an invariant variable of the problem. We are interested only in the azimuthal angle. The source moves along the arc of the sphere, by varying its azimuthal angle. This consequently, would have an impact on the integral, representing the solid angle. To avoid any confussion we can decompose , and project the surface of the detector along the surface parallel and perpendicular to the line connecting the source and the center of the rectangular frame. The corresponding solid angle would simply

<p align="center"> $\Omega= \Huge{\frac{1}{4\pi}arctan(\frac{ab}{d\sqrt{a^2+b^2+d^2}})}$
 
A slightly modified version of the previous calculations, only changing the dimensions of the new rectangular frame bearing in mind that we took the perpendicular projection into account. The favouritism of the system towards the perpendicular direction is apparent, both experimentally and analytically: 

