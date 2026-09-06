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
