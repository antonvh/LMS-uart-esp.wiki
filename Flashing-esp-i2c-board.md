# Flashing the esp-i2c-wifi board

The boards ship flashed, but you can reflash them with your own operating system or version of Micropython. There are two options: via a Mac or PC with a USB FTDI cable or via an EV3 brick and a serial port. Depending on the hardware you have laying around, choose the best option for you.


## EV3 brick and serial port
Make sure your EV3 brick runs the [latest version ev3dev][ev3dev]. On that website there are very good guides for setting up ev3dev and Visual Studio Code. Use these guides to connect your brick over USB or Bluetooth. Once that is done, open a terminal to your EV3 in VS Code and get started. Make sure you have enabled network sharing on your laptop and created a working internet network connection from the screen of your EV3. You will know that you have an internet connection if your brick shows a valid IP number in the top left of the screen. Guides for Mac and PC are on [ev3dev.org][ev3dev]

1. To open an ssh terminal, right-click your brick in the EV3DEV DEVICE BROWSER in VS Code and select 'open ssh terminal' ![opening an ssh terminal](images/open-ssh-terminal.png)
2. Download esptool.py and a micropython binary to your home directory on the ev3 brick.
```
curl -O -J https://raw.githubusercontent.com/espressif/esptool/master/esptool.py
curl -O -J https://micropython.org/resources/firmware/esp8266-20210202-v1.14.bin

```
3. Enable a serial port. There should be an elegant command line option for this, but using pybricks the easiest. Start pybricks like this: `brickrun -r -- pybricks-micropython`. Then press ctr-E and past the following script:
```
from pybricks.iodevices import UARTDevice
from pybricks.parameters import Port
uart = UARTDevice(Port.S1,baudrate=115200)
```
press ctrl-D twice to execute this script and exit pybricks.
4. Connect the esp board with the breakt to port 1 of the EV3 brick. Make sure GND on the breakout board (top left) is aligned with GND on the ESP Board.
5. Put the esp in bootmode by holding the BOOT button while pressing and releasing the RESET button
6. Erase the esp flash like this:
```
python3 esptool.py --port /dev/tty_ev3-ports\:in1  erase_flash
```
7. Put the ESP in boot mode again, like in step 5. The write the flash like this:
```
python3 esptool.py --port /dev/tty_ev3-ports\:in1 --baud 460800 write_flash --flash_size=detect 0 esp8266-20210202-v1.14.bin
```
8. Reset the ESP by cycling the power or pressing RESET.
9. Check if you get the ESP MicroPython REPL over UART:
```
screen /dev/tty_ev3-ports\:in1 115200
```
10. You should get `>>>` if you press enter. Try typing `1+1` (and enter) to see if the esp can do math! Now might be a good time to [configure the WebREPL][webrepl] for easy access to your ESP.

press ctr-a and the k to exit screen.

## FTDI Cable and Mac/PC
Todo.

[ev3dev]: https://ev3dev.org
[webrepl]: Configure-webrepl