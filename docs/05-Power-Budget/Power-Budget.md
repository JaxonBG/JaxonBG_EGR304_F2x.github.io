---
title: Power Budget
---

## Overview
The purpose of the power budget was to make sure all of the components in the system could be powered safely by the selected power supply and voltage regulator. To do this, the current requirements of each component were added together and a 25% safety margin was included. The results showed that the system requires about 214 mA, which is well below the 1 A capacity of the LM7805 regulator and the 9 V wall adapter, confirming that the design has enough available power to operate reliably.


![budget1](Screenshot%202026-10-28%20120655.png){style width:"350" height:"300;"}

![budget2](Screenshot%202026-10-28%20120713.png){style width:"350" height:"300;"}


## Conclusions

The power budget shows that the system only requires about 214 mA, including a 25% safety margin, which is well below the 1 A limit of the LM7805 regulator and 9 V power supply. This means the selected power components can safely and reliably power the entire system.


## Explanation 

I used the power budget to estimate how much current the alarm subsystem would need by adding the current draw of each component. After adding a 25% safety margin, the total current required was about 214 mA. This showed that the LM7805 regulator and 9 V power supply can easily provide enough power for the circuit, so the design should operate reliably without overloading the power source.

## Resouces

The power budget as a PDF download is available [*here*](https://github.com/JaxonBG/JaxonBG_EGR304_F2x.github.io/blob/51df1de9e4a6e292cad955a131ac79700af6d48c/docs/05-Power-Budget/Power%20Budget%20Example.pdf), and a Microsoft Excel Sheet [*here*](https://github.com/JaxonBG/JaxonBG_EGR304_F2x.github.io/blob/cd6af06a6542546cf6e9c78b595a4370bf538027/docs/05-Power-Budget/Power%20Budget%20Example.xlsx).
