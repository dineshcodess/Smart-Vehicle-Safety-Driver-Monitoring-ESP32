# 🚗 Smart Vehicle Safety & Driver Monitoring System (ESP32)

An **IoT-based vehicle safety system** designed to prevent accidents by monitoring the driver's condition in real time.  
This project uses **ESP32** along with multiple sensors to detect **alcohol consumption, drowsiness, rash driving, accidents, and emergency situations**, and automatically takes safety actions.

---

## 📌 Features

- 🍺 Alcohol Detection (MQ3 Sensor)
- 😴 Driver Drowsiness Detection (IR Eye Blink + MPU6050)
- 🚨 Accident & Rash Driving Detection
- 🆘 SOS Emergency Button
- 📍 Real-time GPS Location Tracking
- 📲 SMS Alerts & Emergency Calls (GSM)
- ☁️ Firebase Cloud Integration
- 🚗 Automatic Engine Lock & Speed Control
- 📊 Vehicle Health Monitoring (OBD-II support)
- 🕒 RTC-based Date & Time Logging
- 📟 Live Status Display on LCD

---

## 🧠 System Overview

The **ESP32** acts as the main controller and continuously monitors driver behavior and vehicle parameters.  
If an unsafe condition is detected, the system:
- Alerts the driver using buzzer & LEDs
- Reduces vehicle speed automatically
- Locks the engine if required
- Sends alerts with GPS location via GSM & Firebase

---

## 🧩 Hardware Components

- ESP32 Development Board
- MQ3 Alcohol Sensor
- IR Eye Blink Sensor
- MPU6050 Accelerometer & Gyroscope
- GPS Module (NEO-6M)
- GSM Module (SIM800L)
- RTC Module (DS3231)
- I2C LCD Display (16x2)
- Relay Module
- Motor Driver (L298N / L293D)
- Push Buttons (Accelerator & SOS)
- LEDs & Buzzer
- Power Supply (12V → 5V Regulated)

---

## 💻 Software & Technologies

- Arduino IDE
- Embedded C / C++
- ESP32 Wi-Fi
- Google Firebase (Realtime Database)
- GSM (SMS & Call)
- GPS (NMEA Protocol)
- IoT Architecture

---

## 🔄 Working Principle (Brief)

1. System initializes all sensors and modules.
2. Continuously monitors driver condition and vehicle data.
3. If alcohol or drowsiness is detected:
   - Engine is locked
   - Speed is reduced
   - Alerts are sent
4. In accident or SOS mode:
   - GPS location is shared
   - Emergency contacts are notified
5. All data is logged to Firebase for mobile app monitoring.

---

## 📱 Mobile App Capabilities

- Live vehicle tracking
- Real-time alerts
- Engine lock/unlock
- Sensor data monitoring
- Historical data analysis

---

## 🎯 Applications

- Smart Cars
- Public Transportation
- Commercial Vehicles
- Fleet Management
- Accident Prevention Systems

---

## 🚀 Future Enhancements

- AI-based driver behavior analysis
- Camera-based face detection
- Voice alerts
- Integration with smart city systems
- Advanced analytics dashboard

---

## 👨‍💻 Author

**Dinesh K**  
Final Year Engineering Student  
Electronics & Communication Engineering

---

## 📜 License

This project is developed for **academic and educational purposes**.
