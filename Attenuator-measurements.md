# Measurements of the variable attenuator
For this process, I performed two set of measurements. The first one was for comparing the real performance with the performance specified by the manufacturer. The second one was for testing the values of attenuations I needed for my system.
## Attenuation given by ty manufacturer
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

As it can be seen it the images above, up to 4 dB the attenuation is reasonably accurated. However, when the attenuation configured increases the attenuation obtained is less precise. This is due to the impedance missmatch at the attenuator output as this impedance varies with the attenuation configured as follows Z = Z0*10e(Latt/20). For my application, I will use attenuations up to 3 dB so I won't be affected by this.
## Measurements of the attenuator
Since the convertion gain of the transmitter is 27 dB and the input power is 7 dBm, we need to configure the attenuation for getting an output power from 30 dBm to 33 dBm. So the values of attenuation I need goes from 1.2 dB to 4.2 dB with steps of 0.5 dB.
* 1.2 dB

![att_IL](https://github.com/jotaemm/vhf_header_control/assets/99976389/f46ca947-93fd-488b-ae32-adc0e2d8ef52)
* 1.7 dB

![att_0-5](https://github.com/jotaemm/vhf_header_control/assets/99976389/4567716c-f021-4b3d-a95f-4d31d5ae3930)

* 2.2 dB

![att_1](https://github.com/jotaemm/vhf_header_control/assets/99976389/1450aceb-3202-41ae-bf1b-a70a80401b63)

* 2.7 dB

![att_1-5](https://github.com/jotaemm/vhf_header_control/assets/99976389/2ecb849e-526e-4c1b-8a9a-15d0fcb5db05)

* 3.2 dB

![att_2](https://github.com/jotaemm/vhf_header_control/assets/99976389/14ff798b-6f22-4c21-b8eb-9ccf2f6680dd)


* 3.7 dB

![att_2-5](https://github.com/jotaemm/vhf_header_control/assets/99976389/c749b521-f1e1-4596-b2f4-169e0a368cf7)


* 4.2 dB

![att_3](https://github.com/jotaemm/vhf_header_control/assets/99976389/14d9a8bc-6283-4629-b6ce-7cfb0634cb1e)



