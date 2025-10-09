# 🌡️ ESP32 Telegram + WebServer Smart Monitor

This project connects an **ESP32** to both **Telegram** and a **Web Dashboard** to monitor:
- Temperature & Humidity (DHT11)
- Air Quality (MQ135)
- LED control via Telegram or Web

---

## ⚙️ Features
- 📱 Control the LED via Telegram commands
- 🌐 View live readings on your browser
- 💬 Get sensor updates directly from your Telegram bot
- 🔒 Simple Wi-Fi connection and easy setup

---

## 🧰 Hardware
- ESP32 Development Board  
- DHT11 Sensor → GPIO 33  
- MQ135 Sensor → GPIO 34  
- Built-in LED → GPIO 2  

---

## 🪜 Setup Steps
1. Edit your Wi-Fi and Telegram credentials in the code:
   ```cpp
   const char* ssid = "YOUR_WIFI_NAME";
   const char* password = "YOUR_WIFI_PASSWORD";
   #define BOTtoken "YOUR_TELEGRAM_BOT_TOKEN"
   #define CHAT_ID "YOUR_CHAT_ID"
