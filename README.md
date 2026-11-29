# Intelligent Water Tank Monitoring and Automatic Pump Control System

## Project Overview
This project involves the design and simulation of an intelligent water tank monitoring system using an Arduino Uno. The system measures the water level in a tank using an ultrasonic sensor and displays the water level percentage on a 16×2 LCD.

It also incorporates an automatic pump control mechanism that switches the water pump ON when the water level falls below a specified threshold and switches it OFF when the tank is sufficiently filled.

## Hardware Components
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- 16×2 LCD Display
- 5V Relay Module
- Push Buttons
- Resistors (1kΩ)
- Connecting Wires
- Water Pump

## System Features
- Real-time water level monitoring.
- Percentage-based water level display.
- Automatic pump activation and deactivation.
- Manual pump control.
- EEPROM-based storage of the tank reference level.

## Working Principle
The ultrasonic sensor measures the distance between itself and the water surface by transmitting ultrasonic waves and receiving their reflected signals.

The Arduino Uno processes the measured distance and calculates the water level percentage. The result is displayed on the LCD.

Based on the measured water level, the Arduino controls a relay module connected to the pump, allowing automatic water replenishment.

## Simulation
The project was designed and simulated using Wokwi.

[View Wokwi Simulation](https://wokwi.com/projects/482053699156028417)

## Programming
The system was programmed using Arduino C/C++ and the Arduino IDE.

## Documentation
The complete project report and circuit diagram are included in this repository.

## Author
Mechatronics Engineering Student  
Air Force Institute of Technology (AFIT) 
