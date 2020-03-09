This is the page that describes the hardware of the m365 Pro dashboard.

CPU: NORDIC N51802 FQAAA1
LCD Driver: TM1637

Cable with blue connector:

RX GND

TX VCC

To power the dashboard without the scooter, hook it up to the 5V and GND of and arduino UNO for instance. I tried using a Bench supply but the dashboard didn't seem to like it as it only periodically turned on and didn't have a stable "boot beep". Bonus: connect the RESET line to GND and use the rx and tx pins of your arduino as a serial adaptor.