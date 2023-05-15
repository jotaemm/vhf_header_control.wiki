# VHF Header for LoRa chip
## Overview
The code in this repository aims to control and VHF header designed to work with a LoRa module. The VHF header is the main outcome of my Bachelor's and Master's theses. During the Bachelor's thesis, I defined the specifications for the design task and I did the first approach of the circuit and later on, during the Master's thesis the first design of the circuit was improved. The main outcomes obtained from this last development were two circuits:
* The VHF header circuit.
* The synthesiser evaluation circuit.

For further information about the topologies of the circuits above, please consult the section _Design_.
## Design
The topology of the design is shown is the next image:
INSERT IMAGE
The components which are going to be managed are:
* The variable attenuator.
* The switches.
* The synthesiser

The circuits are shown in the next image:


## Intrumentation
The ESP32 development board used for controlling the components is shown below:

The laboratory instrumentation used for the measurements are:
* EX354RT TRIPLE POWER SUPPLY
* Agilent  E3620A Dual Output DC Power Supply
* Agilent E440B spectrum analyser
* Siglent  SSG3032X Signal generator
## Measurements of the variable attenuator
For this process, I performed two set of measurements. The first one was for comparing the real performance with the performance specified by the manufacturer. The second one was for testing the values of attenuations I needed for my system.