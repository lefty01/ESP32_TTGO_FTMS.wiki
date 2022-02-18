
| GPIO | Input | Output | T4  | T-Display | Wt32-SC01 | Notes |
| ---- | ----- | ------ | --- | --------- | --------- | ----- |
|  0 | pulled up | OK | * |   | * | **outputs PWM signal at boot** |
|  1 | TX | OK | * |   | * | TX pin  **debug output at boot** |
|  2 | OK | OK | (SD) | * | * | connected to on-board LED |
|  3 | OK | RX | * |   |   | RX pin **HIGH at boot** |
|  4 | OK | OK | * (ILI9341) |   | * |  |
|  5 | OK | OK | (ILI9341) | * |   | outputs PWM signal at boot |
|  6 |  x |  x |   |   |   | integrated SPI flash |
|  7 |  x |  x |   |   |   | integrated SPI flash |
|  8 |  x |  x |   |   |   | integrated SPI flash |
|  9 |  x |  x |   |   |   | integrated SPI flash |
| 10 |  x |  x |   |   |   | SPI flash |
| 11 |  x |  x |   |   |   | SPI flash |
| 12 | OK | OK | (ILI9341) | * | * | boot fail if pulled high |
| 13 | OK | OK | (SD)  | * | * |  |
| 14 | OK | OK | (SD)  |   | * | outputs PWM signal at boot |
| 15 | OK | OK | (SD)  | * | * | outputs PWM signal at boot |
| 16 | OK | OK |   |   |   |  |
| 17 | OK | OK |   | * |   |  |
| 18 | OK | OK | (ILI9341) |   |   |  |
| 19 | OK | OK | * |   |   |  |
| 21 | OK | OK |   |   | * |  |
| 22 | OK | OK |   |   | * |  |
| 23 | OK | OK | (ILI9341) |   | * |  |
| 25 | OK | OK |   | * | * |  |
| 26 | OK | OK |   | REED | REED |  |
| 27 | OK | OK | (ILI9341) | * | * |  |
| 32 | OK | OK | * (ILI9341) | * | * |  |
| 33 | OK | OK | * | * | * |  |
| 34 | OK |  x | * |   | * | **input only** |
| 35 | OK |  x | * |   | * | **input only** |
| 36 | OK |  x | * | * | * | **input only** SVP |
| 37 | OK |  x | (Button2) | * |   | **input only** |
| 38 | OK |  x | (Button1) | * |   | **input only** |
| 39 | OK |  x | (Button3) | * | * | **input only** SVN |

