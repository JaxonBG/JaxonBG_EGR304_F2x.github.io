---
title: Component Selection Example
---

## Components

## DAC Module

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![](MFG_150~C04-018~P%2CPA~8_sml(200x200).webp)<br>Option 1.<br> MCP4921-E/P<br>$2.81/each<br>[link to product](https://www.digikey.com/en/products/detail/microchip-technology/MCP4921-E-P/716280)                 | \- 12-bit resolution<br>\- SPI interface<br>\- Through-hole PDIP-8 package<br>\- 2.7 V to 5.5 V operation<br>\- Fast shipping speed                                               | \- Requires external reference voltage<br>\- High unit price |
| ![](MFG_150~C04-018~P%2CPA~8_sml(200x200).webp)<br>\ Option 2. <br>\ MCP4801-E/P <br>\ $1.61/each <br>\ [Link to product](https://www.digikey.com/en/products/detail/microchip-technology/MCP4801-E-P/2332804?s=N4IgTCBcDaILIGEAKAWAHABgIwFoCiA9EiALoC%2BQA) | \- Easier implementation <br>\- Through-hole PDIP-8 <br> \- SPI interface<br>\- Fast shipping speed | - Lower waveform quality <br>\- 8-bit resolution <br>\- More quantization noise                                                       |

**Choice:** Option 1: MCP4921-E/P DAC

**Rationale:** The MCP4921 was chosen because it provides 12-bit resolution. This allows the microcontroller to generate smoother and more accurate analog waveforms for the alarm/ speaker. It also uses SPI communication, which is supported by the PIC18F57Q43, which will make it easy to integrate into the system while keeping fast data transfer. The through-hole PDIP package also simplifies PCB assembly and soldering, since I would I am not the greatest at soldering. 

*Table 2:*

## Audio Amplifier Module

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![](LM386N-3.webp)<br>Option 1.<br> LM386N-3/NOPB audio amplifier<br>$1.18/each<br>[link to product](https://www.digikey.com/en/products/detail/texas-instruments/LM386N-3-NOPB/148191)                 | \* Designed for speakers<br>\* Through-hole PDIP-8<br>\* Operates from 4–12 V                                               | \* Requires capacitors<br>\* Audio quality not as good as modern Class-D amps |
| ![](LM358N.jpg)<br>\* Option 2. <br>\ LM358N audio amplifier <br>\ Price not shown <br>\* [Link to product](https://www.digikey.com/en/products/detail/rochester-electronics-llc/LM358N/11552028) | \- Through-hole DIP-8 <br>\- Wide power supply range <br> \- Suitable for battery operation (if as a group we decide to use that) | - Not an audio amplifier <br>\- Slow shipping speed and non-refundable<br>\- no price shown on Digikey                                                        |

**Choice:** Option 1: LM386N-3 audio amplifier 

**Rationale:** The LM386 was chosen because it is designed for audio amplification and can directly drive an 8 Ω speaker from a 5 V supply which is very helpful since I will not need to introduce another power supply. This makes it a practical choice for increasing the output power of the DAC signal so that the alarm can be heard clearly. Lastly, the DIP package is easy to solder (I am not good at soldering) and is very commonly used in audio projects so I will be able to access resources on the part if I am having any trouble with this part during construction.  

*Table 3:*

## Speaker Module

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![](ADS01008MR.jpg)<br>Option 1.<br> ADS01008MR-LW100-R speaker<br>$2.77/each<br>[link to product](https://www.digikey.com/en/products/detail/pui-audio-inc/ADS01008MR-LW100-R/12152292)                 | \- Perfect for simple alarm tones and beeps<br>\- Smaller footprint (10 mm diameter)<br>\- 0.5 W rated power                                               | \- Limited frequency range (1500 Hz to 6000 Hz)<br>\- Will Not very loud (82 dB SPL) |
| ![](CMS-23558N-L152.jpg)<br>\ Option 2. <br>\CMS-23558N-L152 speaker <br>\ $6.07/each <br>\ [Link to product](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CMS-23558N-L152/6137736) | \- Wide frequency response (440 Hz to 20 kHz)<br>\- Very good sound quality <br> \- Fast shipping speed | - Way More expensive <br>\- Larger Footprint<br>/ - Requires more amplifier power                                                         |


**Choice:** Option 2: CMS-23558N-L152 speaker

**Rationale:** The CMS-23558N-L152 was chosen because it can produce a louder and clearer alarm signal. As well as, support a much wider frequency range than the other speaker. The 8 Ω impedance is compatible with the LM386 amplifier, and the larger speaker size allows for improved sound quality but will result in a larger footprint, but I believe that it is a challenge I am willing to take for the better performance. The increased cost is also a con, but I believe that the pros of the speaker outweigh that con. 
*Table 3:*

## Voltage Regulator Model

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![](Screenshot%202026-10-30%20125748.png)<br>\ Option 1. <br>L7805CV Voltage Regulator <br>\ $1.14 each <br>[link to product](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964)                 | \- Produces a stable 5V output<br>\- TO-220 package allows for easy mounting and soldering<br>\- Used in class so familiar with how it works and will be able to get help from teaching team if having problems                                               | \- Requires 7V minimum voltage so if barrel jack is not working properly it will not work<br>\- Linear voltage regulator so excess voltage turns into heat which could damage product |
| ![](Screenshot%202026-10-30%20125756.png)<br>\ Option 2. <br>LM7805CT Volatge Regulator <br>\ $1.74 each <br>\ [Link to product](https://www.digikey.com/en/products/detail/rochester-electronics-llc/LM7805CT/12600247) | \- Common industry standard regulator<br>\- Well documented and reliable | - Will require a flat $14.00 shipping fee for the product <br>\- Low maximum output current of roughly 1A<br>/ - minimum 10-day shipping                                                         |

## Final Component List  


| **Components**                                                                                                                                                                                      | **Rationale**                                                                                                                 
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------
| ![](MFG_150~C04-018~P%2CPA~8_sml(200x200).webp)<br> MCP4921-E/P<br>[link to product ](https://www.digikey.com/en/products/detail/microchip-technology/MCP4921-E-P/716280)      | The MCP4921 DAC was chosen for its 12-bit resolution, which produces smoother audio signals for the alarm system. Its SPI interface is compatible with the PIC18F57Q43, and the through-hole package made assembly easier.| 
|  ![](LM386N-3.webp)<br>LM386N-3/NOPB audio amplifier<br>[link to product](https://www.digikey.com/en/products/detail/texas-instruments/LM386N-3-NOPB/148191)   | The LM386N-3 was selected because it can amplify low-level audio signals sufficiently to drive a speaker. It requires few external components, keeping the circuit simple and cost-effective.                                                                                                                                        
| ![](CMS-23558N-L152.jpg)<br>\CMS-23558N-L152 speaker <br>\ [Link to product](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CMS-23558N-L152/6137736)  |  The speaker converts the amplified electrical signal into an audible alarm. It was selected because it is compact, easy to integrate, and provides sufficient sound output for the project.                                                                                                                 
| ![](Screenshot%202026-10-30%20125748.png)<br>L7805CV Voltage Regulator <br>[link to product](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) |  The L7805CV was chosen to provide a regulated 5 V supply to the circuit. Its simple design and reliable voltage regulation helped ensure stable operation of all components in the subsystem.   |



