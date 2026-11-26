# Petcam Firmware

Firmware for [Petcam](https://github.com/Ahad732/Petcam), which is a small pet monitoring camera, works via Wi-Fi and it also stores videos on the SD card locally! Written in ESP-IDF!  

I used multiple ESP32 related libraries like wifi, flash, vfs fat filesystem and non volatile storage lib.

## Features

- Live video Streaming to the Wi-Fi Network
- Can record via the web Dashboard
- local video encoder
- Non Volatile Storage doesn't let the images overlap

## Building and Flashing
1. Clone the repo and change the WIFI SSID and PWD details. 
2. set the target to esp32s3 in ESP-IDF.
3. enable PSRAM(this is really important).
4. build with ```idf.py build```
5. flash with ``idf.py -p <PORT> flash monitor`` and set the port to the port on your device.