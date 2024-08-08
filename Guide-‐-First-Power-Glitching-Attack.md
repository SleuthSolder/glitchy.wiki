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
  
Now we need to solder the wires to the board. While the wire colors don't really matter, traditionally red is used for positive and black negative or ground. We do need to keep track of which one is which for when we connect to the Glitchy. So I recommend following along. The positive is on the left side of the image and the ground to the right. Here is a closeup of the soldering.  
  
![20240801_152739](https://github.com/user-attachments/assets/84c0ae3e-de6c-45a7-b1eb-8f36dbf8bb3b)
  
## Connecting the Arduino to the Glitchy
We now need to connect the power wires to the crowbar FET (Field Effect Transistor) on the Glitchy. This FET is a high current electrical switch that we can turn on and off really quickly to briefly short power to the Arduino. The goal is we short it just long enough to make the Arduino mess up, but not enough that we make it completely reset.  

Connect the two wires you just soldered to the Glitchy's Glitch screw terminals. Positive (red) to the side marked + and negative/GND (black) to the side marked -.  
  
![20240801_153815](https://github.com/user-attachments/assets/762069d5-fed8-4f3e-a16c-76cacc695662)
  
  
**IMPORTANT**  
We need to make sure we connect the Arduino's GND to the Glitchy's GND. This is needed for us to effectively turn the FET on and off. We also need it to create a common reference for the enter switch signal we will be driving and the unlocked signal we will be monitoring. We do this by using one of the male to male jumper wires and putting in in the header on both boards marked GND.  
  
![20240801_153827](https://github.com/user-attachments/assets/ccf697e7-1f51-4994-8e02-3813cdd2b882)
  
  
Next we need to connect the wires between the boards for sending an enter command and a wire to detect the pin going high indicating the glitch was a success. These two represent something like the enter key on a keypad you press and the electronic lock checks your password. And the unlocked signal represents something like an indicator LED or door latch power signal form the lock that we are monitoring. Of course here, we are using this as a controlled lab setup so they are just pins going high and low.  

Glitchy pin /Arduino pin
11 / 11
12 / 12  
  
![20240806_222526](https://github.com/user-attachments/assets/2aca6811-1d09-4adf-9771-5714e5128b11)
  
  
![20240806_222558](https://github.com/user-attachments/assets/c19f83cc-5084-4d22-a91b-15d594d36d17)
  
  
