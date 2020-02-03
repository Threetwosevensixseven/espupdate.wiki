Most end-user applications for the ESP8266-01 use the Espressif AT command set to interface with the device.

However, updating the firmware must be done with the low-level serial SLIP protocol. This is the method `.espupdate` uses. Read [this article](https://github.com/espressif/esptool/wiki/Serial-Protocol) for technical details.