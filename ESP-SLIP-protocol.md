Most end-user applications for the [ESP8266-01](https://en.wikipedia.org/wiki/ESP8266) use the [Espressif AT command set](https://github.com/espressif/esp-at) to interface with the device.

However, updating the firmware must be done with the low-level serial SLIP protocol. This is the method `.espupdate` uses. Read [this article](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/serial-protocol.html) for technical details.

Documentation for `esptool.py` can be found [here](https://docs.espressif.com/projects/esptool/en/latest/esp8266/esptool/index.html).

`.espupdate` uploads a [stub loader](https://docs.espressif.com/projects/esptool/en/latest/esp8266/esptool/flasher-stub.html#stub) to work around bugs and limitations in the ESP's ROM bootloader.