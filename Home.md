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
### Attenuation given by ty manufacturer
The manufacturer specifies in his datasheet a truth table with the attenuations which is shown below:
* Insertion Losses (11 111)
* 0.5 dB (11 1110)
* 1 dB (11 1101)
* 2 dB (11 1011)
* 4 dB (11 0111)
* 8 dB (10 1111)
* 16 dB (01 1111)
* 31.5 dB (00 0000)

In the list above, the MSB corresponds to the pin D5 in the IC. The attenuation by default of the IC corresponds to the insertion losses(IL), which is 1.2 dB at 170 MHz. By setting a specified bit at '0', the attenuation showed in the list is activated, and that specific attenuation is added to the IL. This means that if I set the configuration '11 1101', the attenuation I am actually setting is L = IL + 1 = 2.2 dB. 

By setting '0' in several pins, it is possible to configure any attenuation between 0.5 dB and 31.5 dB. If I set all the pins to '0' I get L = 0.5 + 1 + 2 + 4 + 8 + 16 = 31.5 dB. The values specified in the list were tested:
* Insertion Losses (11 111)

![att_IL](https://github.com/jotaemm/vhf_header_control/assets/99976389/b02a08be-2c1e-4647-8946-12a79f31b4bd)
* 0.5 dB (11 1110)

![att_0-5](https://github.com/jotaemm/vhf_header_control/assets/99976389/2917d2e1-3559-48a7-aeb5-2b1d2fc1a16b)

* 1 dB (11 1101)

![att_1](https://github.com/jotaemm/vhf_header_control/assets/99976389/a40bc729-f931-47c5-9693-fe54515761f6)

* 2 dB (11 1011)

![att_2](https://github.com/jotaemm/vhf_header_control/assets/99976389/d5782a5f-59ac-44a5-a559-8564fdeb7aa5)

* 4 dB (11 0111)

![att_4](https://github.com/jotaemm/vhf_header_control/assets/99976389/dc925084-a926-4abd-a657-e155f240e72d)

* 8 dB (10 1111)

![att_8](https://github.com/jotaemm/vhf_header_control/assets/99976389/a1cd963e-69ec-4b09-95e3-3fbdb86891d8)

* 16 dB (01 1111)

![att_16](https://github.com/jotaemm/vhf_header_control/assets/99976389/38fb2c16-e40c-491d-99b1-32ef2e6d2c04)
