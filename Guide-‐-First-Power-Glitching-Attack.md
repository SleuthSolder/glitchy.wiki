## Intro
This page will quickly walk you through a power glitching attack on an Arduino Uno R3.
If you purchased a kit you should have everything you need already. If you didn't you will need:
- An Arduino Uno R3
- Wire to solder onto the bypass capacitor and connect to Glitchy's screw terminals
- Male to Male jumper wire
- USB cable or power source for the Uno

## Preparing the Arduino
We need to have a good connection to the power input of the ATMEGA chip on the Arduino. Traditionally you remove the capacitor to make it easier to glitch, but this demo works just fine with leaving the capacitor on. What we do need to do is solder some wires to the capacitor.  

Start by striping and "tinning" the tips of your wires with a little bit of solder to make it easier for the wire to adhere to the capacitor terminals.  
  
![20240801_152130](https://github.com/user-attachments/assets/4699db12-6cfc-4073-89c0-db26d96ae1e5)
  
Next, locate the power capacitor on your board. For the Uno R3 it's between the headers and the chip here.  
  
![20240801_152209](https://github.com/user-attachments/assets/6d4539ec-5245-413b-916e-c35e59e86941)
  

