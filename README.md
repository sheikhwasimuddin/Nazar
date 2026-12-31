# NAZAR – Smart Blind Stick for Visually Impaired Individuals
 
<p align="center">
  <strong>An IoT-Based Assistive Mobility and Emergency Assistance System</strong>
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" />
  <img src="https://img.shields.io/badge/Android-Kotlin-green?style=for-the-badge&logo=kotlin" />
  <img src="https://img.shields.io/badge/Cloud-Firebase-orange?style=for-the-badge&logo=firebase" />
  <img src="https://img.shields.io/badge/Domain-IoT-purple?style=for-the-badge" />
</p>
 
NAZAR is an IoT-based smart assistive mobility system designed to help visually impaired individuals navigate their surroundings safely and independently. It combines embedded systems, sensors, cloud connectivity, and an Android application to provide obstacle detection, environmental hazard alerts, fall detection, and emergency assistance.
 
## 🚀 Key Features
 
- **Obstacle Detection:** Uses VL53L0X and IR sensors to detect obstacles.
- **Water Detection:** Identifies water-related hazards using a water sensor.
- **Fall Detection:** Uses the MPU6050 accelerometer and gyroscope to monitor movement.
- **Emergency Assistance:** Physical emergency rocker switch for manual emergency activation.
- **Vibration & Buzzer Alerts:** Provides tactile and audible warnings.
- **IoT Connectivity:** ESP32 communicates with Firebase Realtime Database.
- **Android Application:** Kotlin-based mobile application for monitoring and assistance.
- **Multilingual Support:** English, Hindi, Marathi, and Urdu.
- **Nearby Hospitals:** OpenStreetMap integration for locating nearby hospitals.
 
## 🛠️ Hardware Components
 
| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| VL53L0X | Distance measurement |
| IR Sensor | Obstacle detection |
| Water Sensor | Water detection |
| MPU6050 | Motion and fall monitoring |
| Vibration Motor | Tactile feedback |
| Buzzer | Audio alerts |
| Emergency Rocker Switch | Emergency activation |
| Battery | Power supply |
 
## 💻 Technology Stack
 
- **Embedded Systems:** ESP32, Arduino IDE, C/C++
- **Sensors:** VL53L0X, IR, Water Sensor, MPU6050
- **Mobile Development:** Android Studio, Kotlin
- **Database:** Firebase Realtime Database
- **Language Processing:** Google ML Kit
- **Maps:** OpenStreetMap
- **Connectivity:** Wi-Fi, IoT
 
## 🏗️ System Architecture
 
```text
       SMART BLIND STICK
              |
              v
       ESP32 Microcontroller
              |
       +------+------+
       |      |      |
       v      v      v
    VL53L0X   IR    Water
    Sensor  Sensor  Sensor
       |      |      |
       +------+------+
              |
              v
        Data Processing
              |
       +------+------+
       |      |      |
       v      v      v
     Buzzer Vibration MPU6050
                       |
                       v
                Motion Monitoring
                       |
                       v
                Emergency Trigger
                       |
                       v
                  Wi-Fi
                       |
                       v
             Firebase Realtime DB
                       |
                       v
              Android Application
                       |
                       v
              Mobile Assistance
```
 
## 📌 Sensor Configuration
 
| Component | ESP32 GPIO |
|---|---|
| VL53L0X SDA | GPIO 21 |
| VL53L0X SCL | GPIO 22 |
| IR Sensor | GPIO 27 |
| Buzzer | GPIO 25 |
| Water Sensor Analog | GPIO 34 |
| Water Sensor Digital | GPIO 33 |
 
## ⚙️ Working Principle
 
1. ESP32 initializes all connected sensors.
2. VL53L0X and IR sensors monitor nearby obstacles.
3. Water sensor identifies water-related hazards.
4. MPU6050 monitors movement for potential fall detection.
5. Vibration motor and buzzer provide alerts.
6. The emergency switch allows manual emergency activation.
7. ESP32 communicates relevant data to Firebase through Wi-Fi.
8. The Android application provides monitoring and additional assistance.
 
## 📱 Android Application
 
The companion Android application is developed using Kotlin and integrates:
 
- Firebase connectivity.
- Multilingual accessibility.
- Emergency assistance.
- OpenStreetMap for nearby hospital discovery.
 
## 📸 App Screenshots
 
<p align="center">
  <img src="https://drive.google.com/thumbnail?id=13XQp_Oz7Ba-dqsINqGxpMcDtRIRb97Xx&sz=w1000" width="19%" alt="NAZAR app screenshot 1" />
  <img src="https://drive.google.com/thumbnail?id=1939eqBCM97sMDRTgg0ReFy9cqfegYvz3&sz=w1000" width="19%" alt="NAZAR app screenshot 2" />
  <img src="https://drive.google.com/thumbnail?id=1ZCMRFYFh9vWg2Bdieme-gA4jC74xi7Qp&sz=w1000" width="19%" alt="NAZAR app screenshot 3" />
  <img src="https://drive.google.com/thumbnail?id=1SvkhQu0fy3OdQ8HEwgmxee86_ME7ncG_&sz=w1000" width="19%" alt="NAZAR app screenshot 4" />
  <img src="https://drive.google.com/thumbnail?id=1uubE0yoj89uRR6AxEr5wPjWvWd_4FIfP&sz=w1000" width="19%" alt="NAZAR app screenshot 5" />
</p>
 
<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1i3o_P7YLG2SRF86oY5Nk-8s3Vylsuaze&sz=w1000" width="19%" alt="NAZAR app screenshot 6" />
  <img src="https://drive.google.com/thumbnail?id=1jaqVwyww_OjykBdOTto0DqtTOfiFVVpu&sz=w1000" width="19%" alt="NAZAR app screenshot 7" />
  <img src="https://drive.google.com/thumbnail?id=1uCqSm6FoKXFMMWgc8oQq1AFaNlVBMbgw&sz=w1000" width="19%" alt="NAZAR app screenshot 8" />
  <img src="https://drive.google.com/thumbnail?id=14erLV3sEVU3aEihTC65uesOVmO0MRs7m&sz=w1000" width="19%" alt="NAZAR app screenshot 9" />
  <img src="https://drive.google.com/thumbnail?id=152QTfpM0fE3D17Hop1cDCI20O-q--0Vz&sz=w1000" width="19%" alt="NAZAR app screenshot 10" />
</p>
 
## 🔧 Getting Started
 
### Prerequisites
 
- Arduino IDE
- ESP32 Board Package
- Android Studio
- Git
- Required sensor libraries
 
### Clone the Repository
 
```bash
git clone https://github.com/sheikhwasimuddin/Nazar.git
cd Nazar
```
 
### Hardware Setup
 
1. Connect the sensors to the ESP32 according to the pin configuration.
2. Open the firmware in Arduino IDE.
3. Install the required libraries.
4. Configure Wi-Fi and Firebase credentials.
5. Select the appropriate ESP32 board.
6. Upload the firmware.
 
### Firebase Setup
 
1. Create a Firebase project.
2. Enable Firebase Realtime Database.
3. Configure database permissions and authentication.
4. Add Firebase configuration to the firmware and Android application.
5. Verify device connectivity.
 
### Android Setup
 
1. Open the Android project in Android Studio.
2. Configure Firebase.
3. Set up Google ML Kit dependencies.
4. Configure OpenStreetMap integration.
5. Build and run the application.
 
**Note:** Never upload private credentials, Wi-Fi passwords, or API keys to GitHub.
 
## 🔮 Future Enhancements
 
- AI-powered object recognition.
- Voice-based navigation.
- Intelligent environmental understanding.
- Improved fall detection.
- GPS-based live tracking.
- Better battery optimization.
- Additional regional language support.
 
## 👨‍💻 Contributors
 
**Group 5 – CSE (IoT)**
 
- Sheikh Wasimuddin
- Tanmay Patil
- Vedant Akare
- Mahek Wasnik
 
**Project Guide:** Prof. Shubhangi Shambharkar
 
**Institution:** Yeshwantrao Chavan College of Engineering (YCCE), Nagpur
 
**Academic Batch:** 2023–2027
 
---
 
## 🔗 Repository
 
[GitHub – NAZAR Smart Blind Stick](https://github.com/sheikhwasimuddin/Nazar)
 
<p align="center">
  <strong>NAZAR – Making Mobility Safer, Smarter, and More Independent.</strong>
</p>
 
