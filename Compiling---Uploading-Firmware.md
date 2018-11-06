## Compiling

Use the most current Arduino IDE and the most current [Espressif arduino-esp32](https://github.com/espressif/arduino-esp32) files. Use their instructions for setup.

Under Tools select the following options:

![](http://www.buildlog.net/blog/wp-content/uploads/2018/11/badge_compile_settings.jpg)


## Uploading

I often get the warning below. It always works if I try it again. I think it is an issue with the way esptool.py enters boot mode. My design might be clipping those signals.

```
Warning: Could not auto-detect Flash size (FlashID=0xffffff, SizeID=0xff), defaulting to 4MB
Compressed 8192 bytes to 47...

Writing at 0x0000e000... (100 %)
Wrote 8192 bytes (47 compressed) at 0x0000e000 in 0.0 seconds (effective 9362.0 kbit/s)...
File  md5: e6327541e2dc394ca2c3b3280ac0f39f
Flash md5: 39a1f72b6f933490894a7009c90b6906
MD5 of 0xFF is 84d04c9d6cc8ef35bf825d51a5277699

A fatal error occurred: MD5 of file does not match data in flash!
A fatal error occurred: MD5 of file does not match data in flash!
```