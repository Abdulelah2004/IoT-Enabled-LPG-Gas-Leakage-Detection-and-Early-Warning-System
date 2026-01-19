
# IoT-Enabled LPG Gas Leakage Detection and Early Warning System

## Project Overview

This project presents an **IoT-enabled LPG Gas Leakage Detection System** designed to detect hazardous gas leaks and prevent potential accidents. The system employs an MQ-2 gas sensor to monitor LPG concentration, triggering visual and audible alarms and automatically shutting off the gas regulator via a servo motor when gas levels exceed a predefined safety threshold. The solution provides an affordable, reliable, and scalable approach for domestic, industrial, and environmental safety.

## Technology Stack

**Hardware:**

* Arduino UNO
* MQ-2 Gas Sensor
* Servo Motor
* Buzzer
* LED
* Breadboard & Connecting Wires

**Software:**

* Arduino IDE (Embedded C)

## Objective

To design and implement an early-warning and automatic shutoff system for LPG gas leaks, enhancing safety in households, industrial settings, and vehicles.

## Operating Principle

The MQ-2 sensor outputs an analog voltage proportional to detected gas concentration. When this voltage exceeds the safety threshold, the Arduino activates the buzzer and LED alarms and drives a servo motor to close the gas regulator. Continuous monitoring ensures automatic system reset when gas levels return to safe conditions.

## Components and Connections

* **MQ-2 Gas Sensor:** Detects LPG concentration and outputs analog signal.
* **Buzzer & LED:** Provide audible and visual alerts.
* **Servo Motor:** Closes the gas regulator automatically upon detecting a leak.
* **Arduino UNO:** Serves as the central control unit, processing sensor inputs and controlling actuators.
* **Resistors (220Ω), Breadboard, and Wires:** Facilitate circuit connections and signal integrity.

All components are connected through a breadboard, with the Arduino powered via USB or an external supply. The MQ-2 sensor is connected to an analog input pin, while the LED and buzzer are controlled through digital pins. The servo motor is controlled via PWM for precise regulator positioning.

## Working Mechanism

1. The MQ-2 sensor continuously monitors gas concentration.
2. When gas levels exceed a predefined threshold:

   * The LED and buzzer are activated.
   * The servo motor rotates to close the gas regulator.
3. The system continues monitoring and resets automatically when gas levels drop below the threshold, ensuring continuous safety coverage.

## Arduino Implementation

```cpp
#include <Servo.h>

int rled = 2, buzz = 7, sensor = A5;
Servo s;

void setup() {
  s.attach(9);
  pinMode(sensor, INPUT);
  pinMode(rled, OUTPUT);
  pinMode(buzz, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int val = analogRead(sensor);
  if (val > 450) {
    digitalWrite(rled, HIGH);
    digitalWrite(buzz, HIGH);
    s.write(20);  // Close regulator
  } else {
    digitalWrite(rled, LOW);
    digitalWrite(buzz, LOW);
    s.write(180); // Open regulator
  }
  Serial.println(val);
  delay(500);
}
```

## Applications

* **Home Safety:** Early detection of LPG leaks in kitchens.
* **Industrial Safety:** Monitors gas pipelines, storage tanks, and processing units.
* **Vehicle Safety:** Detects LPG/CNG leaks in vehicles.
* **Environmental Monitoring:** Tracks harmful gas emissions in factories or labs.
* **Agriculture:** Monitors greenhouse gases like CO₂ and methane.
* **Pipeline Monitoring:** Detects leaks along LPG transportation pipelines.

## Results

The system effectively detects LPG gas leaks, triggers visual and audible alerts, and automatically shuts off the gas supply. This solution demonstrates a cost-effective, reliable, and scalable approach to preventing accidents caused by LPG gas leakage.


