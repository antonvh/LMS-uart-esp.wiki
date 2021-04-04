# Arduino

Although [Arduino](https://arduino.cc)  is well known from its Atmel AVR based hardware platform, the Integrated Development Environment (IDE) is an envirmonment well suited for beginning C developers. The Arduino IDE has been ported to the ESP8266 and ESP32 platforms. ESP users can now leverage from  libraries supporting a vast amount of hardware devices such as sensors and displays.

## ESP8266 support

ESP8266 users should install the Arduino support packages for ESP8266 in the Arduino IDE. This proces is described here: (https://arduino-esp8266.readthedocs.io/en/latest/).

## Inatlling OTA support

The ESP8266 only has a single full bidirectional UART that normaly is used for flashing firmare. In a development cycle using Arduino, every iteration in the software makes flashing the firmware neccesary. Because in out application, the ESP 8266 UART is dedicated for communicating between a Lego hub needs a new flash The LMS ESP board uses 
