# ESP32 file server

A simple portable ESP32 file server with its own Wi-Fi access point for managing files from SD or flash.

This project heavily relies on file_serving and softAP examples from the esp-idf framework.

**Project goals:**
- learn to work with the esp-idf framework
- learn to implement wifi on the esp32 microcontroller
- find or develop a compact and reliable power solution
- package the esp32 devboard, sd card and power solution into a small portable 3d-prited case

**Implemented features:**
- combined the file_serving and softAP examples from the esp-idf framework
- added mDNS (default hostname: fileserver.local)

**Next features to be implemented:**
- power solution
- button to turn the server on and off
- connect an sd card (heavy lifting done by the file_serving example)
- improve user control of the files through the web interface
  - rename files
  - reorder files
  - folders

**Notes**
- modem power saving mode seems to be not available when hosting an access point

