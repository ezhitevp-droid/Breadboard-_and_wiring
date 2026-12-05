# Breadboard and Wiring – Three Basic Electronic Circuits

## 1. Project Overview

This project demonstrates the construction of three basic electronic circuits using a breadboard and Arduino Uno. The circuits include an LED circuit, a buzzer circuit, and a push-button circuit.

The main objective is to understand breadboard connections, electronic component interfacing, circuit wiring, and basic Arduino programming.

## 2. Objectives

- Understand the working principle of a breadboard.
- Build an LED circuit using a current-limiting resistor.
- Interface a buzzer with Arduino.
- Connect and operate a push button.
- Understand digital input and output pins.
- Develop neat circuit wiring diagrams using Fritzing or Tinkercad.

## 3. Components Required

| S.No | Component | Quantity |
|---|---|---|
| 1 | Arduino Uno | 1 |
| 2 | Breadboard | 1 |
| 3 | LED | 1 |
| 4 | 220Ω Resistor | 1 |
| 5 | Active Buzzer | 1 |
| 6 | Push Button | 1 |
| 7 | 10kΩ Resistor | 1 |
| 8 | Jumper Wires | As required |

## 4. Circuit Description

### Circuit 1: LED Circuit

- Connect Arduino digital pin D9 to a 220Ω resistor.
- Connect the resistor to the LED anode (positive terminal).
- Connect the LED cathode (negative terminal) to GND.
- The LED turns ON when the digital output is HIGH.

### Circuit 2: Buzzer Circuit

- Connect Arduino digital pin D10 to the positive terminal of the active buzzer.
- Connect the negative terminal of the buzzer to GND.
- The buzzer produces sound when the output is HIGH.

### Circuit 3: Push Button Circuit

- Connect one terminal of the push button to 5V.
- Connect the other terminal to Arduino digital pin D2.
- Connect a 10kΩ pull-down resistor between D2 and GND.
- When the button is pressed, the input becomes HIGH.

## 5. Pin Configuration

| Component | Arduino Pin |
|---|---|
| LED | D9 |
| Buzzer | D10 |
| Push Button | D2 |
| Power Supply | 5V |
| Ground | GND |

## 6. Arduino Program

```cpp
const int ledPin = 9;
const int buzzerPin = 10;
const int buttonPin = 2;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  int buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH) {
    digitalWrite(ledPin, HIGH);
    digitalWrite(buzzerPin, HIGH);
  }
  else {
    digitalWrite(ledPin, LOW);
    digitalWrite(buzzerPin, LOW);
  }
}
```

## 7. Working Principle

The Arduino Uno controls the LED and buzzer based on the push-button input.

When the push button is pressed, Arduino detects a HIGH signal at digital pin D2. It then activates the LED and buzzer simultaneously.

When the push button is released, Arduino detects a LOW signal and switches OFF both the LED and buzzer.

## 8. Expected Output

| Button Condition | LED | Buzzer |
|---|---|---|
| Not Pressed | OFF | OFF |
| Pressed | ON | ON |

## 9. Circuit Design

The circuit is assembled on a breadboard using jumper wires. A neat wiring diagram can be prepared using Fritzing or Tinkercad to illustrate the Arduino connections, component placement, and power distribution.

## 10. Testing Procedure

1. Assemble the components on the breadboard.
2. Connect the Arduino Uno according to the circuit diagram.
3. Upload the Arduino program.
4. Start the simulation or power the circuit.
5. Press the push button.
6. Observe the LED and buzzer operation.
7. Release the button and verify that both outputs turn OFF.

## 11. Result

Successfully designed and tested three basic electronic circuits using a breadboard and Arduino Uno. The LED, buzzer, and push button were interfaced and operated according to the programmed logic.

## 12. Conclusion

This project provides practical knowledge of breadboard wiring, electronic components, Arduino digital input/output operations, and basic circuit design. It helps develop fundamental hardware interfacing and troubleshooting skills required for embedded systems and electronics projects.

---

**Project Category:** Basic Electronics and Embedded Systems

**Tools Used:** Arduino IDE, Arduino Uno, Breadboard, Fritzing / Tinkercad
