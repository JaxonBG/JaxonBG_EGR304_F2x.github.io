---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview of Functionality
The alarm subsystem provides both visual and audible alerts for the heart rate monitor. When an alarm condition is detected, the microcontroller activates the red LED and generates an alarm tone through the DAC, amplifier, and speaker, helping ensure that the user is quickly notified of potential issues.


Indiviudal Block Diagram

![Example Block diagram](Screenshot%202026-10-28%20121654.png)

## Explanation of Components

5 V Voltage Regulator
Provides a stable 5 V power supply to the circuit, ensuring all components operate reliably.

PIC18F57Q43 Microcontroller
Acts as the main controller of the alarm subsystem. It receives signals from the heart rate monitor, controls the LEDs, reads the button input, and sends data to the DAC to generate the alarm tone.

Button and LEDs
The push button allows user interaction and system testing. The green LED is used for debugging and status indication, while the red LED provides a visual warning when an alarm condition is active.

Digital Connector
Allows communication between the alarm module and the rest of the heart rate monitor system.

DAC (MCP48-1-E) and LM386N-3 Amplifier
The DAC converts the microcontroller's digital signal into an analog audio signal, and the amplifier increases the signal strength so it can drive the speaker.

Speaker
Produces an audible alarm that alerts the user when an abnormal heart rate condition is detected.
