# Laboratory Activity: DC Motor Control Using a Motor Driver

## Overview

This activity demonstrates how to control a DC motor using an ESP32 and a motor driver breakout board. Example 7 is used as the starting point, with a push button controlling the motor's run and coast behavior.

Before powering the circuit, the motor's rated voltage and stall current must be checked using its actual datasheet. The motor driver breakout model and its voltage and current limits must also be identified to ensure safe operation.

## Objectives

- Understand how a motor driver controls a DC motor.
- Identify the motor's rated voltage and stall current.
- Identify the motor driver breakout model and its electrical limits.
- Use a push button to control motor operation.
- Understand the roles of AIN1, AIN2, nSLEEP, VM, and common ground.
- Optionally, control motor speed using potentiometer-based PWM.

## Components Used

- ESP32 development board
- DC motor
- Motor driver breakout board
- Push button
- Breadboard
- Jumper wires
- External motor power supply appropriate for the motor
- USB cable
- Multimeter
- Motor and driver datasheets

## Circuit Connections

The following pin assignments are an example for an ESP32 using a DRV8833-based motor driver breakout. Check your actual breakout board before making connections.

| Component | ESP32 / Driver Connection |
|---|---|
| Push button | GPIO18 and GND |
| AIN1 | GPIO19 |
| AIN2 | GPIO21 |
| nSLEEP | GPIO22 |
| VM | External motor supply positive |
| GND | ESP32 GND and motor supply negative |
| Motor output A | Motor terminal 1 |
| Motor output B | Motor terminal 2 |

The button uses the ESP32's internal pull-up resistor. The motor driver and ESP32 must share a common ground.

The motor should be connected to the driver output terminals, not directly to the ESP32 GPIO pins.

**Important:** These connections are only an example. Confirm the actual pin names, voltage requirements, and current limits of your breakout board before applying power.

## Driver Pin Functions

| Pin | Function |
|---|---|
| AIN1 | Controls the first motor input. Its logic state determines the motor driver's output behavior. |
| AIN2 | Controls the second motor input. Together with AIN1, it determines motor direction and whether the motor coasts or brakes. |
| nSLEEP | Enables or disables the motor driver. It is active LOW, so the driver must be enabled according to its datasheet. |
| VM | Motor supply voltage input. This provides power to the motor through the driver. |
| GND | Common ground reference for the ESP32, motor driver, and motor power supply. |

## Source Code

The following example demonstrates button-controlled run and coast behavior using a DRV8833-style interface.

```cpp
const int buttonPin = 18;
const int AIN1 = 19;
const int AIN2 = 21;
const int nSLEEP = 22;

bool motorEnabled = false;

void readInputs() {
  motorEnabled = (digitalRead(buttonPin) == LOW);
}

void processInputs() {
  // Motor operation is enabled only while the button is held.
}

void updateOutputs() {
  if (motorEnabled) {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  } else {
    // Both inputs LOW produces coast mode
    // on a DRV8833.
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
}

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(nSLEEP, OUTPUT);

  digitalWrite(nSLEEP, HIGH);

  digitalWrite(AIN1, LOW);
  digitalWrite(AIN2, LOW);
}

void loop() {
  readInputs();
  processInputs();
  updateOutputs();
}
```

This code is specific to a DRV8833-style interface. If your actual breakout uses a different driver, its control logic may differ. Confirm the correct run, coast, and sleep states in the actual datasheet before using the sketch.

## Motor and Driver Specifications

Record the actual specifications from the datasheets of the motor and motor driver breakout used in the experiment.

### Motor Specifications

| Specification | Actual Value |
|---|---|
| Motor model | |
| Rated voltage | |
| Stall current | |
| Datasheet link | |

### Motor Driver Breakout Specifications

| Specification | Actual Value |
|---|---|
| Breakout board model | |
| Driver IC model | |
| Operating voltage range | |
| Continuous output current limit | |
| Peak output current limit | |
| Datasheet link | |

The motor's stall current is important because it can be much higher than its normal operating current. The driver must be able to handle the motor's current requirements without exceeding its electrical limits.

## Required Tests

| Test | Expected Behavior | Observed Behavior |
|---|---|---|
| Power on with button released | Motor remains stopped | |
| Press and hold button | Motor runs | |
| Release button | Motor coasts to a stop | |
| Press button again | Motor runs again | |

## Optional: Potentiometer-Based PWM Control

The motor speed can optionally be controlled using a potentiometer connected to an ESP32 ADC input.

The potentiometer provides a raw analog reading that is converted into a PWM duty value. The PWM signal controls the motor driver's input, allowing the motor speed to change according to the potentiometer position.

The duty value at which the motor begins rotating must be measured experimentally. It is not a fixed value because it depends on the motor, load, power supply, and driver.

| Knob Position | Raw ADC Reading | PWM Duty (%) | Motor Behavior |
|---|---|---|---|
| Low | | | |
| Middle | | | |
| High | | | |

### Onset of Rotation

| Measurement | Result |
|---|---|
| Lowest duty tested | |
| Duty where rotation first occurred | |
| Motor supply voltage | |
| Motor load condition | |

## Results and Discussion

The button-controlled circuit is expected to run the motor while the button is held and allow the motor to coast when the button is released.

The motor driver controls the current supplied to the motor. The ESP32 provides the control signals, while the external motor supply provides the power required by the motor.

The actual behavior will be compared with the expected results after the circuit has been checked and tested.

## Conclusion

This activity demonstrates how an ESP32 can control a DC motor using a motor driver breakout board. The experiment highlights the importance of checking motor and driver specifications, using a common ground, and understanding the control pins before applying power.

The observed results will confirm whether the motor runs and coasts as expected when controlled by the push button.

## Submission Checklist

- [ ] Source code for Example 7
- [ ] Actual motor datasheet link
- [ ] Actual motor driver breakout datasheet link
- [ ] Labeled circuit diagram or wiring photo
- [ ] Recorded motor voltage and stall current
- [ ] Recorded driver voltage and current limits
- [ ] Completed run/coast observation table
- [ ] Optional PWM measurements and onset-of-rotation result
