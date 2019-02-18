# Lab 5 - The Brain

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.

# Materials
* Wires
* SparkFun RedBoard - Programmed with Arduino with computer cord

# Assembly Procedures

### Blink
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5718.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Blinkschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 28). Blink. Retrieved from https://www.arduino.cc/en/Tutorial/Blink


### Analog Read Serial 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5722.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/AnalogReadSerialschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 28). Analog Read Serial. Retrieved from https://www.arduino.cc/en/Tutorial/AnalogReadSerial


### Modified Analog Read Serial With Two Potentiometers 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5725.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/AnalogReadModifiedschem.png" align="center" height="250"  ></a>


### Digital Read Serial 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5727.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/DigitalReadSerialschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 29). Digital Read Serial. Retrieved from https://www.arduino.cc/en/Tutorial/DigitalReadSerial


### Modified Digital Read Serial With LED
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5729.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/DigitalReadModifiedLEDschem.png" align="center" height="250"  ></a>


### Analog In Out Serial
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/AnalogInOutSerialschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 28). Analog In Out Serial. Retrieved from https://www.arduino.cc/en/Tutorial/AnalogInOutSerial



Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

# Test Equipment
List multimeters and other equipment used for testing and creating results.

# Test Procedures  (include pictures of code here)
How did you test the system to get your results

# Test Results
What are your results?

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

# Directly from the Lab

II.	Open the blink program (Basics->Blink) and download it to the Arduino. What does this program do? What are the major sections of the computer program and what does each section do? More information on this program is available at http://arduino.cc/en/Tutorial/Blink. 
- Turns LED on for one second and turns it off for one second. (220 ohm resistor)
- Major sections: https://www.arduino.cc/en/Tutorial/Blink

III.	Next open the sample program Analog Read Serial (Basics->AnalogReadSerial) and run it on the Arduino. Connect the hardware as described in the program or see the example page at http://arduino.cc/en/Tutorial/AnalogReadSerial for more detailed directions. Demonstrate this program operating properly.
-10k ohm potentiometer
-values from 0 to 1023

IV.	Modify Analog Read Serial to display volts on the serial output instead of A/D counts.
-Scaling function: divide by 1024.0 and multiply by 5. (Needed to change so we have decimals instead of integers). Declare a variable as a 'Float' instead of 'int'

V.	Change the program to read A1 instead of A0 and move the potentiometer. Then change the program to read both A1 and A0 (get 2 pots for this step).


VI.	Open DigitalReadSerial (Basics->DigitalReadSerial). Set up the switch circuit as described in the program. Demonstrate the program operating correctly. Documentation is available at http://arduino.cc/en/Tutorial/DigitalReadSerial. 
-10k ohm resistor
-2 pin switch
-changes to 1 when button pressed and back to 0 when unpressed.

VII.	Modify DigitalReadSerial to control an LED. You can decide on the logic used. Is the LED only on when the button is held or does each button press toggle the LED between on and off.
-220 ohm and 10k ohm resistor
-LED is on while button is held, else it is off. 

VIII.	Finally, open AnalogInOutSerial. Online documentation with schematics is available at http://arduino.cc/en/Tutorial/AnalogInOutSerial. Demonstrate this program’s operation.
-10k ohm potentiometer
-220 ohm resistor
-1023 pot = brightest light
