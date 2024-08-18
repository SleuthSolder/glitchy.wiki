# Theory of Power Glitching

## Intro
What are we really trying to do with power glitching? In the guide [First Power Glitching Attack](https://github.com/miswired/glitchy/wiki/Guide-%E2%80%90-First-Power-Glitching-Attack) we connect up the Glitchy to an Arduino Uno board and attempt to get it to run code that it should never run. See the guide for the explanation on that setup and code analysis. But why does it happen? Lets look at a successful Glitch Waveform.  
  
![SDS00001](https://github.com/user-attachments/assets/114f1640-1247-43e4-be64-0e44683feb9a)

## The Glitch
This is the waveform of the Arduino Uno's power line during a glitching attack. This particular capture was of a successful glitch where we tricked the core into jumping to the "unlock" code when we shouldn't have gone there. What we are doing is waiting for just the right moment to lower the voltage just enough that the Arduino malfunctions and the core mis-evaluates the if statement, but not so much we cause the whole chip to reset. We time the attack by having the Glitchy press the "Enter" key which causes the Arduino to run evaluate that if statement. 

While it's evaluating we short power(VCC) to GND for the chip. In the waveform above we see VCC starts at about 5.06V. Then we have the initial oscillation(wavy bit) as the capacitance of the bypass capacitor and any other board capacitance gets discharged. Then the voltage starts to fall. The VCC line falls to about 2.70V before we turn off the glitch. The total duration of the glitch is about 0.93uS, or 0.00000093 seconds. So a very very short amount of time. 

## Processor timing and tracing
The Arduino Uno clock speed is 16MHz, and the datasheet claims 1MIPS/MHZ, so that means it's executing 16 million instruction cycles per second. Or one instruction per 0.0000000625 seconds (0.06uS). To further complicate things most cores also take multiple instructions cycles to complete a some instructions. For us to accurately trace timing we would have to generate the assembly code from the Arduino IDE and compare how many instructions and register moves happen between initiating the button press as well as how many execution cycles each command takes. This is annoyingly difficult to do with the Arduino IDE. They have the assembly output disabled. But we can see that we are likely getting about 15 instruction cycles from the point of the glitch start to the end. So we are on the right timing order of catching the instruction at lest. 

## The process of finding the right glitch
What you are not seeing in this single capture is that we did about a hundred glitches before this, each one longer and deeper than the last, until we hit just the right amount. We run multiple attepts at each glitch width and then slightly increase the length and therefor depth of the glitch with each step. This sweep is what allows us to search for the right timing. When it finally hit this point, we managed to drop the voltage on the core in the Arduino that's evaluating that if condition just enough that it malfunctions, but then we immediately turn the glitch off, stop shorting the power, and the power returns to allow the Arduino to continue operating.  

A final note, even with the exact same setup, the timing can change by a few hundred nS easily each run. This isn't an exact science. There's a lot of factors that add variance in the required glitch duration.  

If you want to learn more about the circuitry, and how the FET on the Glitchy shorts the power on the Arduino, take a look at the circuit explanation of the Glitchy. 