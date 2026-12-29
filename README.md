# 10-Student Digital Attendance Counter

### Digital Logic Design Mini Project | IIITDM Kurnool

## 📌 Project Overview
A 10-Student Digital Attendance Counter developed using discrete digital logic ICs on a breadboard without using any microcontroller or software.

Each press of the SUBMIT button increases the count, and two 7-segment displays show the roll number and total attendance.

## ⚙️ Components Used
- NE555 Timer IC
- 74HC90 Decade Counter (2)
- 74LS48 BCD to 7-Segment Decoder (2)
- Two Common Cathode 7-Segment Displays
- Push Buttons
- LEDs, Resistors and Capacitors
- Breadboard and Jumper Wires

## 🔧 Working Principle
1. Press SUBMIT to generate a clock pulse.
2. NE555 provides a debounced pulse.
3. 74HC90 counters increment the count.
4. 74LS48 converts BCD into 7-segment signals.
5. Both displays show the current count.
6. RESET clears both displays to zero.

## ✨ Features
- Counts from 0 to 9.
- Two independent display sections.
- Hardware-based implementation.
- No microcontroller required.
- Master reset functionality.

## 📸 Project Implementation

### Breadboard Circuit
![Project Circuit](1.jpeg)

### Working Demonstration
![Working Project](2.jpeg)

## 📄 Project Documentation
[View Complete Project Report](Digital_Attendance_Counter_Report_with_Photos.pdf)

## 📚 Learning Outcomes
- Digital Logic Design
- BCD Counters
- NE555 Monostable Multivibrator
- Seven-Segment Display Interfacing
- Hardware Circuit Design and Debugging

## 👨‍💻 Author
**Mohit Saini**

Electronics and Communication Engineering  
IIITDM Kurnool, Andhra Pradesh

#DigitalElectronics #ECE #DigitalLogicDesign
