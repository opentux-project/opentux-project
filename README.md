# Hi, this is OpenTUX 👋
 
Open, **wired** smart home built for **Home Assistant** or **OpenHAB**, Raspberry Pi and Arduino – local, no cloud needed.
 
> 🌐 [opentux.eu](https://opentux.eu) &nbsp;·&nbsp; 📦 [Raspberry Pi 5 images](https://opentux.eu/downloads) &nbsp;·&nbsp; 💬 [info@opentux.eu](mailto:info@opentux.eu)
 
<img width="600" alt="PiHome dashboard in Home Assistant" src="[https://github.com/user-attachments/assets/953a6a98-fe44-48a3-a9dc-a7d225f491f6](https://github.com/opentux-project/opentux-project/blob/main/PiHomePro_Wiring_Scheme_v4.0.jpg)" />
 
## 🏠 Main project
 
- [**PiHome**](https://github.com/opentux-project/pihome) – ready-to-use wired home automation for Home Assistant or openHAB
 
## 🔌 Wired modules (Arduino Mega + Ethernet, MQTT)
 
- [**ArduinoPA1**](https://github.com/opentux-project/pihome/tree/main/firmware/ArduinoPA1) – wall buttons
- [**ArduinoPA2**](https://github.com/opentux-project/pihome/tree/main/firmware/ArduinoPA2) – PIR, DHT22 and DS18B20 sensors
 
## 🌡️ Sensors (ESP32 + Ethernet, MQTT)
 
- [**esp32 multisensor**](https://github.com/opentux-project/pihome/tree/main/firmware/esp32) – temperature, humidity, pressure, air quality and motion on Olimex ESP32-PoE-ISO, with Home Assistant discovery *(beta)*
 
## ⚙️ How it fits together
 
```mermaid
flowchart LR
  B[Wall buttons] --> A[Arduino Mega]
  S[Wired sensors] --> A
  E[ESP32 multisensor] -- Ethernet --> M[MQTT broker]
  A <-- Ethernet --> M
  M <--> H[Home Assistant<br>Raspberry Pi 5]
  A --> R[Relays]
```
 
## 🤝 Contributing
 
Ideas, bug reports and pull requests are welcome – [open an issue](https://github.com/opentux-project/pihome/issues).
 
