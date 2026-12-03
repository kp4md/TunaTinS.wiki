# Tuna Tin S QRP – Quick Reference Card
**Version 2.3.5 – Arduino Nano + SSD1306**

***

## Rotary Encoder
**Action Mode / Effect**
* **Rotate** →               Adjust Digit / Select Digit (depends on Encoder Mode)
* **Short Press <500 ms** →   Toggle Encoder Mode (Digit Select ↔ Digit Adjust)
* **Medium Press 500-1500 ms** →   Toggle Straight Key ↔ Iambic Keyer Mode
* **Press, hold and rotate** → Adjust Keyer speed in Iambic Keyer Mode, Adjust Semi Break-in Hang Time in Straight Key Mode
* **Two Quick Taps <350 ms** →   Toggle Sidetone (Off ↔ On)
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

## Keyer Select Mode
**Medium press (0.5-1.5s)** →  Toggles between Straight Key Mode and Iambic Keyer Mode

## Keyer Adjust Mode
**Press, hold and rotate** → Adjusts iambic keyer speed and Semi Break-in hang time between 8 wpm and 40 wpm

***

## Calibration Mode
* **Enter: Long press (1.5–3s)** →  Initializes ppb to zero and the OLED display to 10000.000 kHz. The top line shows: Calibrate 0 ppb.
* **Rotate** → adjusts calibration for zero beat in receiver or 10.000000 MHz on frequency counter.
* **Exit → Long press (1.5-3s)** →  restores the previous ppb value and exits the calibration mode.
* **Very long press (>3s)** → saves new ppb to EEPROM, applies it to the Si5351, and exits the calibration mode.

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

* **Band Indices (0–15):** 2200, 630, 160, 80, 60 (Channel mode), 60, 40, 30, 20, 17, 15, 12, 10, 6, 2, 1.25 meters
* **60m Band** uses Channel mode for 5 predefined USA 60m channels (5332–5405 kHz) or Frequency mode for WRC-15 5351.5-5366.5 Hz band

***

## Display Layout
* **Top Line** -> Band name or Calibrate XXX ppb, "*" during RF output, "TX" or "RX" antenna relay status
* **.** -> Active Display Line indicator
* **Large Text** -> Frequency (kHz)
* **Bottom Line** -> Step size or 60m Channel number

**Examples:**

**Normal Mode (40m, 1 kHz step)**

* 40m Freq (kHz) <- top line (band name) & TX or RX
* . <- small dot shows Digit Adjust Encoder Mode
* 7030.000 <- large frequency display
* Step 1 kHz <- bottom line (step size) & Straight Key or Keyer Speed wpm

**Calibration Mode**

* Calibrate 102200 ppb <- top line shows current calibration
* . <- small dot shows Digit Adjust/Select Encoder Mode
* 9998.978 <- large frequency reference
* Step 1 Hz <- bottom line (step size)

**60m Band (Channel mode)**

* 60m Freq (kHz) <- top line (band name) & TX or RX
* . <- small dot shows Channel Selection Encoder Mode
* 5332.000 <- large frequency display
* Channel 1 <- bottom line (Channel #) & Straight Key or Keyer Speed

***

## TR / Transmit Switch

* LOW → Manually activates antenna relay (MOX Operation)
* HIGH → Telegraph key/paddle automatically activates antenna relay (Semi Break-in Operation)

***

## EEPROM & Defaults

* User-defined frequency, band, step size and keyer speed saved to EEPROM on very long press (>3s) in Normal Mode
* Calibration (ppb) saved to EEPROM on very long press (>3s) in Calibration Mode
* Auto-loaded on power-up

***

## Frequency Limits

* Normal bands: 4 kHz – 225 MHz
* 60m Band: 60CHm predefined FCC USA channels 1–5 or 60m continuous tuning for WRC-15 5351.5-5366.5 kHz band
* Step size 0 → changes band

***

This provides a complete operational reference without consulting the full manual.

**02 December 2026**

**Contact Carol Milazzo at kp4md@arrl.net**