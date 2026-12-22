# smart-automatic-water-tap
Automatic water tap helps to prevent overflow of water
💧 Smart Automatic Water Tap with Overflow Prevention

📌 Project Overview

The Smart Automatic Water Tap with Overflow Prevention is an Arduino-based project designed to reduce water wastage through automatic hand detection and water-level monitoring.

The system uses an IR sensor to detect a user's hand and an ultrasonic sensor to monitor the water level. It automatically controls the water supply and stops filling when the tank reaches its configured full level.

This project provides a simple, low-cost and efficient solution for water conservation.

🎯 Objectives

- To reduce unnecessary water wastage.
- To provide touch-free automatic water dispensing.
- To prevent water tank overflow.
- To monitor water levels automatically.
- To promote smart water management.

⚙️ Components Required

Component| Purpose
Arduino Uno| Main controller
IR Sensor| Detects hand movement
HC-SR04 Ultrasonic Sensor| Measures water level
Relay Module| Controls water pump
Buzzer| Gives an alert when the tank is full
DC Water Pump| Controls water flow
Breadboard| Circuit connections
Jumper Wires| Electrical connections
Water Container| Demonstration tank

🔄 Working Principle

1. The IR sensor detects the user's hand near the tap.
2. The ultrasonic sensor continuously monitors the water level.
3. The Arduino processes the sensor readings.
4. If the tank reaches the configured full level, the pump automatically turns OFF.
5. If the tank is not full and a hand is detected, the pump turns ON.
6. When the hand is removed, the pump turns OFF.
7. The buzzer alerts the user when the tank reaches its full level.

Important: Tank overflow prevention has priority over hand detection.

🔌 Pin Configuration

Component| Arduino Pin
IR Sensor OUT| D2
Ultrasonic TRIG| D3
Ultrasonic ECHO| D4
Relay IN| D7
Buzzer| D8

💻 Software Requirements

- Arduino IDE
- Arduino C/C++
- Arduino Uno board

🚀 How to Run the Project

1. Download or clone this repository.
2. Install Arduino IDE on your computer.
3. Connect the Arduino Uno to your computer.
4. Open the Arduino code from the "src" folder.
5. Select Arduino Uno as the board.
6. Select the correct COM port.
7. Upload the code to the Arduino.
8. Test the IR sensor, ultrasonic sensor, relay and buzzer.
9. Observe the automatic water dispensing and overflow prevention.

🌟 Advantages

- Saves water.
- Reduces manual operation.
- Prevents tank overflow.
- Provides touch-free operation.
- Low-cost and easy-to-build prototype.
- Promotes environmental sustainability.

🔮 Future Enhancements

- Add an LCD display to show water levels.
- Introduce mobile notifications.
- Integrate IoT-based water monitoring.
- Add a waterproof ultrasonic sensor.
- Include a backup float switch for additional protection.

🌍 Applications

- Homes and apartments.
- Schools and colleges.
- Public washrooms.
- Offices and commercial buildings.
- Water storage tanks.

👥 Team Details

Team Name: Niyon Crew
Team ID: 66

Institution: KPR Institute of Engineering and Technology, Arasur, Coimbatore.

Team Member| Register Number
Maneesha| 26AD086
Srinithi| 26CS382
Ikanthika| 26CS151
Mukesh| 26EC184
Dharaneesh| 26AD032

🏁 Conclusion

The Smart Automatic Water Tap with Overflow Prevention is an innovative educational prototype that combines automation and water-level monitoring to minimize water wastage.

It demonstrates how simple technologies can contribute to water conservation and sustainable development.

---

Project Category: Hardware / Arduino / Automation
Theme: Environment, Water and Waste
Developed at: KPR Institute of Engineering and Technology