## The MicroPython WebREPL
This is just the short guide. There is a full guide here: [https://learn.adafruit.com/micropython-basics-esp8266-webrepl/access-webrepl]

# Configuring for access point mode
1. Download the WebREPL html file to your laptop. Save it for later.
2. Open *regular* REPL connection to your ESP over the serial port.
3. Paste this (no paste mode needed) to have the esp board create a WiFi access point you can connect to. If you want the ESP to connect to your own WiFi network, skip to step 3.
```
import network
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect('network', 'password')
wlan.ifconfig()
import webrepl_setup
```
4. Change your wifi access point to that of the esp.
5. Connect with the html file you downloaded before. Just press the connect button. The ip address is fine.

## Configuring for connection to your WLAN
1. Optional: Connect to your WLAN. Paste the code below, but replace ssid and password with the right text for your WLAN.
```
import network
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect('ssid', 'password')
```
2. Find your ESP on the network via your router. On my router it showed up as 'ESP-99731D'
3. Open the html and connect.