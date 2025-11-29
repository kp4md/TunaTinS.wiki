# Frequency Calibration Integration into Arduino Si5351 VFO code

Variations in the Si5351's quartz crystal tolerance can typically cause an output frequency error of up to 1 or 2 kHz in the HF range.  It is possible for the Si5351 to achieve a frequency accuracy of up to 0.1 ppm across its 4 kHz to 225 MHz operating range by calibrating it against an known primary frequency standard such as a receiver tuned to WWV on 10 MHz or with an accurate frequency counter.  Not only is this useful to assure operation on the intended frequency, but it also enables the Si5351 to serve as a general purpose secondary frequency standard over its full operating range.

Conveniently, in [the Etherkit Si5351 Arduino Library](https://github.com/etherkit/Si5351Arduino#Example), the third argument in the Si5351 initialization statement 

    si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, 0)

specifies the oscillator correction factor, a signed 32-bit integer of the parts-per-billion (ppb) value that the actual oscillation frequency deviates from the specified frequency.

Other published Arduino VFO sketches describe a frequency calibration procedure that requires measuring the difference of the Si5351 output frequency and its programmed frequency and [manually calculating the correction factor](https://lloydm.net/Demos/Si5351.html); 

> **_Correction Factor (PPB) = (Measured Frequency - Programmed Frequency)/Programmed Frequency x 1,000,000,000_**

or uploading [a separate Si5351 calibration sketch](https://github.com/etherkit/Si5351Arduino/tree/master/examples/si5351_calibration) that determines the correction factor using keyboard input to tune the Si5351 until its output matches a reference frequency.  In both cases, the procedure requires the inconvenience of loading another sketch into the Arduino IDE, manually editing the correction factor, recompiling, and uploading the VFO code into the Arduino, all of which can introduce errors.   

The better practice described here eliminates those extra tasks and increases user convenience by incorporating the frequency calibration calculations and storage into the main VFO sketch using: a few variables; several lines of code; and storing the ppb correction factor in non-volatile EEPROM memory.

## The Solution implemented in this TunaTinS_v2.2.1 sketch.

Here below is the added code using a 10.000000 MHz frequency counter or signal source, with references to lines in the [TunaTinS_v2.2.1 sketch](https://github.com/kp4md/TunaTinS/releases/download/v2.2/TunaTinS_v2.2.1.ino).

### Line 20:

Define an EEPROM address for the ppb calibration value; 

    #define EE_PPB 20  // EEPROM address to store ppb calibration value

### Lines 80-81 and 84-86:

Declare: the Boolean variable "CalMode" as a flag to indicate operation in Normal mode (False) or Calibration mode (true); the ppb correction factor as a 32 bit signed integer variable "ppb"; and variables tmpFreq, tmpBand (BandArray index), and tmpsa (StepArray index) to hold the Normal operating frequency while in the Calibration mode; 

	bool CalMode = false;
	long ppb = 0;  // will update from EEPROM in setup

	long oldFreq = 0;
	long tmpFreq = 0;
	uint8_t tmpBand = 0;
	uint8_t tmpstepIndex = 0;

### Lines 241-244:

Load the EEPROM data at the beginning of the Setup;

	// ---------- EEPROM load ----------
	void loadSettings() {
	  // load ppb calibration first
	  EEPROM.get(EE_PPB, ppb);
	  if (ppb < -1000000L || ppb > 1000000L) ppb = 0;  // sanity check

### and Lines 276-282:

	 // ---------- Setup ----------
	void setup() {
	  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);

	  loadSettings();  // loads ppb and defaults (sets ppb, Freq1, Band, stepIndex)

	  si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, ppb);

### Lines 391-408:

In the Loop, test for the Calibration Mode toggle which is an encoder button press between 500 and 2000 ms; 

    } else if (pressDuration >= 500) {  // medium press 500-2000 ms: toggle CalMode
      CalMode = !CalMode;
      if (CalMode) {  // if entering Calibration mode, initialize Freq to 10 MHz and ppb to 0
        tmpFreq = Freq1;
        tmpBand = Band;
        tmpstepIndex = stepIndex;
        Freq1 = 10000000L;
        ppb = 0;
        Band = 6;
        stepIndex = 5;
        si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, ppb);  // reinit with new ppb
      } else {                                         // if exiting Calibration mode, restore normal operating mode frequency, band and step size without saving stored ppb value to EEPROM
        Freq1 = tmpFreq;
        Band = tmpBand;
        stepIndex = tmpstepIndex;
      }
      deltaFreq = getStep((uint8_t)stepIndex);
      SetFreq(Band, Freq1);

### Lines 178-183:

While in Calibration mode, calculate the ppb correction factor from the display frequency and the 10.000000 MHz reference frequency and display it on the first display line;

      if (CalMode) {  // if in calibrate mode, display line 1 is ppb
        display.setCursor(0, 0);
        ppb = (10000000L - (long)freq) * 100L;
        display.print(F("Calibrate "));  // F() keeps string in flash
        display.print(ppb);
        display.print(F(" ppb"));

### Lines 368-377 and 384-390:

When the Si5351 output frequency is exactly 10.000000 MHz, the user presses the encoder button longer than 2 seconds while in Calibrate mode to: save the ppb correction factor into EEPROM memory; re-initialize the Si5351 with the new ppb value; toggle the CalMode flag to false (returns to Normal Mode); restore the Normal operating frequency, band and step size; Display "Saved!" for 1 second; and, refresh the frequency display.

    if (pressDuration >= 2000) {  // long press >2000 ms: save cal or defaults
      if (CalMode) {              // if Calibration mode, save new ppb to EEPROM
        EEPROM.put(EE_PPB, ppb);
        si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, ppb);  // reinit with new ppb
        CalMode = false;
        Freq1 = tmpFreq;
        Band = tmpBand;
        stepIndex = tmpstepIndex;
        deltaFreq = getStep((uint8_t)stepIndex);
        SetFreq(Band, Freq1);
      } else {  // if Normal mode, save new default startup freq to EEPROM
        eepromFreq.freq = Freq1;
        eepromFreq.Band = Band;
        eepromFreq.stepIndex = stepIndex;
        EEPROM.put(EE_ADDR, eepromFreq);
      }
      display.clearDisplay();  // display "Saved!" after either save to EEPROM
      display.setTextSize(2);
      display.setCursor(24, 10);
      display.print(F("Saved!"));
      display.display();
      delay(1000);
      Display_Freq(Freq1);              // restore normal frequency display

![Calibration Mode Display](https://github.com/kp4md/TunaTinS/blob/main/IMG_6385.JPG)