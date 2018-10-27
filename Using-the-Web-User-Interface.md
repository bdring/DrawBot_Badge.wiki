## Connection Modes

If a local wifi SSID and password has been given to the controller it will attempt to connect to the network. If that connection fails or has not been setup yet, it will create a WiFi access point. For the workshop that access point SSID will be ESP_32_xx where xx is the 2 digit serial number (write on PCB) of your badge like ESP_32_10. The password is 12345678.

Once connected, browse to URL 192.168.0.1/#. It will ask you for your admin password. Each badge has a unique one that is on a card included with your kit.

Once the web page is displayed, you can change any of the web settings in ESP3D tab of the main web interface.

Note: If you send $I from the serial interface, it will show you current connection information like this...

[MSG:Mode=STA:SSID=:Status=Not connected:IP=0.0.0.0:MAC=B4-E6-2D-9F-93-85]
[MSG:Mode=AP:SSDI=GRBL_ESP_10:IP=192.168.0.1:MAC=B4-E6-2D-9F-93-86]


## Users
There are 2 users "admin" and "user". You need to be logged in as admin to change any WEB-UI settings. You can only interact with Grbl as "user". The default password for "user" is "user".



  