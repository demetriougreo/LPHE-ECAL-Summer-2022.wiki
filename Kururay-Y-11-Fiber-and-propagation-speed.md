In order to carry out the time-calibration algorithm, the propagation speed of the photons within the scintillating fibre has to be measured. The fibre used during assemblance of the ECAL detector is the Kuraray Y-11 fibre. To measure the propagation speed, somebody needs a LED diode, a function's generator, an oscilloscope, an SiPM with its stand, and of course the fibre.

![](https://github.com/demetriougreo/LPHE-ECAL-Summer-2022/blob/main/20220817_104921.jpg)

To accurately measure the propagation speed, we need to account for the signal rise-time. The strategy is not to extrapolate a linear fit (even thought it would have been possible). We rather determine a position on the fibre, and a corresponding one at a distance of 100 cm from the original one. For the first measurement, the fibre shall pass from the middle of the LED hole, in order to achieve rise-time levels of less than 2 ns. As far as the second measurement is concerned, the fibre passes through the edge of the hole. That is crucial, as the distance to the SiPM is much smaller and the rise-time is in general significantly reduced. The goal, is to  achieve identical rise-time for both measurements. 

![](https://github.com/demetriougreo/LPHE-ECAL-Summer-2022/blob/main/20220817_104838.jpg)

Once the necessary data is obtained, to determine the propagation speed we simply divide 1000 by the time difference, yielding the propagation speed in mm/ns. For calibration, the assumed value of the propagation speed was set at 178.25 mm/ns. It shall be noted that this experiment was carried out, in order to perform time calibration of the system, and determine the electronic delay of the system. 
