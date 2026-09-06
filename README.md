[airmouse IDE code.txt](https://github.com/user-attachments/files/31878084/airmouse.IDE.code.txt) />
[ESP32-BLE-Mouse-master.zip](https://github.com/user-attachments/files/31878080/ESP32-BLE-Mouse-master.zip) />
<img width="960" height="1280" alt="WhatsApp Image 2026-05-28 at 8 31 01 PM" src="https://github.com/user-attachments/assets/527889d6-675a-4595-b67f-5de289d6a1ba" />
<img width="305" height="316" alt="MPU-6050-Accel-and-Gyro-Module-Axis-Orientation-3" src="https://github.com/user-attachments/assets/e7791339-c8ca-4e3a-a2f0-49ec0d3ebfe0" />

<img width="540" height="360" alt="360_F_272879791_PNYuIUDtqyiZH1LqXMjhcXCtudYjAiDQ" src="https://github.com/user-attachments/assets/4bdc0261-ed1f-4bb5-90fe-29e8a35f3444" />


# Hand-Gesture-Controlled-Wireless-Air-Mouse
# Gesture Controlled Wireless Air Mouse

A wireless hand gesture controlled air mouse built using ESP32 and MPU6050.

## Features

* Cursor control using hand motion
* Bluetooth wireless communication
* Left click
* Right click
* Gesture-based scrolling
* Dead-zone filtering for stability

## Hardware Used

* ESP32
* MPU6050
* DIY aluminium touch buttons
* Bluetooth HID

## Working

The MPU6050 detects hand motion and sends movement data to the ESP32. The ESP32 acts as a Bluetooth mouse and transmits cursor commands to a laptop.

## Connections

MPU6050:

* VCC → 3.3V
* GND → GND
* SDA → GPIO21
* SCL → GPIO22

Buttons:

* Left Click → GPIO15
* Right Click → GPIO4

## Results

Successfully implemented:

* Cursor movement
* Left click
* Right click
* Gesture scrolling
* Bluetooth communication

## Future Improvements

* Digital drawing support
* Optical tracking
* Custom PCB
* Rechargeable wearable design

## Author

Vinay B M
