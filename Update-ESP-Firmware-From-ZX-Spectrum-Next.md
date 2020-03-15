## Introduction

ESP Update is a utility to update the firmware on an Espressif ESP8266-01 Wifi module from NextZXOS, while the ESP module is installed in your ZX Spectrum Next. This avoids the need to open up the Next case.

A variety of firmwares are available, and some have advantages over others. While the Next community has not yet standardised on a particular firmware, we have found that [NONOS SDK v2.2.1/AT 1.6.2.0](https://github.com/Threetwosevensixseven/espupdate/raw/master/fw/ESP8266_FULL_V3.3_SPUGS/NONOS_v221_1620/NONOS_v221_1620.esp) has better DNS capabilities, so we recommend trying this. The ESPs installed in the Plus and Accelerated models officially supplied in [the first Kickstarter](https://www.kickstarter.com/projects/1835143999/zx-spectrum-next) has
NONOS SDK 1.5.4.1/AT 1.2.0.0.

## Updating `.espupdate`
ESP Update is supplied in the form of a NextZXOS dot command. You should make sure you have at least [version 1.71](https://github.com/Threetwosevensixseven/espupdate/releases/tag/v1.71), as earlier test versions in circulation were prone to errors during the update process. v1.71 was released with [System/Next 1.3](https://www.specnext.com/latestdistro/), so if you have updated your Next SD card to this version of later, you don't need to update ESP Update, and can skip to the [Choosing Your Firmware]() step.

Otherwise, you can install the current latest release by following the instructions [here](https://github.com/Threetwosevensixseven/espupdate/releases/latest).

## Choosing Your Firmware
