Components
Raspberry Pi
Breadboard
Red, yellow, and green LEDs
220-ohm resistors (for each LED)
Jumper wires 


Hardware setup
1.Place the LEDs on the breadboard, ensuring the anode (longer leg) and cathode (shorter leg) are in different rows. 
2.Connect a 220-ohm resistor from the anode of each LED to a separate GPIO pin (e.g., Red to pin 18, Yellow to pin 14, Green to pin 15, as shown in Scholars' Lab). 
3.Connect the cathode of each LED to the ground (GND) rail of the breadboard. 
4.Connect a jumper wire from the breadboard's ground rail to a GND pin on the Raspberry Pi. 



Software (Python)
1.Write a Python script that uses a library like RPi.GPIO to control the GPIO pins. 
2.The script will cycle the LEDs through the standard sequence (e.g., Green, Yellow, Red, and back to Green). 
3.Use the time.sleep() function to set the duration for which each light stays on, creating a timed sequence. 
4.Use a while loop to continuously repeat the sequence. 
