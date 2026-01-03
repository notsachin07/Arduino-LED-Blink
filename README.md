# Arduino Two LED Blink

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Arduino](https://img.shields.io/badge/Arduino-UNO-brightgreen)
![Difficulty: Beginner](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status: Active](https://img.shields.io/badge/Status-Active-success)

> A beginner-friendly Arduino project with **live Wokwi simulation**!

## 🌟 Try the Simulation First!

### ▶️ [OPEN WOKWI SIMULATION](https://wokwi.com/projects/452110063877360641)

**Click the Play (▶) button to see the circuit in action - no hardware needed!**

Benefits of trying the simulation first:
- ✅ See LEDs blinking instantly
- ✅ Understand circuit behavior visually
- ✅ Test without buying components
- ✅ Zero risk of damaging parts
- ✅ Learn at your own pace

---

## 📋 Project Overview

This project uses an Arduino microcontroller to control two LEDs connected to digital pins 10 and 11. The LEDs blink alternately with a 500ms delay, creating a simple light show perfect for understanding Arduino basics.

### Learning Outcomes
- Understand Arduino pin modes (OUTPUT)
- Learn digitalWrite() function
- Master delay() timing control
- Practice breadboard circuit building
- Gain confidence with hardware programming

## 🔧 Components Required

| Component | Quantity | Notes |
|-----------|----------|-------|
| Arduino Uno | 1 | Microcontroller board |
| LED (Red) | 2 | 5mm standard LEDs |
| Resistor | 2 | 220Ω current-limiting resistors |
| Jumper Wires | 6+ | Male-to-male connectors |
| Breadboard | 1 | Solderless breadboard |
| USB Cable | 1 | USB A-B cable for programming |

## 🔌 Circuit Connections

![Circuit Connection](./circuit/simulation-circuit.png)

Arduino Pin 10 → Resistor (220Ω) → LED1 Anode → GND

Arduino Pin 11 → Resistor (220Ω) → LED2 Anode → GND


**Detailed wiring:**
1. Connect LED1 anode (longer leg) to 220Ω resistor
2. Connect resistor to Arduino Pin 10
3. Connect LED1 cathode (shorter leg) to GND rail
4. Repeat steps 1-3 for LED2 using Pin 11

## 📸 Hardware Setup

See `circuit/breadboard_setup.jpg` for visual reference of the physical setup.  
![breadboard_setup](./circuit/breadboard_setup.jpeg)

## 🚀 Getting Started

### Prerequisites
- Arduino IDE (v2.0 or higher) - [Download here](https://www.arduino.cc/en/software)
- Arduino Uno board
- USB cable
- Components (see Components section)

### Installation Steps

1. **Clone this repository:**
   ```bash
   git clone https://github.com/notsachin07/Arduino-LED-Blink.git
   cd Arduino-LED-Blink
   ```

2. **Open Arduino IDE**
- Launch Arduino IDE
- Go to File → Open
- Navigate to src/twoLedBlink.ino

3. **Connect Arduino**
- Connect Arduino Uno via USB cable
- Arduino IDE should auto-detect the board
- If not: Tools → Board → Arduino AVR Boards → Arduino Uno

4. **Select Port**
- Tools → Port → COM(X) [Arduino Uno]
- On Linux: /dev/ttyUSB0 or /dev/ttyACM0
- On Mac: /dev/cu.usbmodem*

5. **Upload Code**
- Click Upload button (→ icon)
- Wait for "Upload complete" message
- LEDs should start blinking!

### 💡 How It Works
**LOOP ITERATION:**
1. Set Pin 10 (LED1) HIGH, Pin 11 (LED2) LOW
2. Wait 500ms → LED1 glows, LED2 off
3. Set Pin 10 (LED1) LOW, Pin 11 (LED2) HIGH
4. Wait 500ms → LED2 glows, LED1 off
5. Repeat infinitely

### 📝 Code Explanation
```bash
const int led1 = 10;      // Store pin number in variable
const int led2 = 11;

void setup() {            // Runs once at startup
  pinMode(led1, OUTPUT);  // Configure Pin 10 as output
  pinMode(led2, OUTPUT);  // Configure Pin 11 as output
}

void loop() {             // Runs repeatedly
  digitalWrite(led1,HIGH);   // Turn LED1 ON (5V)
  digitalWrite(led2,LOW);    // Turn LED2 OFF (0V)
  delay(500);                // Wait 500 milliseconds
  
  digitalWrite(led1,LOW);    // Turn LED1 OFF
  digitalWrite(led2, HIGH);  // Turn LED2 ON
  delay(500);                // Wait 500 milliseconds
}
```

### 🎯 Variations & Experiments

Try these modifications to learn more:

**Experiment 1: Change Blink Speed**

Modify the delay values:
```bash
delay(100);   // Faster blink
delay(1000);  // Slower blink
```
**Experiment 2: Both LEDs On**
```bash
digitalWrite(led1, HIGH);
digitalWrite(led2, HIGH);
delay(1000);
```
**Experiment 3: Sequential Pattern**
```bash
digitalWrite(led1, HIGH); delay(200);
digitalWrite(led2, HIGH); delay(200);
digitalWrite(led1, LOW);  delay(200);
digitalWrite(led2, LOW);  delay(200);
```

### 🔧 Troubleshooting
| Problem | Solution |
|-----------|----------|
|LEDs don't light up |	Check polarity - anode (long) to power, cathode (short) to GND |
| Only one LED works | Verify correct pin connections in code |
| Upload fails | Check USB cable, select correct COM port|
| LEDs dim | Resistor value too high; try 150Ω or 180Ω | 
| Intermittent flickering |	Check breadboard connections for loose wires |

### 📚 Educational Resources
- [Arduino Official Docs](https://docs.arduino.cc/)
- [digitalWrite() Reference](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/)
- [pinMode() Reference](https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/)
- [Arduino Getting Started](https://docs.arduino.cc/learn/programming/sketches)

### 🙏 Acknowledgments
- Arduino community for excellent documentation



**Happy Tinkering! 🔧⚡**

Last Updated: January 2026  
Difficulty Level: Beginner  
Time to Complete: 15-20 minutes  