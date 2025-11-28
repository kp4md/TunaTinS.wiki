# Frequency Calibration Integration into Arduino Si5351 VFO code

Variations in the Si5351's quartz crystal tolerance can typically cause an output frequency error of up to 1 or 2 kHz in the HF range.  It is possible for the Si5351 to achieve a frequency accuracy of up to 0.1 ppm across its 4 kHz to 225 MHz operating range by calibrating it against an known primary frequency standard such as a receiver tuned to WWV on 10 MHz or with an accurate frequency counter.  Not only is this useful to assure operation on the intended frequency, but it can also enable the Si5351 to serve as a general purpose secondary frequency standard over its operating range.

Conveniently, in [the Etherkit Si5351 Arduino Library](https://github.com/etherkit/Si5351Arduino#Example), the third argument in the Si5351 initialization statement 

    si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, 0)

specifies the oscillator correction factor, a signed 32-bit integer of the parts-per-billion (ppb) value that the actual oscillation frequency deviates from the specified frequency.

Other published Arduino VFO sketches describe a frequency calibration procedure that requires measuring the difference of the Si5351 output frequency and its programmed frequency and [manually calculating the correction factor](https://lloydm.net/Demos/Si5351.html); 

> **_Correction Factor (PPB) = (Measured Frequency - Programmed Frequency)/Programmed Frequency x 1,000,000,000_**

or uploading [a separate Si5351 calibration sketch](https://github.com/etherkit/Si5351Arduino/tree/master/examples/si5351_calibration) that determines the correction factor using keyboard input to tune the Si5351 until its output matches a reference frequency.  In both cases, the procedure requires the inconvenience of loading another sketch into the Arduino IDE, manually editing the correction factor, recompiling, and uploading the VFO code into the Arduino, all of which can introduce errors.   

The better practice described here eliminates those extra tasks and increases user convenience by incorporating the frequency calibration calculations and storage into the main VFO sketch using: a few variables; several lines of code; and storing the ppb correction factor in non-volatile EEPROM memory.

## The Solution implemented in this TunaTinS_v2.2 sketch.

Here below is the added code using a 10.000000 MHz frequency counter or signal source, with references to lines in the [TunaTinS_v2.2 sketch](https://github.com/kp4md/TunaTinS/releases/download/v2.2/TunaTinS_v2.2.ino).

### Line 20:

Define an EEPROM address for the ppb calibration value; 

    #define EE_PPB 20  // EEPROM address to store ppb calibration value

### Lines 80-81 and 84-86:

Declare: the Boolean variable "CalMode" as a flag to indicate operation in Normal mode (False) or Calibration mode (true); the ppb correction factor as a 32 bit signed integer variable "ppb"; and variables tmpFreq, tmpBand (BandArray index), and tmpsa (StepArray index) to hold the Normal operating frequency while in the Calibration mode; 

	bool CalMode = false;
	long ppb = 0;  // will update from EEPROM in setup

	long oldFreq = 0;
	long tmpFreq = 0;
	int tmpBand = 0;
	int tmpsa = 0;

### Lines 235-239:

Load the EEPROM data at the beginning of the Setup;

	// ---------- EEPROM load ----------
	void loadSettings() {
	  // load ppb calibration first
	  EEPROM.get(EE_PPB, ppb);
	  if (ppb < -1000000L || ppb > 1000000L) ppb = 0;  // sanity check

### and Lines 271-277:

	 // ---------- Setup ----------
	void setup() {
	  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);

	  loadSettings();  // loads ppb and user-defined startup default frequency (sets ppb, Freq1, Band, StepArray Index sa )

	  si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, ppb);

### Lines 387-404:

In the Loop, test for the Calibration Mode toggle which is an encoder button press between 500 and 2000 ms; 

	else if (pressDuration >= 500) {  // medium press 500-2000 ms: toggle CalMode
    CalMode = !CalMode;
    if (CalMode) {  // Calibration mode initializes Freq to 10 MHz and ppb to 0
      tmpFreq = Freq1;  // Store Normal operating Frequency, Band, and StepArray index
      tmpBand = Band;
      tmpsa = sa;
      Freq1 = 10000000L;  // initialize Freq to 10 MHz and ppb to 0
      ppb = 0;
      Band = 6;           // sets Band index to 6 (30m)
      sa = 5;             // sets StepArray index to 5 (100 Hz)
      si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, ppb);  // reinit with new ppb
    } else {                                         // Exiting Calibration mode restores normal operating mode frequency, band and step size without saving stored ppb value to EEPROM
      Freq1 = tmpFreq;                // Restore Normal operating Frequency, Band, and StepArray index
      Band = tmpBand;
      sa = tmpsa;
    }
    deltaFreq = getStep((uint8_t)sa);  // Set Step size from StepArray index
    SetFreq(Band, Freq1);              // Set Si5351 frequency

### Lines 179-184:

While in Calibration mode, calculate the ppb correction factor from the display frequency and the 10.000000 MHz reference frequency and display it on the first display line;

	if (CalMode) {
      display.setCursor(0, 0);  // if in calibrate mode display ppb
      ppb = (10000000L - (long)freq) * 100L;
      display.print(F("Calibrate "));  // F() keeps string in flash
      display.print(ppb);
      display.print(F(" ppb"));

### Lines 364-373 and 380-386:

When the Si5351 output frequency is exactly 10.000000 MHz, the user presses the encoder button longer than 2 seconds while in Calibrate mode to: save the ppb correction factor into EEPROM memory; re-initialize the Si5351 with the new ppb value; toggle the CalMode flag to false (returns to Normal Mode); restore the Normal operating frequency, band and step size; Display "Saved!! for 1 second; and, refresh the frequency display.

    if (pressDuration >= 2000) {  // long press >2000 ms: save cal or defaults
      if (CalMode) {  
        EEPROM.put(EE_PPB, ppb);  // if Calibration Mode store ppb to EEPROM, toggle CalMode to false, restore normal mode frequency and band
        si5351.init(SI5351_CRYSTAL_LOAD_8PF, 0, ppb);  // reinit with new ppb
        CalMode = false;
        Freq1 = tmpFreq;
        Band = tmpBand;
        sa = tmpsa;
        deltaFreq = getStep((uint8_t)sa);
        SetFreq(Band, Freq1);
      } else {  // if normal mode store user-defined startup frequency into EEPROM
        D1.freq = Freq1;
        D1.Band = Band;
        D1.sa = sa;
        EEPROM.put(EE_ADDR, D1);
      }
      display.clearDisplay();  // flash "Saved!" on display and refresh frequency display
      display.setTextSize(2);
      display.setCursor(24, 10);
      display.print(F("Saved!"));
      display.display();
      delay(1000);
      Display_Freq(Freq1);

![Calibration Mode Display](https://github.com/kp4md/TunaTinS/blob/main/IMG_6385.JPG)