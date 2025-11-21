# Hardware Diagrams
The transmitter is comprised of two circuits:

1. an Arduino Nano microcontroller, EC11 rotary encoder, a 128x64 pixel OLED digital frequency readout, and an Si5351 frequency synthesizer module; ![Synthesizer Block Diagram](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSBlockDiagram.jpg) ![Synthesizer Module Connections](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSSynthBoardDiagram.jpg)
1. and an IRF510 MOSFET RF power amplifier with a 7 MHz bandpass filter. The typical power output is 0.5 watts.![Tuna Tin S Amplifier Stage](https://github.com/kp4md/TunaTinS/blob/main/TTS-AMP.png) 

The Tuna Tin S transmitter requires a distinct bandpass filter for operation on each frequency band.
A filter design tool is available at [Class E Design Spreadsheet](https://4sqrp.com/resource/classie/classie.html) or [this spreadsheet](https://docs.google.com/spreadsheets/d/1SyXx_rcVZvYHGLNGJtvW9o1FNvxYuF-3/).

## Original Arduino Nano Sketch
The original Arduino sketch code set up the Si5351 module for operation within one frequency band. An encoder switch allowed selection of frequency and tuning steps within that one band. The author's original Arduino sketch codes are accessible to ARRL members in the https://www.arrl.org/qst-in-depth archive. The Arduino IDE originally required installation of the Adafruit SSD1306 (Adafruit_SSD1306.h) and the Adafruit Si5351 (Adafruit_SI5351.h) Libraries to compile this sketch. The Upload Procedure for the libraries and sketches was posted at https://groups.io/g/DIYRadio/message/186

Our updated version 2.2 Arduino Nano sketch described below is based on Fontana's original code with the enhancements enumerated below.

## Required Libraries for TunaTinS_v2.2 Sketch
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) before compiling this sketch.
