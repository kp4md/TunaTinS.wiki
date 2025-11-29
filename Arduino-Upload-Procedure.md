# Arduino Upload Procedure

 

1. Prerequisite: computer with Internet access

1. Download the Arduino IDE from [arduino.cc/en/download](https://www.arduino.cc/en/software/) for your operating system and install it 

1. Download Arduino Sketch from [GitHub](https://github.com/kp4md/TunaTinS/releases/download/v2.2.1/TunaTinS_v2.2.1.ino) to a folder on your computer

1. Plug a Mini-USB data cable into the Nano and the other end to a USB port on the computer

1. Start the Arduino IDE

1. Click Tools then Board then Nano

1. Click Tools then Processor then ATMega328P; do NOT select ATMega328P (Old Bootloader)

1. Click Tools-then Port then COM4; ← (your COM port may be different. Use Device Manager to find this if needed)

1. Click Tools then Processor then ArduinoISP; do NOT select Arduino as ISP

1. Observe options in the lower right of the IDE window, for example:

1. Arduino Nano, ATMega328P on COM4 ← (use your COM port number here)

1. Click Tools-Manage Libraries and enter adafruit; a list of Adafruit libraries will list

1. Scroll down to Adafruit_SSD1306 and click Install

1. Click again in the Libraries Filter box and enter Etherkit

1. Scroll down to Etherkit Si5351 and click Install

1. Click Close to exit the Library Manager

1. Click File > Open, and navigate to, select and open the sketch file you just downloaded

1. Click on the checkmark icon (upper left under File) to compile

1. Click the Upload right-arrow icon (under Edit) and watch the LED's flash on the Nano