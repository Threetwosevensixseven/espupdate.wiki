## Error Messages

`.espupdate` can return a variety of [BASIC error reports](http://www.worldofspectrum.org/ZXBasicManual/zxmanappb.html). This table explains what they mean, and gives some suggestions about resolving the problem:

| Error Report | Meaning | Suggestions/Notes |
|:-----------|:----------- |:--------------- |
| **4 Out of memory** | | |
| **Arguments too long** | | |
| **D BREAK - no repeat** | | |
| **Error changing baud** | | |
| **Error exiting write** | | |
| **Error finalizing write** | | |
| **Error reading dot cmd** | | |
| **Error reading firmware** | | |
| **Error uploading stub** | | |
| **Error writing flash** | | |
| **Failed to start stub** | | |
| **Firmware is bad format** | | |
| **Firmware missing** | | |
| **Flash param error 1** | | |
| **Flash param error 2** | | |
| **Invalid Arguments** | | |
| **MD5 hash failure** | | |
| **NextBASIC required** | | |
| **NextZXOS required** | | |
| **Not a firmware file** | | |
| **Spectrum Next required** | | |
| **Sync error or no ESP** | | |
| **Unknown OUI error** | | |



## Error Codes

The ESP ROM and updater stub uses error codes to signal problems to `.espupdate`. This table explains what they mean, and gives some suggestions about resolving the problem:

| Error Code | Meaning | Suggestions/Notes |
|:-----------|:----------- |:--------------- |
| **0x05** | Received message is invalid | |
| **0x06** | Failed to act on received message | |
| **0x07** | Invalid CRC in message | |
| **0x08** | Flash write error | |
| **0x09** | Flash read error | |
| **0x0A** | Flash read length error | |
| **0x0B** | Deflate error | |
| **0xC0** | Bad data length | |
| **0xC1** | Bad data checksum | |
| **0xC2** | Bad block size | |
| **0xC3** | Invalid command | |
| **0xC4** | Failed SPI operation | |
| **0xC5** | Failed SPI unlock | |
| **0xC6** | Not in FLASH mode | |
| **0xC7** | Inflate error | |
| **0xC8** | Not enough data | |
| **0xC9** | Too much data | |
| **0xFF** | Command not implemented | |
