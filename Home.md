# Introduction
This is a fork of the code in the book <u>[Electronics Projects with the ESP8266 and ESP32](https://www.apress.com/us/book/9781484263358)</u>. The authors' original code is on GitHub at [/Apress/ESP8266-and-ESP32](https://github.com/Apress/ESP8266-and-ESP32).

I purchased some ESP32-CAM modules so I decided to pickup the book <u>Electronics Projects with the ESP8266 and ESP32</u> to get familiar with the ESP32-CAM module. Chapter 2 of the book has several examples so I started with the code included in this chapter and right away, the first project did not seem to work. I was able to figure out what the problem was and found additional errors with the code. I have forked the original code and will capture the changes here. Hopefully the authors will incorporate these changes into their repository or in the next revision of their book.

# Chapter 2 Code Listing 2-1
After investigating why the code was not working as expected, it was found that the authors apparently have the line endings in their Arduino IDE Serial Monitor set to "No line ending", while the default is "Newline". Upon further investigating their code, it was found that the maximum number of photos that the sketch will support without overwriting on reset is 256. The authors make reference of using it to capture 3,000 photos to make a stop motion video but the pictures will be overwritten on reset with the code as listed.

## Changes were made to fix the following errors:
* Support for Arduino IDE Serial Monitor line ending setting other than "No line ending" and non-numeric input
* Fix limitation of 256 photos on reset

## References for fixes
* Post by RIN67630 on Jan 27, 2020, 11:52 pm at [https://forum.arduino.cc/index.php?topic=661190.0](https://forum.arduino.cc/index.php?topic=661190.0)<br /> <i>NOTE: The ESP32 EEPROM library does not contain methods eeprom_read_block and eeprom_write_block so the code was modified from the example in the post.</i>

## Serial output prior to changes
<pre>18:06:43.681 -> Picture filename: /picture260.jpg
18:06:45.825 -> Picture filename: /picture261.jpg
18:06:47.965 -> Picture filename: /picture262.jpg

--- Performed Reset ---

18:07:01.967 -> ets Jun  8 2016 00:22:57
18:07:02.015 -> 
18:07:02.015 -> rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
18:07:02.015 -> configsip: 0, SPIWP:0xee
18:07:02.015 -> clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
18:07:02.015 -> mode:DIO, clock div:1
18:07:02.015 -> load:0x3fff0018,len:4
18:07:02.015 -> load:0x3fff001c,len:1216
18:07:02.015 -> ho 0 tail 12 room 4
18:07:02.015 -> load:0x40078000,len:9720
18:07:02.015 -> ho 0 tail 12 room 4
18:07:02.015 -> load:0x40080400,len:6352
18:07:02.015 -> entry 0x400806b8
18:07:03.562 -> 
18:07:03.562 -> 
18:07:03.562 -> enter number of required photos
18:07:03.562 -> 
18:07:03.562 -> 
18:07:03.562 -> settling down for 2s
18:07:05.592 -> initialising camera, then take photos
18:07:05.870 -> SD card type: SDHC
18:07:23.569 -> Picture filename: /picture7.jpg
18:07:25.725 -> Picture filename: /picture8.jpg
</pre>

## Serial output after changes
<pre>17:37:32.193 -> Picture filename: /picture517.jpg
17:37:34.415 -> Picture filename: /picture518.jpg
17:37:36.629 -> Picture filename: /picture519.jpg

--- Performed Reset ---

17:37:37.390 -> ets Jun  8 2016 00:22:57
17:37:37.390 -> 
17:37:37.390 -> rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
17:37:37.390 -> configsip: 0, SPIWP:0xee
17:37:37.390 -> clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
17:37:37.390 -> mode:DIO, clock div:1
17:37:37.390 -> load:0x3fff0018,len:4
17:37:37.390 -> load:0x3fff001c,len:1216
17:37:37.390 -> ho 0 tail 12 room 4
17:37:37.390 -> load:0x40078000,len:9720
17:37:37.390 -> ho 0 tail 12 room 4
17:37:37.390 -> load:0x40080400,len:6352
17:37:37.390 -> entry 0x400806b8
17:37:38.959 -> 
17:37:38.959 -> 
17:37:38.959 -> enter number of required photos
17:37:38.959 -> 
17:37:38.959 -> 
17:37:38.959 -> settling down for 2s
17:37:40.948 -> initialising camera, then take photos
17:37:41.234 -> SD card type: SDHC
17:37:41.234 -> settings.eepromInit = 1
17:37:41.280 -> settings.SDpics = 519
17:37:49.642 -> will take 2 photos
17:37:50.639 -> warning value is not a number
17:37:50.927 -> Picture filename: /picture520.jpg
17:37:53.159 -> Picture filename: /picture521.jpg
</pre>
