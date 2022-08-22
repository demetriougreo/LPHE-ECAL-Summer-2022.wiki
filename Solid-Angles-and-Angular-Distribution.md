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


