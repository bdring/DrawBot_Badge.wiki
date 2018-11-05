Bluetooth and Wifi are enabled via changes to the config.h file and recompiled.

uncomment one, but not both of these lines 

```
#define ENABLE_BLUETOOTH
#define ENABLE_WIFI //enable wifi
```
Currently using the default memory partitions, you cannot enable both at the same time.

Bluetooth Advantages

It uses a lot less power and is easy to control via some phones. The power draw is an issue and causes brownout issues with lower power batteries. Currently there is no password for pairing, so is is not enabled by default.

Wifi Advantages

The web interface is very easy to use.

Note: If you have issues comipling bluetooth try this...

```
copy this file esp_gap_bt_api.h 

from ... \espressif\esp32\tools\sdk\include\bluedroid\api

to ... \espressif\esp32\tools\sdk\include\bluedroid
```


