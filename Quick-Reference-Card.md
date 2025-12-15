# Tuna Tin S QRP – Quick Reference Card
**Version 2.3.1 – Arduino Nano + SSD1306**

***

## Rotary Encoder
**Action Mode / Effect**
* **Rotate** →               Adjust Digit / Select Digit (depends on Encoder Mode)
* **Short Press <500 ms** →   Toggle Encoder Mode (Digit Select ↔ Digit Adjust)
* **Medium Press 500-1500 ms** →   Toggle Straight Key ↔ Iambic Keyer Mode
* **Long Press 1.5–3 s** →   Toggle Calibration Mode ↔ Normal Operation Mode
* **Very Long Press >3 s** →       Save calibration (Calibration Mode) or user-defined default startup frequency (Normal Mode)

***

## Encoder Modes
### Frequency Digit Adjust Mode (default)
* **Rotate** → adjust frequency by current step size
* The Step size appears in the bottom display line and as an underline cursor under the digit being tuned. Quickly tap the encoder button once to toggle the encoder to Digit Select Mode.
### Digit Select Mode
* **Rotate** → select step/digit for fine adjustment.
* The selectable step sizes are: 1 MHz, 100 kHz, 10 kHz, 1 kHz, 100 Hz, 10 Hz, 1 Hz, and Band change. Quickly tap the encoder button again to toggle it back to Digit Adjust Mode.

***

## Calibration Mode
* **Enter: Medium press (0.5–2s)** →  Initializes ppb to zero and the OLED display to 10000.000 kHz. The top line shows: Calibrate 0 ppb.
* **Rotate** → adjust calibration for zero beat in receiver or 10.000000 MHz on frequency counter.
* **Long press (>2s)** → save new ppb to EEPROM, apply it to the Si5351, and return to normal operating mode.
* **Exit → medium press (0.5-2s)** →  to toggle back to normal operating mode without storing the new ppb value.

***

## Step Sizes / Bands
**Step Index / Step Size**

* 0 →  Band change
* 1 →  1 MHz
* 2 →  100 kHz
* 3 →  10 kHz
* 4 →  1 kHz
* 5 →  100 Hz
* 6 →  10 Hz
* 7 →  1 Hz

* **Band Indices (0–14):** 2200, 630, 160, 80, 60, 40, 30, 20, 17, 15, 12, 10, 6, 2, 1.25 meters
* **60m Band** uses 5 predefined FCC channels (5332–5405 kHz) for USA

***

## Display Layout
* **Top Line** -> Band name or Calibrate XXX ppb
* **.** -> Active Display Line indicator
* **Large Text** -> Frequency (kHz)
* **Bottom Line** -> Step size or 60m Channel number

**Examples:**

**Normal Mode (40m, 1 kHz step)**

* 40m Freq (kHz) <- top line (band name)
* . <- small dot shows Digit Adjust Encoder Mode
* 7030.000 <- large frequency display
* Step 1 kHz <- bottom line (step size)

**Calibration Mode**

* Calibrate 102200 ppb <- top line shows current calibration
* . <- small dot shows Digit Adjust Encoder Mode
* 9998.978 <- large frequency reference
* Step 1 Hz <- bottom line (step size)

**60m Band (Channel 1)**

* 60m Freq (kHz) <- top line (band name)
* . <- small dot shows Channel Selection Encoder Mode
* 5332.000 <- large frequency display
* Channel 1 <- bottom line (Channel #)

***

## TR / Transmit Switch

* LOW → Enable Si5351 output (TX)
* HIGH → Disable output (RX)

***

## EEPROM & Defaults

* User-defined frequency, band, and step saved to EEPROM on long press in Normal Mode
* Calibration (ppb) saved to EEPROM on long press in Calibration Mode
* Auto-loaded on power-up

***

## Frequency Limits

* Normal bands: 4 kHz – 225 MHz
* 60m Band: predefined FCC channels 1–5 for USA
* Step 0 → changes band

***

This provides a complete operational reference without consulting the full manual.

**16 November 2025**

**Contact Carol Milazzo at kp4md@arrl.net**