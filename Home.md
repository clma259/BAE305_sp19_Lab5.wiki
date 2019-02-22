# Lab 5 - The Brain

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
The main purpose of this lab was to learn the basics of microcontrollers. We used an Arduino as the hardware for our microcontroller. We looked up code given on the Arduino website to get different components to work, as well as modifying the code to perform additional tasks. The first program we used turned a LED light on and off, one of the most basic programs available by Arduino. The second program read an amount of voltage going through a potentiometer and calculated the resistance. We then modified this program to display the voltage, to read a different pin connected to the potentiometer, and then read two pins connected to the potentiometer. The third program we used read a pushbutton and displayed either a 0 or a 1 to show if the button was pushed or not. We then modified this code to not only read the pushbutton but then to also control a LED. The last program we used to read an input from a potentiometer, converted the value to another value readable by an led, and to then either dim or brighten the LED.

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
For the modified digital read series:
Is the LED only on when the button is held or does each button press toggle the LED between on and off? The LED is on while the button is held, else it is off. 

# Discussion
Description of each program's operation and main sections of code:
1. Blink: This program has a LED turn on for one second and then turn off for another second. There are two major parts to the code: the initialization and the loop function. The initialization creates pin connected to the LED as the output and the loop function controls when the LED turns on, waits for a second, turns off, and then waits a second. 

2. Analog Read Serial: This program reads an analog input from the potentiometer. By passing voltage through the potentiometer, this program is able to measure the amount of resistance produced as an analog value. There are two major parts to this code as well: the initialization and the loop function. The initialization sets up the serial communication at 9600 bits of data per second. The loop function first reads the input value from the pin and then prints the value (values from 0 to 1023). 

3. Modified Analog Read Serial: We had to move the potentiometer, changing the program to now read both pins A0 and A1. Because of this, we needed to add a second input value to be read and results displayed in the loop function. We also had to change the input variables that were read by the code to 'Float' variables so they could be read as decimals instead of integers. Finally, we had to scale the function by dividing the input value read by 1024 and multiplying by 5. 

4. Digital Read Serial: This program monitors the state of a switch by using the serial port on the Aurdino and communication between the Arduino and the computer. This code has three main parts to it: initial pin, set up, and the loop function. The initial pin states which pin is connected to the switch. The set up initializes the serial communication at 9600 bites of data per second and makes the pushbutton as an input. Finally, the loop function reads the input pin, and prints the state of the pin as a value on the computer, 0 when the button is unpressed and 1 when the button is pressed. 

5. Modified Digital Read Serial: To modify this code, we first had to initialize two pins instead of just one, the pin connected to the pushbutton as well as the pin connected to the LED. Additionally, we had to add an input value to read if the button was currently pushed or not. Next, we changed the setup to read the pin with the pushbutton as the input and the pin connected to the LED as the output. Finally, we added an additional if and else statement in the loop function after the state of the pushbutton is read to turn the LED on if the button was pushed and turn it off when the button is not pushed.

6. Analog In Out Serial: This program reads an analog input pin, maps the results, and then uses that result to dim or brighten an LED. This code has four main parts: initial conditions, set up, loop function, and printing results. The initial conditions state which pins the potentiometer and the LED are attached to. It also states the initial values read from the potentiometer and output to the dim or brighten the LED. The set up initializes the serial communication at 9600 bites of data per second. The loop function first reads the input from the pin connected to the potentiometer. Next, it converts the value given by the potentiometer (0 to 1023) to the range to control the LED (0 to 225). The new converted value is then read and outputs by either turning on or off the LED. Finally, the print results section displays the values read by the potentiometer and the converted value to control the LED.