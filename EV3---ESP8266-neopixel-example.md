# ESP8266

Hook up a neopixel array where

|ESP8266|LMS-connector-board|Neopixel|
|-------|-------------------|--------|
|GPIO4 | SDA | Din|
|      | GND | GND |
|      | Vin | VCC +5V|

On the ESP8266 use the following code:

```
import neopixel,machine

from uartremote import *

def neo(v):
    print(v)
    n=v['n']
    pixels=v['p']
    np = neopixel.NeoPixel(machine.Pin(4), n)
    for i,pixel in enumerate(pixels):
        print(i,pixel)
        r,g,b=pixel
        np[i]=(r,g,b)  # json converts tuple to array, so concert it back.
    np.write()
    return 'ok'

u=UartRemote(0)
u.add_command('neo',neo)
u.loop()
```

The function `neo` drives the neopixels where the argument is a dict with the number of pixels and an array with the rbg values of each pixel. 
The UartRemote class is instantiated and a command is defined with the `add_command` method, where the function `neo` is mapped on the command string `'neo'`.
The `u.loop()` command waits for a command to be received through the UART and executes the commmand.

# on the EV3

On the EV3 use the following code

```
from uartremote import *
u=UartRemote(Port.S1)
from time import sleep
while True:
     u.send_receive('neo',{'n':4,'p':[(0,0,50),(25,25,0),(0,25,25),(50,0,0)]})
     sleep(1)
     u.send_receive('neo',{'n':4,'p':[(0,0,50),(0,0,0),(0,25,25),(50,0,0)]})
     sleep(1)
```

