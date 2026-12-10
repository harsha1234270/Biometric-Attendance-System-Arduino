# Biometric Attendance System using Arduino

## Project Overview
The Biometric Attendance System is an embedded systems prototype developed using Arduino Uno and Wokwi simulation.

The project demonstrates fingerprint-based attendance workflow using pushbuttons to simulate fingerprint authentication. It uses an RTC module for date and time tracking, an LCD for displaying system status, and an SD card for attendance data logging.

## Features
- Simulated fingerprint authentication
- Employee identification (Employee 101 and 102)
- Unknown user detection and access rejection
- Real-time clock using DS1307 RTC
- LCD-based status display
- SD card CSV attendance logging
- Buzzer alerts
- Duplicate attendance prevention during a running session

## Hardware Components (Simulated)
- Arduino Uno
- 16x2 I2C LCD
- DS1307 RTC module
- MicroSD card module
- Three pushbuttons
- Buzzer

## Software and Technologies
- Embedded C++ (Arduino)
- Arduino IDE
- Wokwi Simulator
- LiquidCrystal_I2C
- RTClib
- SPI
- SD Library
- Git and GitHub

## Communication Protocols
- I2C – LCD and RTC communication
- SPI – SD card communication
- GPIO – Pushbutton and buzzer interfacing

## Working Principle
1. Arduino initializes the LCD, RTC and SD card.
2. The system waits for a simulated fingerprint input.
3. Employee buttons represent registered fingerprints.
4. The system checks whether attendance has already been marked.
5. The RTC provides the date and time.
6. The attendance record is written to a CSV file.
7. Unknown users are rejected with a buzzer alert.

## Simulation
Wokwi Project:
https://wokwi.com/projects/483024491295724545

## Current Development Status
- Arduino and LCD initialization: Working
- RTC initialization: Working
- Employee button detection: Working
- Unknown user detection: Working
- SD card initialization: Tested successfully separately
- Integrated attendance data writing: Under debugging

## Important Note
This is a simulation-based prototype. Pushbuttons simulate fingerprint recognition; an actual fingerprint sensor is not integrated.

## Future Improvements
- Integrate an actual fingerprint sensor.
- Improve attendance data storage and retrieval.
- Add employee registration.
- Implement daily attendance reports.
- Develop a web-based attendance dashboard.

## Author
Keshava Murthy H N

Electronics and Telecommunication Engineering

Interested in Embedded Systems, Embedded C, Microcontrollers and IoT.
