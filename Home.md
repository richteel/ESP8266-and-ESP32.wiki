# Introduction
This is a fork of the code in the book <u>[Electronics Projects with the ESP8266 and ESP32](https://www.apress.com/us/book/9781484263358)</u>. The authors' original code is on GitHub at [/Apress/ESP8266-and-ESP32](https://github.com/Apress/ESP8266-and-ESP32).

I purchased some ESP32-CAM modules so I decided to pickup the book <u>Electronics Projects with the ESP8266 and ESP32</u> to get familiar with the ESP32-CAM module. Chapter 2 of the book has several examples so I started with the code included in this chapter and right away, the first project did not seem to work. I was able to figure out what the problem was and found additional errors with the code. I have forked the original code and will capture the changes here. Hopefully the authors will incorporate these changes into their repository or in the next revision of their book.

# Chapter 2 Code Listing 2-1
After investigating why the code was not working as expected, it was found that the authors apparently have the line endings in their Arduino IDE Serial Monitor set to "No line ending", while the default is "Newline". Upon further investigating their code, it was found that the maximum number of photos that the sketch will support without overwriting on reset is 256. The authors make reference of using it to capture 3,000 photos to make a stop motion video but the pictures will be overwritten on reset with the code as listed.

Changes were made to fix the following errors:
* Support for Arduino IDE Serial Monitor line ending setting other than "No line ending" and non-numeric input
* Fix limitation of 256 photos on reset

References for fixes
* Post by RIN67630 on Jan 27, 2020, 11:52 pm at [https://forum.arduino.cc/index.php?topic=661190.0](https://forum.arduino.cc/index.php?topic=661190.0)<br /> <i>NOTE: The ESP32 EEPROM library does not contain methods eeprom_read_block and eeprom_write_block so the code was modified from the example in the post.</i>