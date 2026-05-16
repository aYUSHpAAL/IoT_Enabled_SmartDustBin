# AI-Based Smart Dustbin using ESP32, Sensor Fusion & WhatsApp Alerts

A real-time smart waste-monitoring system built using **ESP32**, **Ultrasonic Sensors**, **Load Cell (HX711)**, **Servo Motor**, **Google Sheets Cloud Logging**, **Daily NTP-scheduled reports**, and **Twilio WhatsApp alerts** via a **FastAPI local server**.

---

## 📌 Features

### 1. Sensor Fusion (Ultrasonic + Load Cell)
- Inside ultrasonic → calculates fill height & volume  
- HX711 load cell → weight  
- Density calculation (g/cm³ & kg/m³)  
- Priority score for waste collection  

### 2. Automatic Servo Lid Operation
- Opens when hand is detected and bin is not full  
- Closes when user moves away or bin is full  

### 3. Real-Time WhatsApp Alerts (Twilio)
- Sends alert when bin crosses **80% full**  
- Daily WhatsApp report at fixed NTP time  

### 4. Cloud Logging to Google Sheets
- ESP32 uploads a JSON line every minute  
- Google Apps Script logs to Sheets  
- Linear regression predicts time until bin is full  

### 5. Mobile Hotspot Compatible
- ESP32 connects to hotspot  
- Laptop runs FastAPI server on same hotspot  
- ESP32 sends HTTP POST to laptop’s local IP  

---

## 🏗 System Architecture

```
                   ┌────────────────────────┐
                   │       Ultrasonic 1     │
                   │   (Hand Detection)     │
                   └──────────┬─────────────┘
                              │
                              ▼
                ┌────────────────────────┐
                │        ESP32           │
                │  HX711 Load Cell       │
                │  Ultrasonic 2 (Depth)  │
                │  Servo Lid Control     │
                │  WiFi (Mobile Hotspot) │
                └──────────┬─────────────┘
           ┌───────────────┴────────────────────────┐
           │                                         │
           ▼                                         ▼
┌────────────────────┐                   ┌───────────────────────────┐
│  FastAPI Server     │   HTTP POST      │  Google Apps Script       │
│  (Laptop)           ├──────────────────▶│  (Cloud)                 │
│  Twilio WhatsApp    │                   │  Logs to Google Sheets   │
└─────────┬───────────┘                   └───────────┬──────────────┘
          │                                           │
          ▼                                           ▼
┌──────────────────────┐                ┌────────────────────────────┐
│ WhatsApp Message     │                │ Google Sheets Dashboard     │
│ (Twilio API)         │                │ & Prediction Engine         │
└──────────────────────┘                └────────────────────────────┘
```

---

## 📂 Project File Structure

```
Smart-Dustbin/
│
├── esp32_code/
│   └── smart_bin.ino
│
├── server/
│   ├── main.py
│   └── requirements.txt
│
├── apps_script/
│   └── Code.gs
│
└── README.md
```

---

## 🛠 Hardware Requirements

| Component | Purpose |
|----------|---------|
| ESP32 Dev Board | Main controller |
| HC-SR04 Ultrasonic (x2) | Hand detection + depth |
| HX711 + Load Cell | Weight |
| Servo Motor | Lid control |
| Jumper Wires | Connections |
| 5V Power Supply | Servo + sensors |

---

## 🧰 Software / Libraries Used

### ESP32 Arduino Libraries
- WiFi.h  
- HTTPClient.h  
- ESP32Servo.h  
- HX711.h  
- time.h  

### Python Server Libraries
```
fastapi
uvicorn
twilio
pydantic
```

---

## 🌐 Network Setup (Hotspot Mode)

```
Phone Hotspot (S23)
     ├── ESP32 connects
     └── Laptop connects
```

Laptop local IP example:
```
10.56.197.80
```

ESP32 hits:
```
http://10.56.197.80:8000/whatsapp-message
```

---

## ⚙️ ESP32 Firmware Setup

Update your WiFi:

```cpp
const char* ssid = "S23";
const char* password = "msab#1234";
```

Update API endpoints:

```cpp
const char* MSG_URL = "http://<laptop-ip>:8000/whatsapp-message";
String SHEETS_URL = "https://script.google.com/macros/s/XXXXX/exec";
```

Upload using Arduino IDE.

---

## ⚙️ FastAPI + Twilio WhatsApp Server Setup

### 1. Create Virtual Environment
```
python -m venv venv
```

### 2. Activate venv  
Windows:
```
venv\Scripts\activate
```

### 3. Install Dependencies
```
pip install -r requirements.txt
```

### 4. Start the Server
```
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Server runs at:
```
http://<laptop-ip>:8000
```

---

## 📱 Twilio WhatsApp API

Sandbox number:
```
whatsapp:+14155238886
```

Python example:
```python
message = client.messages.create(
  from_='whatsapp:+14155238886',
  to='whatsapp:+918446997322',
  body='Your message here'
)
```

---

## ☁️ Google Apps Script Deployment

### 1. Open Google Sheets → Extensions → Apps Script  
Paste `Code.gs`.

### 2. Deploy Web App  
```
Deploy → New Deployment → Web App
```

Select:
- Execute as: Me  
- Access: Anyone  

Copy the web app URL into your ESP32 code.

Apps Script handles:
- Logging  
- Header row  
- Prediction using linear regression  

---

## 🚀 How to Run the Entire System

### 1. Turn on Mobile Hotspot  
SSID: S23  
Password: msab#1234  

### 2. Connect  
- Laptop → hotspot  
- ESP32 → hotspot (via code)

### 3. Start FastAPI Server  
```
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 4. Power ESP32  

### 5. Open Serial Monitor  
You will see:
- Weight  
- Fill percent  
- Density  
- Volume  
- Sheets upload code  
- WhatsApp alert trigger  

### 6. View Output  
- WhatsApp notifications  
- Google Sheets logging  
- Daily summary  

---

## 📊 Data Flow

```
Sensors → ESP32 → FastAPI → Twilio → WhatsApp
                         ↘
                          → Google Apps Script → Sheets → Prediction
```

---
