# Specs
* Supports WT32-SC01, TTGO T-display and TTGO T4 Esp32 devboards with screens
* All pins from devboards are availible on a debug list
* Has 6 buttons 4 in joystic conf and a OK and Back button
* Support REED + 6 Treadmill controll signals this are connected to a GPIO extender chip AW9523
* Most pins can be routed to the ESP32 devboards also via DIP switches
* Can be powered 5-12V via Cable or 5V via USB-C or via USB on ESP dev module
* Was supposed to have level shifters 3.3V <-> 5V but this was broken and are disabled, (Sorry / Zingo)

# ESP32_TTGO_FTMS setup
## Power
Red dipswitches controll Power in from top left corner (e.g. if you not power it via the ESP dev boards)

All this is along left side of the board:

### Power IN (Upper left side)
In the top right corner there is 2 holes marked "J10" and a conector maked "DC1" on any of this you can add 5-12V a diod bridge is used so you do not need to care about + or Ground, the board is designed to even accept 12V AC but this has never been tested.
Or you can connect a cable the USB-C connecter "USB1" only power will be used and no serial/debugging is possible on this connector, sorry.

### RED-3Dipswitch (Upper/mid left side)

* 1 - Default ON: USB-C power connected
* 2 - Default OFF: Cable in is 5V (bypass 5-12v -> 5V converted) (Not recomended)
* 3 - Default ON: Cable in is 5-12V (5-12v -> 5V converter will be used)

### ON/OFF (Mid/lower left side)

This switch can be used to power ON/OFF the board or turn of power from this cables if you connect a USB cable to the devboard itself for avoiding different power sources.

### RED-2Dipswitch (Lower left side)

* 1 - Default ON: 5-12v -> 5V converter is used
* 2 - Default ON: 5v -> 3.3V converter is used

### 2 RED-LED (Bottom left corner)
5V is available
3.3V is available

* 1. In the top right corner add your used dev board, WT32-SC01 is prefered but TTGO T-display and TTGO T4 sould work. (T4 is not yet tested)
* 2. 

## Treadmill

3 - Green: REED/Tachiometer signal

## Connection:
9V can be used to power your board, you just need a power converter to 5V
Ground you connect to your ground.
REED, this you need to levershift to 3.3V used by ESP32 and connect as REED (usually pin 26 on the ESP)
Something like https://www.digikey.se/sv/products/detail/sparkfun-electronics/BOB-12009/5673795 could probably be used

Incline is read by a separate sensor (MPU6050).

Thats all!

## Level 2 integration: Controll the Treadmill

### B:
From the treadmill handbar there goes a harnes to the computer with 6 cables
* 1 - Green 
* 2 - Yellow
* 3 - Red
* 4 - Orange
* 5 - Pink
* 6 - Purple

This is the button on the handbar, e.g Incline Down, Incline Up, Start, Stop, Speed -, Speed +

They are 5V when not pressed and 0V when pressed. To controll them the software set them to 0v for about 200ms.
Unfortunaly I don't remeber the order but it was quite easy to figure out, just measure voltage on one and press each button one at a time.

## Connection:
All or some can be connected to the project (as you wish), same as with the REED signal above you need to levershift to 3.3V used by the ESP32. In my setup I have connected all of this on the other side of the levelshift together with 6 buttons to a I2C based GPIO extender chip AW9523 on my PCB ( https://www.adafruit.com/product/4886 might be used )

Supplier Link:
[https://www.sport-tiedje.de/taurus-laufband-t9.5-tf-t95-2](https://www.sport-tiedje.de/taurus-laufband-t9.5-tf-t95-2)