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

| Error Code | Source | Meaning | Suggestions/Notes |
|:-----------|:------ |:------- |:----------------- |
| **0x05** | ESP ROM | Received message is invalid | |
| **0x06** | ESP ROM | Failed to act on received message | |
| **0x07** | ESP ROM | Invalid CRC in message | |
| **0x08** | ESP ROM | Flash write error | |
| **0x09** | ESP ROM | Flash read error | |
| **0x0A** | ESP ROM | Flash read length error | |
| **0x0B** | ESP ROM | Deflate error | |
| **0xC0** | Uploader stub | Bad data length | |
| **0xC1** | Uploader stub | Bad data checksum | |
| **0xC2** | Uploader stub | Bad block size | |
| **0xC3** | Uploader stub | Invalid command | |
| **0xC4** | Uploader stub | Failed SPI operation | |
| **0xC5** | Uploader stub | Failed SPI unlock | |
| **0xC6** | Uploader stub | Not in FLASH mode | |
| **0xC7** | Uploader stub | Inflate error | |
| **0xC8** | Uploader stub | Not enough data | |
| **0xC9** | Uploader stub | Too much data | |
| **0xFF** | Uploader stub | Command not implemented | |

