

# Laboratory Activity: DC Motor Control Using a Motor Driver

## Overview

This activity demonstrates how to control a DC motor using an ESP32 and a motor driver breakout board. Example 7 is used as the starting point, with a push button controlling the motor's run and coast behavior.

Before powering the circuit, check the motor's rated voltage and stall current using its actual datasheet. Identify the motor driver breakout model and verify its voltage and current limits to ensure safe operation.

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

The motor must be connected to the driver's output terminals, not directly to the ESP32 GPIO pins.

**Important:** These connections are only an example. Confirm the actual pin names, voltage requirements, and current limits of your breakout board before applying power.

## Driver Pin Functions

| Pin | Function |
|---|---|
| AIN1 | Controls the first motor input. Its logic state helps determine the driver's output behavior. |
| AIN2 | Controls the second motor input. Together with AIN1, it determines motor direction and whether the motor coasts or brakes. |
| nSLEEP | Enables or disables the motor driver. It is active LOW; confirm the correct enable state in the datasheet. |
| VM | Motor supply voltage input. It provides power to the motor through the driver. |
| GND | Common ground reference for the ESP32, motor driver, and motor power supply. |

## Source Code

This example demonstrates button-controlled run and coast behavior using a DRV8833-style interface.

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

Record the specifications from the datasheets of the motor and motor driver breakout used in the experiment.

### Motor Specifications

| Specification | Actual Value |
|---|---|
| Motor model | |
| Rated voltage | |
| Stall current | |
| Datasheet link | [Paste motor datasheet link here](PASTE_MOTOR_DATASHEET_LINK_HERE) |

### Motor Driver Breakout Specifications

| Specification | Actual Value |
|---|---|
| Breakout board model | |
| Driver IC model | |
| Operating voltage range | |
| Continuous output current limit | |
| Peak output current limit | |
| Datasheet link | [Paste driver datasheet link here](PASTE_DRIVER_DATASHEET_LINK_HERE) |

The motor's stall current is important because it can be much higher than its normal operating current. The driver must be able to handle the motor's current requirements without exceeding its electrical limits.

## Required Tests

| Test | Expected Behavior | Observed Behavior |
|---|---|---|
| Power on with button released | Motor remains stopped | Motor OFF (coast) message displayed |
| Press and hold button | Motor runs | Motor ON message displayed |
| Release button | Motor coasts to a stop | Motor OFF (coast) message displayed |
| Press button again | Motor runs again | Motor ON message displayed |

The observed behaviors above are based on the provided Serial Monitor photo. Confirm the physical motor behavior during testing.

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

The Serial Monitor photo shows repeated `Motor ON` and `Motor OFF (coast)` messages, indicating that the program is switching between the two states. The physical motor behavior should also be checked during testing.

The motor driver controls the current supplied to the motor. The ESP32 provides the control signals, while the external motor supply provides the power required by the motor.

## Conclusion

This activity demonstrates how an ESP32 can control a DC motor using a motor driver breakout board. The experiment highlights the importance of checking motor and driver specifications, using a common ground, and understanding the control pins before applying power.

The Serial Monitor output shows the motor switching between ON and OFF (coast) states in response to the button-controlled program.

## Photos and Video Proof

- **Serial Monitor proof:** [View the Serial Monitor photo](https://drive.google.com/file/d/165IzYwLra0gSx_t7NthAkDBoG3S-Z3xP/view?usp=sharing))
- **Motor operation video:** [Watch the demonstration video](https://drive.google.com/file/d/1QlLHw-9s7b6IfS-M9gcS_0MFtUY7I-Qe/view?usp=sharing)

Upload your photo and video to Google Drive, set each file's access to **Anyone with the link — Viewer**, and replace the placeholders with the copied links.

