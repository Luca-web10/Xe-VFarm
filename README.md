# 🌱 VFARM – AI-Powered Smart Agriculture Rover

**VFARM** is a smart agricultural robotics project that leverages **Artificial Intelligence (AI)** and the **Internet of Things (IoT)** to automate the monitoring, inspection, and tracking of crop health.

The project integrates robotics, computer vision, and AI to help users manage their cultivation areas more efficiently, reducing the need for manual, labor-intensive inspections.

---

## 🚀 Key Features

- **Autonomous Inspection:** Automatically navigates along pre-set routes and schedules.
- **Follow-me Mode:** Detects and automatically follows the user.
- **AI Crop Monitoring:** Analyzes imagery to assess crop health and identify anomalies.
- **Environmental Monitoring:** Collects environmental data via an integrated sensor system.
- **Real-time Data Transmission:** Streams video and sensor data to a central station.
- **Inspection History:** Stores, reviews, and exports video footage from each inspection session.
- **Smart Notifications:** Sends reports and alerts directly to the user’s application.
- **Charging Station:** A dedicated charging dock ensures the rover is ready for its next operation.

## 🏗️ System Architecture

VFARM consists of three main components:

### 1. Rover – Mobile Robot
- ESP32-S3 as the primary controller.
- 4-motor drive system.
- Elevated USB camera.
- Environmental sensor suite.
- Front-facing lighting.
- Storage compartment for tools and supplies.

### 2. Station – Central Processing Unit
- Raspberry Pi for data processing and AI operations.
- Supports both local AI processing and API integration.
- Storage drive for video footage and inspection data.
- Charging dock for the robot. ### 3. Guidance System
- Guide rail system.
- Route planning and configuration module.
- Enables the robot to move reliably along a predefined path.

## 🤖 Operating Modes

**Mode 1 – Autonomous Inspection**

The robot moves automatically according to a set schedule and route. During operation, its camera records footage and sensors collect data, which are then transmitted to a Raspberry Pi for analysis upon completion of the inspection run.

**Mode 2 – Follow-me**

The robot uses its camera to identify and follow a user as they move through the cultivation area. Video and sensor data are transmitted to a central station, where AI performs real-time analysis.

## 🛠️ Technologies

- ESP32-S3
- Raspberry Pi
- Python / C++
- Artificial Intelligence (AI)
- Computer Vision
- Internet of Things (IoT)
- USB Camera
- Environmental Sensors

## 🎯 Project Goals

- Automate the inspection and monitoring of crops.
- Apply AI to analyze plant health and status.
- Develop an agricultural robotic system capable of flexible operation.
- Integrate Robotics, AI, and IoT into a unified system.
- Advance smart and sustainable agricultural solutions.

## 👨‍💻 Development Team

**VFARM Project**

- **Luc Nhat Thinh** (GitHub username: Luca-web10)
- **Tran Le Nam Khanh** (GitHub username: TLNKhanh)

## 📌 Project Information

- **Project Name:** VFARM
- **Category:** Robotics / Artificial Intelligence / IoT
- **Field:** Smart Agriculture
- **Platform:** ESP32-S3 & Raspberry Pi

---

*VFARM – Bringing Intelligence to Agriculture.* 🌱
