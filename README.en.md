# Smart Home Model Project (Simulated Smart Home)

[ภาษาไทย](README.md) | **English**

A prototype of a simulated smart home. Devices are controlled through a web browser using an ESP32 board and the IPST MicroBOX 4.0 kit.

![Infographic](docs/images/infographic.jpg)

---

## About the Project

This project designs and builds a simulated smart home model. An ESP32 serves as the central processor. It reads sensor values, makes decisions based on preset conditions, and hosts a web dashboard where users can control devices and view their status in real time over Wi-Fi on the same network.

**Objectives**

1. Study how Internet of Things (IoT) technology works
2. Study the basic architecture design of a Smart Home system
3. Study the basic algorithm behind a Smart Home system
4. Build a prototype that can be developed further in the future

---

## Key Features

| System | Devices | Operation |
| --- | --- | --- |
| Automatic clothesline | Servo Motor, ZX-Soil | Extends and retracts the line from the web. Retracts automatically when the soil moisture sensor detects moisture (simulating rain). Has an automatic mode and an adjustable Threshold. |
| Gate | 2 Servo Motors | Opens and closes both gate panels from the web. Angle is adjustable (default 90°). |
| Automatic outdoor light | LED, ZX-02F (LDR) | Turns the light on when brightness falls below the set threshold and off when it rises above it. Threshold is adjustable. |
| Indoor RGB light | NeoPixel (16 million colors) | On/off, color selection, and brightness control from the web in real time. |

The web dashboard shows a control card for each system, with its current status and sensor readings.

---

## Equipment and Materials

**Electronics**

- ESP32 board (built-in Wi-Fi)
- IPST MicroBOX 4.0 kit
- ZX-02F light sensor module (LDR)
- ZX-Soil soil moisture sensor module
- 3 Servo Motors (1 for the clothesline, 2 for the gate)
- NeoPixel RGB LED
- LED for the outdoor light

**Model Materials**

- Corrugated plastic sheet (PP Board) for the outdoor base
- Cardboard for the house body and main structure
- Bagasse paper for decorating the house surface
- PVC foam sheet (Plaswood) as a mounting base for devices

---

## Technologies Used

- **Hardware:** ESP32
- **Language:** MicroPython
- **Web Interface:** HTML / CSS (`style.css`), served by the ESP32 as a web server
- **Communication:** Wi-Fi (HTTP within the home network)

---

## Project Structure

```
Smart-Home-Model-Project/
├── main.py       # Main program: reads sensors, controls servos/LEDs/NeoPixel, runs the web server
└── style.css     # Stylesheet for the dashboard
```

---

## Circuit Connections

All devices connect to the ESP32 as the central controller.

| Device | ESP32 Connection |
| --- | --- |
| Servo Motors (clothesline, gate) | PWM pin |
| ZX-02F (LDR) | Analog input pin |
| ZX-Soil (soil moisture) | Analog input pin |
| Outdoor LED | Digital output pin via resistor or relay |
| NeoPixel RGB | Digital output pin (single data line) |

> Note: Add the actual GPIO pin numbers from `main.py` to this table.

---

## Installation and Usage

**Requirements**

- ESP32 with MicroPython firmware installed
- An upload tool such as Thonny IDE
- A Wi-Fi network that both the ESP32 and your computer or phone can connect to

**Steps**

1. Clone the project
   ```bash
   git clone https://github.com/Suchaowut/Smart-Home-Model-Project.git
   ```
2. Open `main.py` and set the **Wi-Fi name (SSID)** and **password** to match your network.
3. Upload `main.py` and `style.css` to the ESP32.
4. Reset the board and find the IP address shown in the Thonny Shell.
5. Open a web browser on a device on the same network and go to `http://<ESP32 IP>`.

---

## Screenshots

### Model Photos

| | | |
| --- | --- | --- |
| ![View 1](docs/images/model-1.jpg) | ![View 2](docs/images/model-2.jpg) | ![View 3](docs/images/model-3.jpg) |

### Dashboard

The dashboard contains cards for the **Gate**, **Indoor Light**, **Outdoor Light**, and **Clothesline**.

> *Add a dashboard screenshot and a QR code linking to the demo video here.*

---

## Test Results

| System Tested | Test Condition | Result |
| --- | --- | --- |
| Clothesline | Extend and retract from the web | Works normally, takes about 1 second |
| Clothesline (simulated rain) | Soil moisture sensor detects moisture | Line retracts automatically |
| Gate | Open and close from the web | Opens and closes within 1 second |
| Outdoor light | Light level above the set value | Light off |
| Outdoor light | Light level below the set value | Light turns on automatically |
| Indoor RGB light | Select color and brightness from the web | Changes in real time |

---

## Issues Encountered and Solutions

- **Weak Wi-Fi signal** caused the ESP32 to fail to connect at times. Solution: place the board where the signal is stable.
- **Threshold values for the LDR and soil moisture sensor were not suitable**, so the lights and clothesline did not work as intended. Solution: adjust the values to match the actual conditions during testing.
- **Model materials did not fit the servo mounting positions**, making installation difficult and unstable. Solution: resize and reposition the materials to fit the devices.

---

## Future Development

- Add mobile app notifications
- Connect to an IoT platform for remote control
- Improve the materials and structure of the model for greater durability and appearance
- Add an RGB light mode that changes color by time of day

---

## Team

- Mr. Thot Soonsomngam
- Mr. Supakorn Uraikul
- Mr. Suchaowut Damrit
- Ms. Phakphon Thongsut

**Advisor:** Teacher Saowaphak Kanchanakul
**Co-advisor:** Teacher Banchar Phuangphikul

**Course:** ว32288 Robotics Practice 3, Science and Technology Learning Group
**School:** Benjamarajrangsarit School, Chachoengsao Province, Semester 1, Academic Year 2025

![Team](docs/images/myteam.jpg)

---

## References

- Espressif Systems. ESP32 Product Page. https://www.espressif.com/en/products/socs/esp32
- Arduino. Servo Motors Guide. https://docs.arduino.cc/learn/electronics/servomotors
- Adafruit. NeoPixel RGB LED. https://www.adafruit.com/product/1507
- INEX. ZX-02F Light Detection Module. https://inex.co.th/home/product/zx-02f/

---

## AI Disclosure

The team used ChatGPT (ChatGPT model) on 12/09/2568 (12 September 2025) to help write some of the code for this project.

The team members reviewed the code produced by this tool and designed the code structure and the simulated house model themselves.

---

## License

This project is released under the [MIT License](LICENSE).

Copyright (c) 2025 ธฤต สูนสมงาม, ศุภกร อุไรกุล, สุเชาวุฒิ ดำฤทธิ์, ภคพร ทองสุทธิ์
