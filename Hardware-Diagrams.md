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

# Interactive Arduino Simulator TunaTinS_v2.3.1 or Later

Click the image to enter the simulator.  Click the green arrow icon to start the simulation.  
The sketch user guide is at [https://github.com/kp4md/TunaTinS/wiki#hardware-controls](https://github.com/kp4md/TunaTinS/wiki#hardware-controls)
[![Arduino Simulator](https://github.com/kp4md/TunaTinS/blob/main/TunaTinS_v2.3.0_Sim.png)](https://wokwi.com/projects/450424744990819329)

***

# Project Schematic Diagrams

In our project we use an SPDT slide switch SW1 to control a DPDT relay K1 that switches the antenna connector between this transmitter and an external receiver.  
In the original circuit, one pole of the relay toggled D8 on the Arduino Nano between +5V and ground to disable the Si5351 output during reception.   
_**[Starting with firmware version 2.3.0, an iambic paddle or straight key at J2 controls the Si5351 output through software instead of Arduino pin D8, eliminating an undesired backwave signal.]**_

![Project Schematic Diagram](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSchematic.png)

# Complete Transmitter Diagram since sketch version 2.3.0 or later

This diagram adds the iambic paddle or straight key input at J2 for the integrated electronic keyer, software keying of the Si5351 output, and a sidetone output for monitoring the sent signal.

<img width="1600" height="480" alt="TunaTinSwithGateDriver_RevE" src="https://github.com/user-attachments/assets/d889a8ac-c443-458b-880b-ac3de0f5fd60" />
