This is the page that describes the hardware of the m365 Pro dashboard.

* CPU: NORDIC N51802 FQAAA1
* LCD Driver: TM1637

Cable with blue connector:

RX GND

TX VCC

To power the dashboard without the scooter, hook it up to the 5V and GND of and arduino UNO for instance. I tried using a Bench supply but the dashboard didn't seem to like it as it only periodically turned on and didn't have a stable "boot beep". Bonus: connect the RESET line to GND and use the rx and tx pins of your arduino as a serial adaptor.

* The buzzer is hooked up to the nReset line, which makes it beep on every boot. I still need to find out though how it is being accessed by the firmware.

***

## How I determined where the different wires are:

In order to find out where VCC and GND are I oriented myself on the exposed pads of the proprietary connector, the (serial connector breakout?) and the TM1637 chip. The reference for that chip told me which pin has GND and where it gets its 3.3-5V from so with a multimeter you can trace the points back to the cable. Neat.