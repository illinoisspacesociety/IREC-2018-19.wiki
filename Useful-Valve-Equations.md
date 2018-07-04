## Overview
So we went on quite a journey with the solenoid valve. It turned out that it was strangling the engine and allowing very little N2O to flow through, about 20x less than what we need (according to the [RPA]() analysis we did on this). In order to really find out though, we wanted to do some quick mafs to verify everything. 
## Resources
I used these two PDF's: [CNC Flow Control](https://github.com/illinoisspacesociety/IREC-2018-19/blob/master/Resource%20PDF's/Engine%20and%20Fluid%20Systems/CNC%20Flow%20Control.pdf) and [Calculation of Flow through Nozzles and Orifices](https://github.com/illinoisspacesociety/IREC-2018-19/blob/master/Resource%20PDF's/Engine%20and%20Fluid%20Systems/Calculation%20of%20Flow%20through%20Nozzles%20and%20Orifices%20%E2%80%93%20Neutrium.pdf). I also used the [N2O Thermophysical Properties](https://github.com/illinoisspacesociety/IREC-2018-19/blob/master/Resource%20PDF's/Engine%20and%20Fluid%20Systems/NOS%20Thermophysical%20Properties.pdf) for data about the N2O flow. 
## Assumptions
I started off with a few assumptions about our flow. I just assumed it is incompressible for now and that it is at around 20 C when it flows (this may be closer to 30 C). I will go back and cover these later on. 
## Variables
* **Cv**: Flow Coefficient [no units]
* **Q**: Flow Rate [gpm]
* **SG**: Specific Gravity [no units]
* **DP**: Pressure Drop [psi]
## Basic Calculations
From the [valve specifications sheet](https://github.com/illinoisspacesociety/IREC-2018-19/blob/master/Resource%20PDF's/Parts%20PDFs/asco-2-way-solenoid-valve-series-8262.pdf), and our valve is 8262H200, we see that the Flow Coefficient **Cv** is .06. This is due to its small exit orifice. It's like 1.2mm in diameter. It's ridiculous. 

The Flow Rate **Q** in [gpm] is found by taking the mass flow rate from the [RPA Simulation]() of .4 [kg/s] and turning that into a volumetric flow rate. At 20 C, the density of N2O according to the thermophysical properties sheet is 786 [kg/m^3]. The volumetric flow rate will be .4/786 = .0005089 [m^3/s]. Using an online converting tool, this is 8.066 [gpm]. 

To find the Specific Gravity **SG**, all we do is divide the density of the N2O at the temperature it flows at by the density of water at 20 C or something, which is pretty much just 1000 [kg/m^3]. So our **SG** = 786/1000 = .786. 

Using the third equation for incompressible fluid flow on the CNC Flow Control PDF (DP = SG*(Q/Cv)^2), one can find that the pressure drop required across this valve to achieve the flow rate we need is 14204 psi. This isn't even close to feasible. 

According to the tests we ran with the new sensor suite activated, we were getting around 400 [psia] at the injector. If we assume the pressure behind the valve is 1200 [psia] with the helium tank, then we have a pressure drop of around 800 [psi]. If this is the case, the maximum flow rate we get with one of these valves is around 1.914 [gpm], pretty measly. 

Regardless, the flow was gaseous past the valve as noticed by frosting, so idk why it wasn't noticed that those things caused problems. Regardless, we just slapped a high torque servo to a ball valve and it works fine now. 

