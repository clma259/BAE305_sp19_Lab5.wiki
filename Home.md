# Lab 5 - The Brain

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.

# Materials
* Wires
* Breadboard
* Yellow LED
* 2 Pinned Button
* (2) 10k Ohm Potentiometer
* 220 Ohm Resistor
* 10k Ohm Resistor
* SparkFun RedBoard - Programmed with Arduino & computer cord

# Assembly Procedures
For the following programs, we wired our arduino using the schematics given to us at https://www.arduino.cc/en/Tutorial, or by making slight modifications. 

### Blink
1. Wire from GND to pin 18a. 
2. First LED leg in pin 18e. 
3. Second LED leg in pin 22e.
4. 220 Ohm Resistor from pin 22d to 25d.
5. Wire from 25a to D13. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%202.46.43%20PM.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5718.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Blinkschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 28). Blink. Retrieved from https://www.arduino.cc/en/Tutorial/Blink


### Analog Read Serial 
1. 10k Ohm Potentiometer placed in pin 15h, 16g, and 17h.
2. Wire from 5V to pin 15i.
3. Wire from GND to pin 17i.
4. Wire from A0 to pin 16i.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%202.55.43%20PM.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%202.54.32%20PM.png" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5722.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/AnalogReadSerialschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 28). Analog Read Serial. Retrieved from https://www.arduino.cc/en/Tutorial/AnalogReadSerial


### Modified Analog Read Serial With Two Potentiometers 
1. 10k Ohm Potentiometer placed in pins 15h, 16g, and 17h.
2. Wire from 5V to pin 6j.
3. Wire from GND to pin 17i.
4. Wire from A0 to pin 16i.
5. Wire from pin 6i to 15i. 
6. 10k Ohm Potentiometer placed in pins 20h, 21g, and 22h.
7. Wire from pin 6h to 20i.
8. Wire from A1 to pin 21i.
9. Wire from GND to pin 22i.  

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%202.52.43%20PM.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5725.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/AnalogReadModifiedschem.png" align="center" height="250"  ></a>


### Digital Read Serial 
1. Wire from GND to ground strip on breadboard.
2. Wire from 5V to power strip on breadboard.
3. Switch placed in pins 31c and 33c.
4. Wire from power strip to 33a.
5. Wire from 31e to D2.
6. 10k Ohm Resistor placed in pins 31a and 37c.
7. Wire from ground strip to pin 37b. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%202.55.28%20PM.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%203.06.57%20PM.png" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5727.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/DigitalReadSerialschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 29). Digital Read Serial. Retrieved from https://www.arduino.cc/en/Tutorial/DigitalReadSerial


### Modified Digital Read Serial With LED
1. Wire from GND to ground strip on breadboard.
2. Wire from 5V to power strip on breadboard.
3. Switch placed in pins 31c and 33c.
4. Wire from power strip to 33a.
5. Wire from 31e to D2.
6. 10k Ohm Resistor placed in pins 31a and 37c.
7. Wire from ground strip to pin 37b. 
8. Wire from GND to pin 12c. 
9. First LED leg in pin 12e. 
10. Second LED leg in pin 14e.
11. 220 Ohm Resistor from pin 14d to 17d.
12. Wire from 17c to D13. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%203.41.59%20PM.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/IMG_5729.JPG" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/DigitalReadModifiedLEDschem.png" align="center" height="250"  ></a>


### Analog In Out Serial
1. Wire from GND to pin 18a. 
2. First LED leg in pin 18e. 
3. Second LED leg in pin 22e.
4. 220 Ohm Resistor from pin 22d to 25d.
5. Wire from 25a to D9. 
6. 10k Ohm Potentiometer placed in pins 15h, 16g, and 17h.
7. Wire from 5V to pin 6j.
8. Wire from GND to pin 17i.
9. Wire from A0 to pin 16i.
10. Wire from pin 6i to 15i. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%203.42.44%20PM.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/Screen%20Shot%202019-02-14%20at%203.44.49%20PM.png" align="center" height="250"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab5/blob/master/AnalogInOutSerialschem.PNG" align="center" height="250"  ></a>

SM. (2015, July 28). Analog In Out Serial. Retrieved from https://www.arduino.cc/en/Tutorial/AnalogInOutSerial





# Test Equipment
List multimeters and other equipment used for testing and creating results.




# Test Procedures  

### Blink

### Analog Read Serial 

### Modified Analog Read Serial With Two Potentiometers 

### Digital Read Serial 

### Modified Digital Read Serial With LED

### Analog In Out Serial


How did you test the system to get your results




# Test Results
What are your results?

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

### Directly from the Lab
Describe the main sections (declarations, setup, & loop) of an Arduino program and what each section does.Provide a short description of each example program’s operation. Include a schematic for any circuits built for the example programs.
Provide code snippets showing the program modifications you performed. Describe how these modifications worked. If the modifications changed the circuits, include updated schematics.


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