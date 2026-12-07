# MCT-423-assignment-2-
Arduino Button–LED Control System

Project Overview

This project demonstrates the design and implementation of a button-controlled LED system using Arduino Uno microcontrollers. It uses four push buttons to control four LEDs according to a predefined truth table.

The project features two implementations:

1. Single-Arduino Implementation: One Arduino Uno handles both button inputs and LED outputs.
2. Two-Arduino Implementation: Two Arduino Uno boards communicate through UART serial communication. The first Arduino reads button inputs and transmits commands, while the second receives the commands and controls the LEDs.

Project Objectives

- Implement digital input and output control using Arduino.
- Control four LEDs using four independent push buttons.
- Apply a predefined truth table to determine LED output patterns.
- Implement button state detection and output latching.
- Establish serial communication between two Arduino Uno boards using UART.

Components and Tools

- Arduino Uno (1 or 2, depending on implementation)
- 4 Push Buttons
- 4 LEDs
- 4 Current-Limiting Resistors
- Connecting Wires
- Arduino IDE
- Circuit Simulation Software

System Functionality

The system operates according to the following truth table:

Button| LED A| LED B| LED C| LED D
S| 0| 0| 0| 0
L| 0| 1| 0| 1
R| 1| 0| 1| 0
M| 1| 1| 1| 1

A value of 1 represents an ON LED, while 0 represents an OFF LED.

The LED output pattern remains active after a button is released until another button is pressed. Button S serves as the reset command, switching all LEDs OFF.

Technical Implementation

The project uses:

- "INPUT_PULLUP" for button input configuration.
- "digitalRead()" to detect button states.
- "digitalWrite()" to control LED outputs.
- Previous-state variables to detect new button presses.
- A short delay for basic software debouncing.
- "Serial.begin(9600)" for UART communication.
- "Serial.write()" and "Serial.read()" for transmitting and receiving button commands.

Conclusion

This project demonstrates practical applications of embedded systems, digital electronics, microcontroller programming, and serial communication. It provides an understanding of how input devices can control output devices through both a single microcontroller and a distributed two-microcontroller arrangement.
