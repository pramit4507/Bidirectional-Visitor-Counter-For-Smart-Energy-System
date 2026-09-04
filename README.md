
# Bidirectional Visitor Counting System for Smart Energy Management

A **Bidirectional Visitor Counting System for Smart Energy Management** is an Arduino-based automation project designed to monitor the number of people entering and leaving a room and automatically control electrical appliances based on room occupancy.

The system uses **two IR sensors** to detect the direction of movement. When a person enters the room, the visitor count is increased, and when a person exits, the count is decreased. The current number of people inside the room is displayed on a **16×2 LCD display**.

The main objective of this project is to reduce unnecessary electricity consumption by automatically controlling electrical devices such as a **fan or light** according to the number of people present in the room. If the room becomes empty, the system can automatically switch off the connected appliance. This helps prevent electrical appliances from running unnecessarily and contributes to energy conservation.

## 📌 Project Overview

In many classrooms, laboratories, offices, and other indoor spaces, electrical appliances are often left switched on even when nobody is present. This results in unnecessary energy consumption and increases electricity costs.

To address this problem, this project combines **visitor counting and automatic appliance control** into a single system.

The system continuously monitors the entrance and exit of people using two IR sensors:

- When a person passes through the entrance, the system detects the sequence of sensor activation and increases the visitor count.
- When a person leaves, the system detects the reverse sequence and decreases the visitor count.
- The updated visitor count is displayed on the LCD.
- When at least one person is present, the connected appliance can remain ON.
- When the visitor count becomes zero, the appliance can automatically be switched OFF.

This makes the system useful for **smart energy management and basic room automation**.

## 🎯 Objectives

The major objectives of this project are:

1. To automatically count people entering and leaving a room.
2. To determine the direction of movement using two IR sensors.
3. To display the current number of visitors on a 16×2 LCD.
4. To automatically control an electrical appliance according to room occupancy.
5. To reduce unnecessary electricity consumption.
6. To minimize human effort in manually switching electrical devices ON and OFF.
7. To demonstrate the practical application of Arduino and sensors in automation systems.

## ⚙️ Working Principle

The system consists of two IR sensors placed near the entrance of the room. These sensors are referred to as **Sensor A** and **Sensor B**.

The order in which the sensors detect a person determines whether the person is entering or leaving.

### Person Entering

When a person enters the room:

1. Sensor A detects the person first.
2. Sensor B detects the person after Sensor A.
3. The Arduino identifies this sequence as an entry.
4. The visitor count is increased by one.
5. The updated count is displayed on the LCD.
6. The connected appliance remains switched ON.

### Person Exiting

When a person leaves the room:

1. Sensor B detects the person first.
2. Sensor A detects the person after Sensor B.
3. The Arduino identifies this sequence as an exit.
4. The visitor count is decreased by one.
5. The updated count is displayed on the LCD.
6. If the count reaches zero, the connected appliance can be switched OFF.

## 🧰 Hardware Components

The major hardware components used in this project are:

- **Arduino Uno**
- **2 × IR Sensors**
- **16×2 LCD Display**
- **Relay Module**
- **Demo Fan / Electrical Load**
- Jumper Wires
- Breadboard
- Power Supply

## 💻 Software Requirements

The project can be developed using:

- **Arduino IDE**
- **Embedded C/C++**
- Arduino libraries for LCD and other required components

## 🔌 Block Diagram

```text
          ┌───────────────┐
          │   IR Sensor A │
          └───────┬───────┘
                  │
                  │
          ┌───────▼───────┐
          │               │
          │   Arduino     │
          │      Uno      │
          │               │
          └───┬───────┬───┘
              │       │
       ┌──────▼───┐   │
       │ 16×2 LCD │   │
       └──────────┘   │
                      │
                ┌─────▼─────┐
                │   Relay   │
                │   Module  │
                └─────┬─────┘
                      │
                ┌─────▼─────┐
                │ Demo Fan / │
                │ Electrical│
                │   Load    │
                └───────────┘
                      
          ┌───────────────┐
          │   IR Sensor B │
          └───────────────┘

###🔮 Conclusion

The Bidirectional Visitor Counting System for Smart Energy Management demonstrates how simple embedded systems can be used to solve practical energy-management problems. By combining an Arduino Uno, two IR sensors, an LCD display, and a relay-controlled appliance, the system can determine room occupancy and automatically control electrical devices.

The project provides a simple and cost-effective approach to reducing unnecessary energy consumption while also demonstrating important concepts such as sensor interfacing, embedded programming, automation, real-time monitoring, and occupancy-based control.

With future integration of IoT, cloud platforms, energy-monitoring sensors, and mobile applications, this basic prototype can be developed into a more advanced smart energy management system for modern buildings.

###👨‍💻 Author

Pramit

This project was developed as an academic/mini-project to demonstrate the application of Arduino-based automation for smart energy management.
