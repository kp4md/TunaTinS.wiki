Welcome to the TunaTinS wiki!

# **TunaTinS_v2.3.5 Arduino Si5351 VFO with Iambic Keyer, Semi Break-in, 0.1 ppm Frequency Calibration & Receiver Local Oscillator (02 DEC 2026)**

## **TunaTinS_v2.3.5 is an incremental release of the Tuna Tin S VFO/Low Power (QRP) HF transmitter Arduino Nano sketch incorporating the following changes since v2.3.3:**

1. **The OLED now confirms each duration encoder press with a plain language message:**   

    **A quick tap to the encoder (<0.5s)** displays "DIGIT ADJUST" or "DIGIT SELECT".  
    **A Medium Press (0.5-1.5s)** displays "IAMBIC KEYER" or "STRAIGHT KEY".  
    **Two quick taps to the encoder (<350ms)**  displays "SIDETONE ON" or "SIDETONE OFF".  
    **A Long Press (1.5-3s)** displays "Calibration On" or "CALIB ABORTED!".  
    **A Very Long Press (>3s)** displays "CALIB SAVED!" or "DEFAULT SAVED!".
    
3. **Receiver Local Oscillator:**  In addition to the Si5351 synthesizer CLK1 output providing the transmitter frequency, the user may optionally program a separate CLK0 output to serve as a tracking fixed-frequency offset local oscillator for a companion superheterodyne or direct conversion receiver.  The Arduino Nano enables the CLK0 output during reception and disables it during transmission.  

To enable the local oscillator and set the offset frequency edit lines 87 and 88 in the sketch.

    // Optional receiver local oscillator on Si5351 CLK0
    const bool lo_enable = false; // Set true to enable Receiver Local Oscillator signal from Si5351 CLK0
    const long if_hz = -700L;     // "RIT" or Receiver IF offset in Hz; positive or negative. E.g.-700L gives a 700 Hz tone when tuned to the high side of a CW signal on a Direct Conversion Receiver

To enable Receiver Local Oscillator signal from Si5351 CLK0 change Line 87 to:

    const bool lo_enable = true; 

Change the value of if_hz in Line 88 to set the Local Oscillator offset frequency.  

    const long if_hz = -700L;    

Negative values set the offset below the transmitter frequency and vice versa.  The number should be a whole number in Hz immediately followed by the "L;"  E.g. const long if_hz = -700L; gives a received CW signal a 700 Hz tone when listening to the high side of the operating frequency on a Direct Conversion Receiver, and const long if_hz = 10700000L; gives a Local Oscillator signal 10.7 MHz above the transmitter frequency.

If necessary to change the CLK0 Local Oscillator signal level, uncomment and edit the Si5351 drive level in Line 479.  The permissible arguments are: **SI5351_DRIVE_2MA** (default), **SI5351_DRIVE_4MA**, **SI5351_DRIVE_6MA**, and **SI5351_DRIVE_8MA**.

    // si5351.drive_strength(SI5351_CLK0, SI5351_DRIVE_8MA);  // uncomment and adjust if need to raise Receiver Local Oscillator level

**Arduino Nano IDE Compiler Report:**

    Sketch uses 28868 bytes (93%) of program storage space. Maximum is 30720 bytes.
    Global variables use 673 bytes (32%) of dynamic memory, leaving 1375 bytes for local variables. Maximum is 2048 bytes.

**Full Changelog**: https://github.com/kp4md/TunaTinS/compare/v2.3.3...v2.3.4

**[Download TunaTinS_v2.3.4.ino](https://github.com/kp4md/TunaTinS/releases/tag/v2.3.4)**

---

# Arduino Nano Si5351 VFO Sketch TunaTinS_v2.3.3 with Iambic Keyer, Semi Break-in and 0.1 ppm Frequency Calibration (27 NOV 2026)

## **TunaTinS_v2.3.3 is an incremental release of the Tuna Tin S VFO/Low Power (QRP) HF transmitter Arduino Nano sketch incorporating the following changes since v2.3.2:**

1. **Semi Break-in Mode** automatically switches the antenna relay from an external receiver to the transmitter upon tapping the telegraph key in either iambic keyer or straight key modes,  The transmitter output is enabled 15 ms after relay activation to prevent hot switching.  The antenna relay remains connected to the transmitter for a duration of 15000/wpm ms after each element to prevent relay chattering between elements.  In Straight Key Mode, the WPM keyer speed control serves to adjust the relay hang time.

| Keyer Speed WPM | Relay Hang Time (ms) |
| --- | --- |
| 8 | 1875 |
| 10 | 1500 |
| 15 | 1000 |
| 18 |  833 |
| 20 | 750 |
| 30 | 500 |
| 40 | 375 |

2. **MOX Operation**  The Arduino Nano pin D8 serves as a input to sense the activation of the antenna relay by an external switch, also known as "MOX" operation.  Arduino pin D8 is configured as an active-LOW input. The OLED reports "TX" for transmit when either the internal relay is active or the external MOX input is active.

3. **Hardware Modification**  The Semi Break-In function requires the addition of a suitable logic-level N-channel MOSFET such as a BS170 as a low-side switch for the antenna relay coil, a flyback diode across the relay coil, with its cathode toward the positive coil supply, and a gate pulldown resistor (typically 100 kΩ) so the relay remains off while the Arduino is resetting or starting up.

<img width="1570" height="720" alt="RelayMOSFET" src="https://github.com/user-attachments/assets/63183a90-2d75-43db-b96b-102d60aaa4ea" />
<img width="736" height="412" alt="BS170" src="https://github.com/user-attachments/assets/a9855c78-2052-4fc4-b1cd-a82d0130f324" />

## [Try the Wokwi Online Simulator](https://wokwi.com/projects/481905694755284993)

[<img width="1920" height="720" alt="TunaTinSv2 3 3_Wokwi" src="https://github.com/user-attachments/assets/6a8bc36c-c980-43f7-a0fc-ebd7c0ee1b20" />](https://wokwi.com/projects/481905694755284993)

**Required Libraries**
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) in the Arduino IDE before compiling this sketch.

**Arduino IDE Compiler Report for the Arduino Nano:**
Sketch uses 28482 bytes (92%) of program storage space. Maximum is 30720 bytes.
Global variables use 667 bytes (32%) of dynamic memory, leaving 1381 bytes for local variables. Maximum is 2048 bytes.

---
# Arduino Nano Si5351 VFO Sketch TunaTinS_v2.3.2 with Iambic Keyer and 0.1 ppm Frequency Calibration (26 NOV 2026)
## Arduino Nano VFO sketch for Bob Fontana AK3Y's Tuna Tin S QRPp CW Transmitter or a Stand-alone VFO

This code is used with the Tuna Tin S, a low power amateur radio radiotelegraphy (CW) transmitter designed by Bob Fontana, AK3Y. The full circuit description and construction details are published in December 2020 QST Journal with an update in the September 2022 issue https://www.arrl.org/qst .

## [Hardware and Schematic Diagrams](https://github.com/kp4md/TunaTinS/wiki/Hardware-Diagrams)

## Original Arduino Nano Sketch
The original Arduino sketch code set up the Si5351 module for operation within one frequency band. An encoder switch allowed selection of frequency and tuning steps within that one band. The author's original Arduino sketch codes are accessible to ARRL members in the https://www.arrl.org/qst-in-depth archive. The Arduino IDE originally required installation of the Adafruit SSD1306 (Adafruit_SSD1306.h) and the Adafruit Si5351 (Adafruit_SI5351.h) Libraries to compile this sketch.

Our updated version 2.3.5 Arduino Nano sketch described below is based on Fontana's original code with the enhancements enumerated below.

## Required Libraries for TunaTinS Sketch v2.3.2 and later
The Arduino IDE requires installation of the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) from its Library Manager to compile the sketch.  The Upload Procedure for the libraries and sketch is posted [in the Wiki](https://github.com/kp4md/TunaTinS/wiki/Arduino-Upload-Procedure)

***

# Arduino Nano Si5351 VFO Sketch – User Instruction Guide
## Version 2.3.5 – for Arduino Nano with SSD1306 128x64 OLED Display and Integrated 10 MHz Frequency Calibration and Keyer
Original design: Bob Fontana AK3Y
Optimizations & revisions: Carol Milazzo KP4MD

***

## Overview

The Tuna Tin S v2.3.5 is a compact, Arduino-based low power telegraphy transmitter with:

1. Si5351 frequency synthesizer
1. OLED display (128×64, SSD1306)
1. EC11 (KY-040) Rotary encoder with push-button
1. Straight key or iambic keyer adjustable from 8 wpm to 40 wpm.
1. A 700 Hz sidetone is available on Arduino Nano pin D9
1. SPDT slide switch input activates a DPDT relay for transmit mode.  One relay pole switches the antenna between the transmitter and an external receiver. The other relay pole originally pulled up the Arduino Nano D8 pin to mute the Si5351 during receive, but the paddle or straight key now electronically controls the Si5351 output.  See [our Project Schematic Diagram](https://github.com/kp4md/TunaTinS/wiki/Hardware-Diagrams#project-schematic-diagram).  **Sketch v2.3.3 and later uses the SPDT slide switch to select Semi Break-in or MOX operation of the antenna relay.  Our original circuit requires the addition of an N-channel MOSFET to switch the relay for automated Semi break-in operation.**
1. In addition to controlling the Tuna Tin S transmitter frequencies, the software allows the Si5351 to serve as a low-level signal source and frequency reference accurate to 0,1 ppm (Variable Frequency Oscillator) continuously variable from 4 kHz through 225 MHz.
1. Each of the 15 amateur radio frequency bands from 2200m (137 kHz) through 1.25m (222 MHz) is preset to its QRP CW calling frequency upon power up.
1. Retained the U.S. 60m channels band and added the WRC-15 60 meter 5351.5 - 5366.5 kHz band.
1. Each frequency band retains its last used frequency in memory while powered up.
1. The user may define and store a default startup frequency in non-volatile EEPROM memory.
1. The EEPROM memory retains the stored data even when the power is off.
1. The software incorporates a calibration function that can set the frequency accuracy to 0.1 ppm over the entire 4 kHz to 225 MHz frequency range. The calibration factor is stored in non-volatile EEPROM memory.  The procedure requires a receiver tuned to WWV or another accurate 10 MHz frequency standard, or an accurate frequency counter or spectrum analyzer.

This guide explains how to operate the device, use the encoder, adjust frequency and step size,
and save settings.

***

## Notes
1. NT7S’s Etherkit Si5351 library  automates the PLL setup and offers continuous RF spectrum coverage from 4 kHz through 225 MHz.
1. The encoder serves multiple functions:  
**Rotation** → adjusts a frequency digit or step size.  
**One quick tap (<0.5s)** → alternates the encoder between digit select and digit adjust modes.  
**A medium press (0.5-1.5s)** → toggles between straight key and iambic keyer modes.  
**Press, hold and rotate** → adjusts Keyer speed between 8 and 40 words per minute.  **In v.2.3.3 and later this also adjusts the Semi Break-in relay hang time for straight key operation.**  
**Two quick taps (<350ms)** → toggles the sidetone on and off.  
**A long press (1.5-3s)** → toggles between normal operating mode and calibration mode.  
**A very long press (>3s)** → saves the displayed frequency as a user-defined startup frequency (in normal mode) or saves the displayed ppb crystal correction factor (in calibration node) into non-volatile EEPROM.
1. The tuning steps are: Band change, 1 MHz, 100 kHz, 10 kHz, 1 kHz, 100 Hz, 10 Hz and 1 Hz, in either direction. The 60CHm band tuning steps through the USA's five discrete 5 MHz channels.
1. The integrated frequency calibration function permits setting the crystal correction factor to 0.1 ppm and saves it into non-volatile EEPROM.

***

# Hardware Controls
## Rotary Encoder
1. Rotate: changes frequency or selects digits, depending on the encoder mode.  Press, hold and rotate adjusts the iambic keyer speed.
1. Press: toggles modes, or a very long press (>3s) saves a user-defined startup frequency or a new calibration factor value.
## Slide Switch selects manual control of the antenna relay (MOX) or Semi Break-in operation (TR_Pin)
1. When LOW, manually switches the transmit-receive antenna relay (MOX operation).
1. When HIGH, Arduino switches the transmit-receive antenna relay in response to the telegraph key/paddle (Semi Break-in operation).

***

# Display Information
The OLED display shows:
1. Top Line shows Band Name (in Normal Operating Mode) or Calibrate XXXX ppb (in Calibration Mode), and "RX" in receive mode or "TX" in transmit mode.
1. Encoder Position Dot indicates which display line is active: the Frequency or the Step Size.
1. Frequency in kHz (large text)
1. Bottom Line shows the Step Size or 60m Channel, and "StKey" in Straight Key mode or "XXwpm" in Iambic Keyer mode.

***

# Required Arduino Libraries
1. Adafruit SSD_1306
1. Etherkit Si5351

***

# Operation Modes
## Encoder Modes
### Frequency Digit Adjust Mode (default, EncMode = false)
1. Rotating the encoder changes the frequency by the current step size
1. Tap the encoder button once quickly to toggle between digit adjust and digit select modes.  A brief "DIGIT ADJUST" or "DIGIT SELECT" message confirms the operation.

### Digit Select Mode (EncMode = true)
1. Rotate the encoder to select the active digit / step size for fine adjustments. The Step size appears in the bottom display line and as an underline cursor under the digit being tuned.

## Keyer Select Mode

**A medium press (0.5 - 1.5 s) on the encoder button** toggles the keyer mode between Straight Key and Iambic Keyer.  The Keyer Mode indicator in the lower right hand corner of the OLED display will read "StKey" for Straight Key or "XXwpm", showing the speed setting of the iambic keyer.  

### Keyer Speed Adjustment

**Press, hold, and rotate the encoder** to adjust the iambic keyer to the desired speed between 8 wpm and 40 wpm.  It also adjusts the Semi Break-in relay hang time for Straight Key operation.

### Enable/Disable Sidetone

**Tap the encoder pushbutton twice quickly (<350ms)** to toggle the sidetone on or off.  A brief "SIDETONE ON" or "SIDETONE OFF" message confirms the operation.

## Calibration Mode (CalMode = true)
1. The frequency tolerance of the Si5351 module’s quartz crystal may normally result in 1-2 kHz frequency error at 10 MHz. If desired, you may correct that error to 0.1 ppm across its entire frequency range (1 Hz at 10 MHz) using this procedure and a receiver tuned to WWV or other accurate 10 MHz frequency source, or an accurate frequency counter or spectrum analyzer.
1. Enter calibration mode with a long press (1.5 – 3 s) on the encoder button.  Entering Calibration mode resets the ppb value to zero and the frequency display to 10000.000 kHz.  A brief "CALIBRATION ON" message confirms the operation.
1. The top display line shows the current calibration value in ppb. You adjust the encoder to determine the ppb value needed to compensate for the Si5351 quartz crystal frequency error.
1. Connect a telegraph key to its connector and an appropriate 50 ohm dummy load or attenuator to the Tuna Tin S output connector.
1. Tune a nearby receiver to WWV or another stable and accurate frequency reference on 10 MHz, or feed the Tuna TIn S output through an attenuator to an accurately calibrated frequency counter or spectrum analyzer.
1. Set the key mode to Straight Key and depress the telegraph key to enable the Si5351 synthesizer.
1. If using a nearby receiver, listen for the heterodyne tone in the receiver and adjust the encoder until you hear the zero beat of the Si5351 synthesizer against WWV or the reference 10 MHz signal. If using a frequency counter or spectrum analyzer, rotate the encoder to adjust calibration value until you achieve a 10.000000 MHz frequency reading. Toggle the encoder between digit adjust and digit select modes as needed for fine adjustment.
1. Release the telegraph key to disable the Si5351 synthesizer when finished.
1. **Very long press (>3 s)** the encoder button to store the calibration factor permanently and exit to normal operating mode.  A brief "CALIB SAVED!" message confirms the operation.
**A Long press (1.5 – 3 s)** restores the previous ppb value unchanged and toggles to normal operating mode. Toggling back to calibration mode will again reset the ppb value to zero and the display frequency to 10000.000 kHz.  A brief "CALIB ABORTED!" message confirms the operation.
1. As the Si5351 reference crystal is not temperature compensated, after calibration the Si5351 frequency may normally vary within 1-2 Hz at 10 MHz due to changes in ambient temperature.

***

# Frequency & Step Sizes
## Step Sizes (user selectable via encoder in Digit Select Mode):
* 1 Hz, 10 Hz, 100 Hz, 1 kHz, 10 kHz, 100 kHz, 1 MHz, and Band change
## Frequency Limits:
* 4 kHz – 225 MHz (60CHm band uses the five FCC allocated channels for USA)
## 60m Band (Channel or Tuning Mode):

**60CHm Channel Mode**
* The five US FCC allocated channels are stored in ChanArrayPROG
* Encoder rotates through channel indices (1–5)

**60m Tuning Mode**
* For tuning the WRC-15 5351.5 - 5366.5 kHz band

***

# Saving User Defaults
## Very Long Press >3s (encoder button) in normal mode: saves the current
* Frequency
* Band
* Step size
* Iambic keyer speed

A brief "DEFAULT SAVED!" message confirms the operation.

EEPROM stores these settings and reloads them on boot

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
**< 500 ms (short)** →             Toggle Encoder Mode (digit select ↔ digit adjust)

**500 – 1500 ms (medium)** →       Toggle Straight Key Mode ↔ Iambic Keyer Mode

**Press, hold and rotate** → Adjust Keyer speed (and Semi Break-in relay hang time for Straight Key Mode)

**Two rapid taps < 350 ms** →             Toggle Sidetone off ↔ Sidetone on

**1500 – 3000 ms (long)** →       Toggle Calibration Mode ↔ Normal Mode

**> 3000 ms (very long)** →             Save user default startup frequency (if in Normal Mode) ↔ Save calibration factor and return to Normal Mode (if in Calibration Mode)



***

# TR (Transmit) Control
1. Slide switch input on TR_Pin
1. When activated (LOW): manually switches the antenna relay to the transmitter (MOX operation).
1. When deactivated (HIGH): Arduino switches the antenna relay in response to the telegraph key/paddle (Semi Break-in operation).
1. The T-R indicator in the upper right hand corner of the OLED display indicates the status of the antenna relay as "TX" or "RX" 

***

# Display Examples
## Normal Frequency Digit Adjust Encoder Mode Display
* 40m Freq (kHz) <- top line (band name) & RX (Receive Mode)
* .              <- small dot shows whether Digit Adjust Encoder Mode or Step Size Mode is active
* 7030.000       <- large frequency display with an underline cursor below the digit that is being adjusted
* Step 1 kHz     <- bottom line (step size) & Iambic Keyer Mode speed 15 wpm

![Normal Frequency Digit Adjust Encoder Mode Display](https://github.com/kp4md/TunaTinS/blob/main/IMG_6420.JPG)

## 60CHm Channel Mode
* 60CHm Freq (kHz) <- top line (band name) & TX (Transmit Mode)
* .              <- small dot shows Channel Selection Encoder Mode (Channel change or Band Change)
* 5332.000       <- large frequency display
* Channel 1      <- bottom line (Channel #) & Straight Key Mode

![60m Channel Mode](https://github.com/kp4md/TunaTinS/blob/main/IMG_6417.JPG)

## Calibration Mode
* Calibrate 102200 ppb <- top line shows current calibration factor (this value is set during calibration and varies with each Si5351 module)
* .                    <- small dot shows whether Digit Adjust Encoder Mode or Step Size Mode is active
* 9998.978             <- large frequency display with an underline cursor below the digit that is being adjusted
* Step 1 Hz            <- bottom line (step size)

![Calibration Mode](https://github.com/kp4md/TunaTinS/blob/main/IMG_6385.JPG)

***

## Video Demonstration of Arduino Nano Sketch v2.3.0
[![Tuna Tin S Arduino Sketch v2.3.0 Demo](https://img.youtube.com/vi/lrAfUIrIkaY/0.jpg)](https://www.youtube.com/watch?v=lrAfUIrIkaY)

***

# Notes & Tips
1. Safe Frequency Range: Avoid setting frequencies outside 4 kHz – 225 MHz
1. EEPROM Writes: Frequent saving can wear out EEPROM; only saves on long press
1. Si5351 Output: Only enabled when the telegraph key is pressed to prevent interference during reception
1. Step size 0 Behavior: When step size = 0, encoder rotates through bands instead of frequencies

***

# Troubleshooting
1. Display blank: Check OLED wiring (SDA/SCL), ensure display.begin() succeeds
1. Frequency jumps / unstable: Check encoder wiring and debounce; ISR is minimal for speed
1. Calibration not applied: Ensure ppb saved and EEPROM is valid

***

# Version Info
## Sketch Version: v2.3.5 (02Dec2026)
## Optimizations:
1. Reduced RAM usage (PROGMEM for strings/arrays)
1. Faster ISR for rotary encoder
1. Minimal display buffers for OLED
1. Si5351 frequency updates optimized for speed