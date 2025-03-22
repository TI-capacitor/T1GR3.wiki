# 🌋 Drone Project - Hardware Components

This page details the hardware components used in our **autonomous hexacopter** project for the **Raytheon Autonomous Vehicle Competition (AVC) 2024-2025**.

## 🖥️ Companion Computer

### **Jetson Orin Nano 4GB**
- **Quantity:** 2  
- **Description:**  
  - Provides **20 TOPS** of AI computing power.  
  - **40× faster** than the original Jetson Nano.  
  - Supports **NVIDIA AI tools** for deep learning and robotics applications.  
  - Ideal for **image processing and autonomous navigation**.  
- **Supplier:** Euro Irving Part Center Corp.  
- **Price:** $209.00 each  

---

## 🚁 Flight Controller

### **Pixhawk PX4 PIX 2.4.8**
- **Quantity:** 3  
- **Description:**  
  - **32-bit processor** with advanced sensors.  
  - Supports **ArduPilot & PX4** firmware.  
  - Preinstalled connectors for easy setup.  
  - Compatible with **Mission Planner & QGroundControl**.  
- **Supplier:** Euro Irving Part Center Corp.  
- **Price:** $209.99 each  

---

## 📵 Vision System

### **Arducam Cámara IMX477**
- **Quantity:** 2  
- **Description:**  
  - **12.3 MP high-resolution sensor**.  
  - **Motorized IR-CUT filter** for **day/night vision**.  
  - Compatible with **Jetson Orin & Raspberry Pi**.  
- **Price:** $79.99 each  

---

## 💧 Power System

### **Power Distribution Board**
- **Quantity:** 3  
- **Description:**  
  - Handles **power distribution** for all drone components.  
  - Works with **LiPo batteries**.  

### **Power Management Module (PM03D)**
- **Quantity:** 3  
- **Description:**  
  - Provides **regulated power** to flight controllers.  
  - Measures **current and voltage** data via **I2C**.  
  - Compatible with **Pixhawk 5X** and above.  
- **Price:** $79.99 each  

### **LiPo Batteries**
- **Battery 1:** **Powerhobby 3S 11.1V 5400mAh 100C LiPo** – $67.95  
- **Battery 2:** **Gens Ace 6S 22.2V 5600mAh 80C** – $145.19  

### **Battery Charger**
- **Venom Power Pro Duo LiPo Charger**
  - **Charges 1S-6S LiPo, LiHV, Li-Ion, Life batteries**.  
  - **LCD Display** for real-time monitoring.  
  - **Price:** $129.97  

---

## 🎮 Control System

### **Radio Transmitter & Telemetry**
- **Flysky FS-i6 6CH 2.4GHz Controller** – $46.81  
- **Radiolink PRM-01 Battery Monitor Telemetry** – $16.99  

---

## ⚙️ Mechanical Components

### **Motors & Propulsion**
- **Brushed Motor 550 12T & ESC 80A** – $23.21 each  
- **Quadcopter Propellers (16-inch Carbon Fiber)** – $85.90 per pair  

### **Mechanical Claw**
- **LewanSoul Robotic Gripper (BigClaw)** – $16.99  
- **Professional Metal Gripper w/ Servo** – $26.99  

### **Servo Motors**
- **ANNIMOS 45KG High Torque Servo** – $33.99 each  

---

## 🔌 Wiring & Connectivity

### **Cables & Adapters**
- **10 Gauge Silicone Wire (10 ft)** – $16.88  
- **14 Gauge Wire (50 ft)** – $14.99  
- **XT90 Power Plugs (10 pairs)** – $14.99  

### **HDMI & SD Accessories**
- **SanDisk 256GB Extreme Pro microSD** – $28.06  
- **Hicober USB-C to SD Card Reader** – $11.32  
- **4K HDMI Cable (10 ft)** – $9.99  

---

## 🌆 Structural Components

### **3D Printing Filament**
- **Fiberon™ PA12-CF10 (Carbon Fiber Reinforced Nylon)** – $39.99  
- **Polymaker PolyLite PLA PRO** – $19.99  

### **Metal Parts**
- **Stainless Steel Bar (12’ length, ½” diameter)** – $51.87  

---

## 🛠️ Tools & Safety

### **Essential Tools**
- **Allen Wrench Set (29-piece)** – $42.99  
- **Voltmeter Kit (Klein Tools)** – $78.23  
- **Mini Heat Gun (350W)** – $18.99  

### **Storage & Protection**
- **Fireproof LiPo Battery Safe Bag** – $20.69  
- **Storage Chest (Toolbox)** – $82.20  

### **First Aid Kit**
- **ANSI B+ Contractor First Aid Kit (50 people)** – $107.13  

---

## 📺 Development Hardware

### **Jetson Nano 4GB**
- **Quantity:** 1  
- **Description:**  
  - Entry-level **AI development board** for **testing purposes**.  
- **Price:** $279.99  

### **Acer SB243Y 23.8" Monitor**
- **1920x1080 IPS, 120Hz, FreeSync**  
- **Price:** $89.99  

---

## 📏 Budget Summary

| Item Category       | Cost    |
|--------------------|--------|
| **Computing**      | $697.99  |
| **Flight Controller** | $629.97  |
| **Vision System**  | $159.98  |
| **Power System**   | $661.97  |
| **Control System** | $63.80   |
| **Motors & Propulsion** | $195.00  |
| **Wiring & Connectivity** | $85.20  |
| **Structural Components** | $111.86  |
| **Tools & Safety** | $350.23  |
| **Development Hardware** | $369.98  |

**Total:** **$4,336.90**  
**Budget Left:** **$663.10**  

---

## 📌 Notes
- These components support the **ArduPilot SITL + Gazebo** setup on **Ubuntu 24.04 LTS**.  
- The **Jetson Orin Nano** will handle **computer vision and AI tasks**, while **Pixhawk 2.4.8** serves as the flight controller.  
- The **camera setup** enables **real-time ArUco marker detection** for precision landing.

