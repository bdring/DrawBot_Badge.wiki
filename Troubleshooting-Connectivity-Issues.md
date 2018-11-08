## Power

Using a strong and stable power supply has solved most of the issues for people. If you can get a decent 12V 5A (or more) power supply connected to the barrel connector, that will eliminate power as a concern.

## USB

You can get a lot of data through the USB port. It is good to make sure you can use that port. The USB device is a Silicon Labs CP2102 USB to Serial device. It is a common device, so many people will already have a driver for it. If not, you can [get one here](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers).

You use a serial terminal to communicate on that. The baud rate is 115200 N,8,1. Every command sent needs to be terminated with a carriage return. I typically use the Serial monitor that is part of the Arduino IDE.

#### $I

You can get some general settings information by sending "$I" (with carriage return). It will respond with something like...

```
[VER:1.1f.20180917:]
[OPT:VHBSW]
[MSG:Mode=STA:SSID=:Status=Not connected:IP=0.0.0.0:MAC=B4-E6-2D-A7-2D-F9]
[MSG:Mode=AP:SSDI=GRBL_ESP:IP=192.168.0.1:MAC=B4-E6-2D-A7-2D-FA]
```

The last line has information regarding your wifi setup. Mode: Will either be AP or Station. In the case above, it is in AP mode with an SSID of GRBL_ESP



#### $RST=*

This will reset all settings to the defaults. This can be handy if you think the password is not correct. After resetting, these will be your network settings

- **Mode:** AP (Access Point) 
- **AP SSID:** GRBL_ESP
- **WiFi Password:** 1234568
- **'admin' password:** admin



## Reset Button

You can reset the controller by clicking the reset button. It is the button located to the left of the USB connector. If you think the controller is stuck, try clicking that.

If connected via USB, you should not loose that connection and you can see some information reported about what the WiFi is doing.

## Wifi

Connect via Wifi to the access point SSID created by the badge. Each workshop badge was given a unique SSID. It would be GRBL_ESP_xx, where xx is the serial number of the badge. The serial number is written on the PCB in silver ink. If you reset the settings, see above for the new SSID. The password should be 12345678.

Using a web browser connect to http://192.168.0.1 You will enter admin for the user and the admin password provided with your badge (if not reset).

## Putting the Badge on your network.

Once connected via AP mode and web browser, click on the ESP3D tab. Make the following changes. Be sure to click "Set" after each change.

- WiFi Mode: Client Station
- Station SSID: You network SSID
- Station Password: The password for your network

After changing those settings, click on the red power icon near the top of the page. This will reset the controller. If you have your USB terminal open, you should see some connecting information reported. This is handy because it will show you the IP address assigned. Put that address in your web browser.
