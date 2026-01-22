# Electro-Domestic Earthquake Alarm System 🌍📉

Welcome to the official documentation of the **Distributed Seismic Detection Network**.
This project aims to transform common household appliances into a dense network of seismic sensors using low-cost ESP32 modules.



## 🎯 Project Goal
To demonstrate that a reliable, low-latency earthquake detection grid can be established by embedding micro-sensors (ESP32) into everyday objects, avoiding expensive dedicated infrastructure.

## 🏗 System Architecture
The project is divided into three main operational layers:

| Module | Tech Stack | Status | Description |
| :--- | :--- | :--- | :--- |
| **1. The Nodes (IoT)** | `C++`, `ESP32`, `Accelerometers` | 🚧 *In Progress* | Small boxes attached to appliances. They detect vibrations and filter out "washing machine spin" noise vs seismic waves. |
| **2. The Brain (Backend)** | `Python`, `FastAPI`, `PostgreSQL` | ✅ **Completed** | Receives data, manages the "Zone" logic, and runs the alert algorithms. |
| **3. The View (Frontend)** | `React Native`, `JS` | ⏳ *Planned* | Mobile application for users to receive alerts and view statistics. |

## 📚 Documentation Navigation

* **[Backend Service & API](Backend-API)** 👈 *Start here!*
* *(Coming Soon)* **IoT Device Manual** - Wiring and Firmware flashing.
* *(Coming Soon)* **Mobile App Guide** - User interface and notifications.

---
*Project maintained by GiZano.*