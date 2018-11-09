## Compiling Firmware

The code should be compiled using the latest Arduino IDE. [Follow instructions](https://github.com/espressif/arduino-esp32) here on how to setup ESP32 in the IDE. The choice was made to use the Arduino IDE over the ESP-IDF to make the code a little more accessible to novices trying to compile the code. Be sure to use the latest Arduino IDE and ESP files.

### Copy Libraries

There are some libraries that must be added to the Arduino IDE. Copy the folders in the Libraries to the libraries folder in your Arduino folder on your computer. Typically some folder like "...\Documents\Arduino\libraries" (Windows computer).

### WebUI

If you use the WebUI, it will ask you for this file..."index.html.gz". It is in [this folder](https://github.com/bdring/DrawBot_Badge/tree/master/DrawBot_Badge/data).

## First Run

You will get an **error 7** on the first run of the code, if you happen to have a serial terminal open you will see it. It is trying to load saved settings, which don't exist, so it loads defaults.