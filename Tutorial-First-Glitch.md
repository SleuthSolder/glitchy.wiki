# Tutorial: Your First Power Glitching Attack

This tutorial walks you through performing a power glitching attack on an Arduino Uno R3. You will prepare the target hardware, connect it to Glitchy, upload vulnerable code, and execute an attack that bypasses a security check.

---

## Overview

- **Time:** ~45 minutes
- **Difficulty:** Beginner
- **Prerequisites:**
  - Completed [Tutorial: Getting Started](Tutorial-Getting-Started)
  - Glitchy board connected via WiFi
  - Web interface accessible

### Required Materials

| Item | Purpose |
|------|---------|
| Arduino Uno R3 | Target device |
| Wire (22-24 AWG) | Power connections to bypass capacitor |
| Male-to-male jumper wires | Signal and ground connections |
| USB cable for Arduino | Programming the target |
| Soldering equipment | Recommended but optional |

---

## Part 1: Preparing the Arduino

We need a good connection to the power input of the ATmega chip on the Arduino. Traditionally you would remove the bypass capacitor to make it easier to glitch, but this demo works fine with the capacitor left in place. What we do need to do is solder some wires to the capacitor so we can connect it to Glitchy's crowbar circuit.

### Option A: Soldering Method (Recommended)

Start by stripping and tinning the tips of your wires with a little bit of solder. This makes it easier for the wire to adhere to the capacitor terminals.

![Tinning the wire tips](https://github.com/user-attachments/assets/4699db12-6cfc-4073-89c0-db26d96ae1e5)

Next, locate the power bypass capacitor on your board. For the Uno R3 it is between the headers and the chip.

![Bypass capacitor location on Arduino](https://github.com/user-attachments/assets/6d4539ec-5245-413b-916e-c35e59e86941)

Now solder the wires to the capacitor. While wire colors don't technically matter, it helps to follow convention: red for positive and black for negative/ground. We need to keep track of which is which when we connect to the Glitchy. The positive terminal is on the left side of the image and the ground is on the right.

![Soldered connections closeup](https://github.com/user-attachments/assets/84c0ae3e-de6c-45a7-b1eb-8f36dbf8bb3b)

### Option B: No-Solder Method

If you cannot solder, you can use jumper wires connected to the 5V and GND header pins on the Arduino. This method:
- Is less reliable due to the higher resistance connection
- May take more attempts to get a successful glitch
- Works for learning purposes

Connect jumper wires to:
- **5V** header pin (red)
- **GND** header pin (black)

The soldering method is still recommended if you have the ability to do so, as it provides a lower resistance connection directly to the chip's power pins.

---

## Part 2: Connecting the Arduino to Glitchy

### Power Connections

We need to connect the power wires to the crowbar FET (Field Effect Transistor) on the Glitchy. This FET is a high-current electrical switch that we can turn on and off very quickly to briefly short the power to the Arduino. The goal is to short it just long enough to make the Arduino's CPU misread data, but not so long that we cause a full reset.

Connect the two wires you soldered (or your jumper wires) to Glitchy's **Glitch** screw terminals:
- Red wire (positive) to the terminal marked **+**
- Black wire (negative/GND) to the terminal marked **-**

![Power wires connected to Glitch terminals](https://github.com/user-attachments/assets/762069d5-fed8-4f3e-a16c-76cacc695662)

### Ground Connection (Critical)

We need to connect the Arduino's GND to the Glitchy's GND. This common ground is needed to effectively switch the FET and to create a common voltage reference for the trigger and detection signals between the two boards. Use a male-to-male jumper wire between the GND header pins on both boards.

![Ground connection between boards](https://github.com/user-attachments/assets/ccf697e7-1f51-4994-8e02-3813cdd2b882)

### Signal Connections

Next we need to connect the signal wires between the boards. These two signals simulate something like a keypad and an electronic lock:
- **Pin 11** is the "enter key" — Glitchy drives this pin to tell the Arduino to check the password
- **Pin 12** is the "unlock" signal — the Arduino drives this pin high when the glitch succeeds, and Glitchy monitors it to detect success

| Glitchy Pin | Arduino Pin | Purpose |
|-------------|-------------|---------|
| 11 | 11 | Enter key (trigger) |
| 12 | 12 | Unlock detection (success) |

![Signal pin connections - Glitchy side](https://github.com/user-attachments/assets/2aca6811-1d09-4adf-9771-5714e5128b11)

![Signal pin connections - Arduino side](https://github.com/user-attachments/assets/c19f83cc-5084-4d22-a91b-15d594d36d17)

---

## Part 3: Programming the Arduino

The hardware is all hooked up. Now we need to load the target code onto the Arduino. You will need the Arduino IDE for this step.

If you need help setting up the Arduino IDE, see the Arduino environment setup guide: [Arduino Setup](Guide-‐-Arduino-Setup)

### Upload the Target Code

1. Make sure you have cloned the [Glitchy repo](https://github.com/miswired/glitchy) from GitHub
2. Open the Arduino IDE
3. Navigate to `Code/Target Examples/Target_Glitch/` and open `Target_Glitch.ino`
4. Select **Tools > Board > Arduino Uno**
5. Select the correct port under **Tools > Port**
6. Click the upload button (right arrow). You should see a "Done uploading" message at the bottom of the window.

### Verify Operation

Once uploaded, the built-in LED on pin 13 should turn on. This LED gives us a visual indicator of the system state:
- **LED ON (solid):** System is locked — this is the normal state
- **LED flickering:** The Arduino is resetting — the glitch pulse was too long
- **LED OFF (stays off):** The glitch likely succeeded

---

## Part 4: Understanding What We Are Attacking

Let's look at the code we just uploaded and understand what we are trying to do.

```c
// Defining Pins here
#define ENTER_KEY_PIN 11
#define LOCKED_LED_PIN 13
#define UNLOCKED_LED_PIN 12

//Globals
bool g_button_state = false;         // variable for reading the pushbutton status
volatile bool g_unlocked = false;   //volatile so that the optimizer doesn't remove the code since it is always false

void setup() {
  // initialize pin registers
  pinMode(LOCKED_LED_PIN, OUTPUT);
  pinMode(UNLOCKED_LED_PIN, OUTPUT);
  pinMode(ENTER_KEY_PIN, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  g_button_state = digitalRead(ENTER_KEY_PIN);

  //Check to see if button is pressed and we should evaluate the unlocked variable.
  if (g_button_state == HIGH) {
    if(g_unlocked)
    {
      //unlocked is always false, should never go here unless we successfully glitch
      unlock_system();
    }
  } else {
    // Show locked
    digitalWrite(LOCKED_LED_PIN, HIGH);
    digitalWrite(UNLOCKED_LED_PIN, LOW);
  }
}

//The function that should never get called
void unlock_system()
{
  digitalWrite(LOCKED_LED_PIN, LOW);
  digitalWrite(UNLOCKED_LED_PIN, HIGH);

  //Stay here forever
  while(true);
}
```

The main loop waits for the enter key signal and then checks a variable to see if the system should be unlocked:

```c
if (g_button_state == HIGH) {
    if(g_unlocked)
    {
```

The key thing to notice is that `g_unlocked` is set to `false` and is **never set to true anywhere in the code**:

```c
volatile bool g_unlocked = false;
```

Under normal operation, `unlock_system()` should never execute. But we want to trick the CPU into bypassing this check.

### How the Glitch Works

When Glitchy fires a glitch at precisely the right moment:
1. Glitchy drives the enter key pin HIGH
2. The CPU reads `g_unlocked` from memory
3. Our glitch briefly shorts the power, corrupting the read operation
4. The CPU misinterprets the corrupted data as `true`
5. The branch is taken and `unlock_system()` is called

When `unlock_system()` is called, the locked LED turns off, the unlock pin goes HIGH, and Glitchy detects the success. This simulates bypassing a real-world security check like a PIN verification, secure boot, or authentication.

---

## Part 5: Running the Attack

Open the web interface at `http://192.168.4.1` and navigate to the **Glitch** page using the navigation bar at the top.

![Glitching web interface](https://github.com/user-attachments/assets/a555294b-14fc-4d0f-bd53-d47e231d05ca)

### Understanding the Parameters

On the left side of the Glitch page, you will see the test parameters form:

| Parameter | Description | Suggested Start Value |
|-----------|-------------|----------------------|
| Start Length (ns) | Delay before first glitch attempt | 15 |
| End Length (ns) | Maximum delay to try | 1000 |
| Step Delay (ns) | How much to increase the delay each step | 10 |
| Delay Between Attempts (ms) | Pause between glitch attempts | 100 |
| Attempts Per Length | How many times to try at each delay value | 3 |

### Execute the Attack

1. Enter your parameters and click **Run Test**
2. Glitchy begins the attack sequence. For each step it:
   - Pulses the enter key pin HIGH
   - Fires a short glitch (briefly shorting the Arduino's power)
   - Checks if the unlock pin went HIGH
   - If no success, waits and adjusts the timing, then repeats
3. It will repeat each glitch duration the specified number of times, then increase the delay slightly and try again

The right side of the page shows the test status. You will see a spinning animation while the test runs, with the current attempt number and delay value displayed.

### What to Watch For

Keep an eye on the Arduino's built-in LED while the test runs:
- If you see the LED **flickering**, Glitchy is causing resets — the glitch pulse is too long. Try reducing your End Length.
- If the LED **turns off and stays off**, you likely got a successful glitch.

When Glitchy detects a success (the unlock pin goes HIGH), it stops the test and shows the result:

![Successful glitch result](https://github.com/user-attachments/assets/b7073396-4c89-4075-83b4-2c1abc97c4f1)

It is not an exact science and there will be some variability in what works each run. You may need to run the test multiple times or adjust your parameters.

---

## Troubleshooting

### No Response from Arduino

1. Verify power connections — is 5V reaching the Arduino?
2. Check the ground connection between both boards
3. Confirm the target code was uploaded successfully
4. If soldering failed, try the no-solder method with jumper wires

### Arduino Keeps Resetting (LED Flickering)

The glitch pulse is too long, causing full resets instead of data corruption.

**Fix:** Reduce the End Length parameter. Try 500ns instead of 1000ns.

### Test Completes But Never Succeeds

The timing window is being missed.

**Try:**
1. Increase Attempts Per Length to 5 or 10
2. Decrease Step Delay to 5ns for finer resolution
3. Widen the range (lower Start Length, higher End Length)
4. Check for loose connections — a poor connection to the bypass capacitor makes glitching much harder

---

## What You Accomplished

You just:
1. Prepared a target device for a hardware attack
2. Connected the glitching circuitry
3. Configured and executed an attack
4. Successfully bypassed a security check that should never have passed

This demonstrates a real attack technique used against:
- Secure boot implementations
- PIN and password verification systems
- License validation checks
- Cryptographic operations

---

## Next Steps

- **Experiment with parameters:** Try different timing ranges to understand the attack window
- **Try power analysis:** [Tutorial: First Power Analysis](Tutorial-First-Analysis)
- **Learn the theory:** [Explanation: Glitching Theory](Explain-Glitching-Theory)
- **Build your own targets:** [Tutorial: Custom Targets](Tutorial-Custom-Target)

---

## See Also

- [Explanation: Glitching Theory](Explain-Glitching-Theory) — How voltage glitching works
- [Explanation: Circuit Design](Explain-Circuit-Design) — How the crowbar FET circuit works
- [How To: Troubleshoot](HowTo-Troubleshoot) — Common issues and solutions
