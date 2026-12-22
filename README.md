# SMART SOLDIER WEARABLE SYSTEM

### Intelligent Human Detection, Teammate Identification & Directional Awareness

## 01. Project Overview

The Smart Soldier Wearable System is an embedded wearable technology prototype designed to improve situational awareness for soldiers and rescue personnel operating in challenging environments. The system focuses on detecting nearby human presence, providing directional and approximate distance information, and supporting the identification of registered teammates through wireless communication.

By integrating radar sensing, embedded processing and wireless communication, the project explores a practical approach to making human detection and team awareness more accessible through a wearable platform.

## 02. The Challenge

In environments involving darkness, smoke, fog and dense vegetation, maintaining awareness of nearby human presence and team members can be challenging. Conventional visual observation may become less reliable under such conditions.

This project explores how intelligent sensing and wearable embedded technology can help address these limitations.

## 03. Our Approach

The proposed system brings together three major capabilities:

- Human Presence Detection: Uses mmWave radar sensing to detect nearby human targets.
- Directional Awareness: Provides information about target direction and approximate distance.
- Friendly Teammate Identification: Uses ESP-NOW wireless communication to support recognition of registered teammates.

Human detection and teammate identification are separate functions; an unidentified target is not automatically classified as an enemy.

## 04. Key Technical Features

- Radar-based human target detection.
- Direction and approximate distance information.
- ESP32-based sensor data processing.
- Wireless teammate identification using ESP-NOW.
- Integrated wearable prototype design.
- Sensor-based monitoring and output display.

## 05. Technology Stack

Controller

- ESP32

Sensors

- LD2450 mmWave Radar Sensor
- PIR Sensor
- MPU6050 Motion Sensor

Communication

- ESP-NOW

Output

- LCD Display

## 06. System Architecture

The prototype follows an integrated sensing and processing approach:

Sensor Inputs → ESP32 Processing → Detection Information → Output Display

Wireless communication supports the registered teammate identification function.

## 07. Prototype Development

The project evolved through multiple stages, beginning with individual component testing and progressing towards sensor integration, wireless communication and wearable prototype assembly.

The developed prototype demonstrates human target detection, directional information, display output and ESP-NOW communication.

## 08. Future Development

The project has scope for further development through:

- Thermal Sensor Integration: Exploring thermal sensing as an additional source of information for human detection in low-visibility conditions.
- Advanced Sensor Fusion: Combining multiple sensor inputs for richer situational information.
- Improved Alert Interface: Further developing wearable notification mechanisms.
- Prototype Refinement: Improving integration, usability and wearable design.
  ### Prototype Images

![Smart Soldier Prototype 1](Prototype1.jpeg)

![Smart Soldier Prototype 4](Prototype4.jpeg)

![Smart Soldier Prototype 3](Prototype3.jpeg)

![Smart Soldier Prototype 5](Prototype5.jpeg)

![Smart Soldier Prototype 2](Prototype2.jpeg)

## 09. Project Significance

This project explores the practical intersection of embedded systems, radar technology, wireless communication and wearable electronics. Its broader objective is to demonstrate how compact intelligent sensing platforms can support personnel awareness and coordination in challenging environments.
## 10. Future Scope

The project can be further enhanced through the following developments:

- **Thermal Sensing:** Integration of thermal sensing technology to improve detection capabilities in low-visibility environments.
- **Improved Identification:** Enhancing teammate identification and recognition reliability.
- **Alert Enhancement:** Further improving alert mechanisms for better user awareness.
- **Wearable Optimization:** Refining the design for improved comfort, portability and practical usability.


## 11. Project Information

Project Name: Smart Soldier Wearable System

Team Name: Team Battle Brains

Team Members:

- G. Nikitha
- G. V. S. Babitha Kruthi
  
Department: Electronics And Communications Engineering

College: G. Pulla Reddy Engineering College(Autonomous),Kurnool

Domain: Embedded Systems | Wearable Technology | Intelligent Sensing

Development Status: Working Prototype

---

Built through experimentation, component integration and prototype development.
