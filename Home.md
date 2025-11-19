Welcome to the TunaTinS wiki!

# TunaTinS_v2.2 Arduino Nano Sketch For TunaTinS QRP Transmitter
## Arduino Nano sketch for Bob Fontana AK3Y's Tuna Tin S QRPp CW Transmitter

This code is used with the Tuna Tin S, a low power amateur radio radiotelegraphy (CW) transmitter designed by Bob Fontana, AK3Y. The full circuit description and construction details are published in December 2020 QST Journal with an update in the September 2022 issue https://www.arrl.org/qst .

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

***

# Tuna Tin S QRP Transmitter – User Instruction Guide
## Version 2.2 – Optimized for Arduino Nano with Adafruit SSD1306 Display
Original design: Bob Fontana AK3Y
Optimizations & revisions: Carol Milazzo KP4MD

***

## Overview

The Tuna Tin S v2.2 is a compact, Arduino-based QRP transmitter with:

1. Si5351 frequency synthesizer
1. OLED display (128×32, Adafruit SSD1306)
1. EC11 (KY-040) Rotary encoder with push-button
1. DPDT slide switch input for transmit mode, (one pole pulls up the Arduino Nano D8 pin to mute the Si5351 during receive, the other pole activates a DPDT antenna relay).  See the Project Schematic Diagram at the bottom of this document.
1. In addition to controlling the Tuna Tin S transmitter frequencies, the software allows the Si5351 to serve as a low-level signal source (Variable Frequency Oscillator) continuously variable from 4 kHz through 225 MHz.
1. The software incorporates a calibration function that can set the frequency accuracy to 0.1 ppm over the entire frequency range. The calibration factor is stored in non-volatile EEPROM memory.
1. Each of the 15 amateur radio frequency bands from 2200m (137 kHz) through 1.25m (222 MHz) is preset to its QRP CW calling frequency upon power up.
1. Each frequency band retains its last used frequency in memory while powered up.
1. The user may define and store a default startup frequency in non-volatile EEPROM memory.
1. The EEPROM memory retains the stored data even when the power is off.

This guide explains how to operate the device, use the encoder, adjust frequency and step size,
and save settings.

***

## Notes
1. NT7S’s Etherkit Si5351 library  automates the PLL setup and offers continuous RF spectrum coverage from 4 kHz through 225 MHz.
1. The encoder serves multiple functions. Rotation adjusts a frequency digit or step size. One quick tap alternates the encoder between digit select and digit adjust modes. A medium press (0.5-2s) toggles between normal operating mode and calibration mode. A long press (>2s) saves the displayed frequency as a user-defined startup frequency (in normal mode) or saves the displayed ppb crystal correction factor (in calibration node) into non-volatile EEPROM.
1. The tuning steps are: Band change, 1 MHz, 100 kHz, 10 kHz, 1 kHz, 100 Hz, 10 Hz and 1 Hz, in either direction. The 60m band tuning steps through the USA's five discrete 5 MHz channels.
1. The integrated frequency calibration function permits setting the crystal correction factor to 0.1 ppm and saves it into non-volatile EEPROM.

***

# Hardware Controls
## Rotary Encoder
1. Rotate: changes frequency or selects digits, depending on the encoder mode
1. Press: toggles modes or saves values
## Slide Switch (TR_Pin)
1. When LOW, enables Si5351 output (Transmit)
1. When HIGH, disables output (Receive)

***

# Display Information
The OLED display shows:
1. Top Line shows Band Name (in Normal Operating Mode) or Calibrate XXXX ppb (in Calibration Mode).
1. Encoder Position Dot: indicates which display line is active, the Frequency or the Step Size.
1. Frequency in kHz (large text)
1. Step Size / 60m Channel (bottom line)

***

# Required Arduino Libraries
1. Adafruit SSD_1306
1. Etherkit Si5351

***

# Operation Modes
## Encoder Modes
### Frequency Digit Adjust Mode (default, EncMode = false)
1. Rotating the encoder changes the frequency by the current step size
1. Tap the encoder button once quickly to toggle between digit adjust and digit select modes

### Digit Select Mode (EncMode = true)
1. ○ Rotate the encoder to select the active digit / step size for fine adjustments. The Step size appears in the bottom display line and as an underline cursor under the digit being tuned.

## Calibration Mode (CalMode = true)
1. The frequency tolerance of the Si5351 module’s quartz crystal may normally result in 1-2 kHz frequency error at 10 MHz. If desired, you may correct that error to 0.1 ppm across its entire frequency range (1 Hz at 10 MHz) using this procedure and an accurate frequency counter, spectrum analyzer or a receiver tuned to WWV or another accurate 10 MHz frequency source.
1. Enter calibration mode with a medium press (0.5 – 2 s) on the encoder button.  Entering Calibration mode resets the ppb value to zero and the frequency display to 10000.000 kHz.
1. The top display line shows the current calibration value in ppb. You adjust the encoder to determine the ppb value needed to compensate for the Si5351 quartz crystal frequency error.
1. Connect an appropriate 50 ohm dummy load or attenuator to the Tuna Tin S output connector.
1. Tune a nearby receiver to WWV or another accurate frequency reference on 10 MHz, or feed the Tuna TIn S output through an attenuator to an accurately calibrated frequency counter or spectrum analyzer.
1. Move the slide switch to the Xmit position to enable the Si5351 synthesizer.
1. If using a frequency counter or spectrum analyzer, rotate the encoder to adjust calibration value until you achieve a 10.000000 MHz frequency reading. If using a nearby receiver, listen for the heterodyne tone in the receiver and adjust the encoder until you hear the zero beat of the Si5351 synthesizer against the reference 10 MHz signal. Toggle the encoder between digit adjust and digit select modes as needed for fine adjustment.
1. Disable the Si5351 synthesizer with the slide switch
1. Long press (>2 s) the encoder button to store the calibration factor permanently and exit to normal operating mode
1. A medium press (0.5 – 2 s) toggles to normal operating mode without saving the ppb value. Toggling back to calibration mode will again reset the ppb value to zero and the display frequency to 10000.000 kHz.
1. As the Si5351 reference crystal is not temperature compensated, the Si5351 frequency may normally vary within 1-2 Hz at 10 MHz with changes in ambient temperature.

***

# Frequency & Step Sizes
## Step Sizes (user selectable via encoder in Digit Select Mode):
* 1 Hz, 10 Hz, 100 Hz, 1 kHz, 10 kHz, 100 kHz, 1 MHz, and Band change
## Frequency Limits:
* 4 kHz – 225 MHz (60m band uses the five FCC allocated channels for USA)
## 60m Band:
* The five FCC allocated channels are stored in ChanArrayPROG
* Encoder rotates through channel indices (1–5)

***

# Saving User Defaults
## Long Press >2s (encoder button) in normal mode: saves the current
* Frequency
* Band
* Step size
## EEPROM stores these settings and reloads them on boot

***

# Startup Behavior
## On power-up, the device:
1. Loads calibration (ppb) from EEPROM
1. Loads user-defined startup frequency defaults from EEPROM if valid
1. Initializes Si5351 with the stored ppb calibration value
1. Initializes the default QRP CW frequencies in all bands from 2200m through 1.25m
1. Displays splash screen (2 seconds)
1. Shows frequency / band information

***

# Button Press Summary
## Press Duration                              Action
< 500 ms (short)            Toggle Encoder Mode (digit select / digit adjust)
500 – 2000 ms               Toggle Calibration Mode / Normal operating Mode
> 2000 ms (long)            Save calibration (if in Cal Mode) or user default startup frequency (if in normal mode)

***

# TR (Transmit) Control
1. Slide switch input on TR_Pin
1. When activated (LOW): Si5351 output enabled
1. When deactivated (HIGH): Si5351 output disabled

***

# Display Examples
## Normal Frequency Digit Adjust Encoder Mode Display
* 40m Freq (kHz) <- top line (band name)
* .              <- small dot shows Digit Adjust Encoder Mode
* 7030.000       <- large frequency display
* Step 1 kHz     <- bottom line (step size)

![Normal Frequency Digit Adjust Encoder Mode Display](https://github.com/kp4md/TunaTinS/blob/main/IMG_6380.JPG)

## 60m Channel Mode
* 60m Freq (kHz) <- top line (band name)
* .              <- small dot shows Channel Selection Encoder Mode
* 5332.000       <- large frequency display
* Channel 1      <- bottom line (Channel #)

![60m Channel Mode](https://github.com/kp4md/TunaTinS/blob/main/IMG_6381.JPG)

## Calibration Mode
* Calibrate 102200 ppb <- top line shows current calibration factor
* .                    <- small dot shows Digit Adjust Encoder Mode
* 9998.978             <- large frequency reference
* Step 1 Hz            <- bottom line (step size)

![Calibration Mode](https://github.com/kp4md/TunaTinS/blob/main/IMG_6385.JPG)

***

# Notes & Tips
1. Safe Frequency Range: Avoid setting frequencies outside 4 kHz – 225 MHz
1. EEPROM Writes: Frequent saving can wear out EEPROM; only saves on long press
1. Si5351 Output: Only enabled in TR mode; otherwise outputs are disabled to prevent interference
1. Step size 0 Behavior: When step size = 0, encoder rotates through bands instead of frequencies

***

# Troubleshooting
1. Display blank: Check OLED wiring (SDA/SCL), ensure display.begin() succeeds
1. Frequency jumps / unstable: Check encoder wiring and debounce; ISR is minimal for speed
1. Calibration not applied: Ensure ppb saved and EEPROM is valid

***

# Version Info
## Sketch Version: v2.2 (16Nov2025)
## Optimizations:
1. Reduced RAM usage (PROGMEM for strings/arrays)
1. Faster ISR for rotary encoder
1. Minimal display buffers for OLED
1. Si5351 frequency updates optimized for speed

***

# Project Schematic Diagram

![Project Schematic Diagram](https://github.com/kp4md/TunaTinS/blob/main/TunaTinSchematic.png)