# Welcome to the LMS-uart-esp wiki!

Congratulations on getting a wifi-esp board and/or breakout board. The wifi-esp board comes flashed with Micropython 1.14 and a WebREPL enabled. 

The first thing you should do is [soulder your breakout board](Assembling-the-breakout-board) with the pins and ports you want. Be sure to connect the 5v to Vin via a soldering jumper and the 3v3 to Vin in the same way. You can also solder the M1 and M2 jumpers. But be careful when connecting two SPIKE/Robot Inventor hubs once you did that. I'm not sure what will happen.

Next put the breakout board on top the ESP board. You can not break anything if you mount it upside down, but it just won't work. Make sure the grey NXT port is on the same side as the Wifi chip.

If you power the whole thing on, you can [Connect to WebREPL](Connecting-via-webrepl) and start exploring your board. We suggest you take a look at [the projects we created](https://github.com/antonvh/LMS-uart-esp/tree/main/Projects). 

Please fork this wiki and the code repository. We gladly consider your pull requests.

You can flash your own micropython easily if you have an EV3 brick around. An FTDI cable works too. This is probably not necessary, but [we made a guide](Flashing-esp-i2c-board) anyway. 

Here's the pinout of the convertor board
![LMS-uart-convertor pinout][pinout]

[pinout]:https://github.com/antonvh/LMS-uart-esp/wiki/images/LMS-uart-pinout.jpg