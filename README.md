# Color Sorting Using Arduino

## Overview
This project is an Arduino-based color sorting system that detects the color of an object using a color sensor and automatically sorts it into the appropriate category using a servo motor. The system demonstrates the application of embedded systems, sensors, and automation in object classification.

## Features
- Detects object colors automatically
- Sorts objects based on detected color
- Uses Arduino for processing and control
- Real-time color recognition
- Servo motor-based sorting mechanism

## Components Required
- Arduino Uno
- TCS3200/TCS230 Color Sensor
- Servo Motor
- Breadboard
- Jumper Wires
- Power Supply
- Colored Objects for Testing

## Circuit Diagram
Add the circuit diagram image in this section.

![Circuit Diagram](Circuit_Diagram/circuit.png)

## Working Principle
1. The color sensor scans the object placed in front of it.
2. The sensor measures the intensity of Red, Green, and Blue (RGB) values.
3. Arduino processes the sensor data and determines the object's color.
4. Based on the detected color, the servo motor rotates to a predefined position.
5. The object is directed into the corresponding sorting compartment.

## Project Structure

Color-Sorting-Using-Arduino/
├── Arduino_Code/
│   └── color_sorting.ino
├── Circuit_Diagram/
│   └── circuit.png
├── Images/
│   ├── setup.jpg
│   └── working.jpg
└── README.md

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Color-Sorting-Using-Arduino.git
   ```

2. Open the Arduino sketch in Arduino IDE.

3. Connect the Arduino and required components according to the circuit diagram.

4. Upload the code to the Arduino board.

5. Power the system and start sorting objects.

## Results
Add images or videos of the project in operation.

### Project Setup
![Setup](Images/setup.jpg)

### Working Demo
![Working](Images/working.jpg)

## Applications
- Industrial automation
- Manufacturing and packaging systems
- Waste segregation
- Educational and research projects
- Smart sorting systems

## Future Improvements
- Support for additional colors
- Conveyor belt integration
- IoT-based monitoring and control
- Machine learning for advanced object classification

## Author
Sangeeth Kallepu

## License
This project is open-source and available under the MIT License.
