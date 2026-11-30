# Hardware Diagrams
The original Tuna Tin S transmitter is comprised of two circuits:

* an Arduino Nano microcontroller, EC11 rotary encoder, a 128x64 pixel OLED digital frequency readout, and an Si5351 frequency synthesizer module.  
(Not shown: Arduino Nano pin D8 was grounded to enable the Si5351 synthesizer during transmission and ungrounded to mute the Si5351 during reception.)
**_[Starting with sketch TunaTinS_v2.3.0, Arduino Nano pins D5 and D6 are keyed to ground through the dash and dot paddle contacts and the Si5351 output is keyed through software instead of through Arduino pin D8.]_**; 

![Synthesizer Block Diagram](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSBlockDiagram.jpg) ![Synthesizer Module Connections](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSSynthBoardDiagram.jpg)
* and an IRF510 MOSFET RF power amplifier with a 7 MHz Class E output filter network. The typical power output is 0.5 watts.  The Tuna Tin S transmitter requires distinct output filter network component values for operation on each frequency band.
The NMØS Class E filter design tool is available at [Class E Design Spreadsheet](https://4sqrp.com/resource/classie/classie.html) or [this spreadsheet](https://docs.google.com/spreadsheets/d/1SyXx_rcVZvYHGLNGJtvW9o1FNvxYuF-3/).  _**[This original diagram keyed the IRF510 source to ground.  This was changed to software keying of the Si5351 output in Arduino sketch version 2.3.0.]**_

![Tuna Tin S Amplifier Stage](https://github.com/kp4md/TunaTinS/blob/main/TTS-AMP.png) 

***

# Interactive Arduino Simulator TunaTinS_v2.3.3

Click the image to enter the simulator.  Click the green arrow icon to start the simulation.  
The sketch user guide is at [https://github.com/kp4md/TunaTinS/wiki#hardware-controls](https://github.com/kp4md/TunaTinS/wiki#hardware-controls)
[<img width="1920" height="720" alt="TunaTinSv2 3 3_Wokwi" src="https://github.com/user-attachments/assets/0e486139-ee1d-4d06-99ff-99f9360b52f4" />](https://wokwi.com/projects/481905694755284993)

***

# Project Schematic Diagrams

In our project we use an SPDT slide switch SW1 to control a DPDT relay K1 that switches the antenna connector between this transmitter and an external receiver.  
In the original circuit, one pole of the relay toggled D8 on the Arduino Nano between +5V and ground to disable the Si5351 output during reception.   
_**[Starting with firmware version 2.3.0, an iambic paddle or straight key at J2 controls the Si5351 output through software instead of Arduino pin D8, eliminating an undesired backwave signal.]**_

![Project Schematic Diagram](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSchematic.png)

# Complete Transmitter Diagram since sketch version 2.3.0 or later

This diagram adds the iambic paddle or straight key input at J2 for the integrated electronic keyer, software keying of the Si5351 output, and a sidetone output for monitoring the sent signal.

<img width="1600" height="480" alt="TunaTinSwithGateDriver_RevE" src="https://github.com/user-attachments/assets/d889a8ac-c443-458b-880b-ac3de0f5fd60" />

# Sidetone Output Circuit added in sketch version 2.3.0

This 8 ohm passive electromagnetic buzzer is connected to pin D9 through a 220 ohm series resistor and a parallel flyback diode.  
This type of passive buzzer renders a maximum volume between 2000 and 2500 Hz.

<img width="1408" height="600" alt="TunaTinSSidetone" src="https://github.com/user-attachments/assets/e0f67550-285f-4da3-80c6-ee126f0d78c4" />

# Semi Break-in Antenna Relay Control circuit added in sketch version 2.3.3

The source and drain of the BS170 are connected across the contacts of SW1.  The 100 ohm resistor is optional.

<img width="1570" height="720" alt="RelayMOSFET" src="https://github.com/user-attachments/assets/82a19de3-d053-4160-8163-5022d5560804" />

