Welcome to the Proscend 180-T Reverse Engineering Wiki

Hardware
==
* 24LC024 I2C EEPROM
* Realtek 821FSI Ethernet Transceiver 
* Metanoia MT5311GB-A1 (https://www.metanoia-comm.com/admin/product_en/front/index2.php?id=101&upid=64)

For photos check out [this page](Photos.md).

Dumping useful EEPROM
==
Wanted to see what was stored on the EEPROM, rather than dumping the entire thing, I just checked to see what the device actually read from the EEPROM by watching the I2C during boot up

I created a [capture](capture.sr) using pulse view and a Saleae logic clone

![Logic Analyzer and EEPROM decoded](Capture.PNG)

The data was then hand transcribed to a hexeditor and [saved](eeprom_dump.bin) because I don't know how to get pulseview to actually output bytes of decoded I2C.