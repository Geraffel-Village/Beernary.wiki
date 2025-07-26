Welcome to the b33rn4rycounter wiki!

take a look at https://wiki.geraffel-village.de/doku.php?id=geraffel:b33rn4ry

Most recent update: adding a [3color signal-light](https://github.com/Geraffel-Village/b33rn4rycounter/files/12183125/3color.signal-light.PDF)

## partslist for operator-device

* Powersocket; Kaltergäte-Einbaubuchse
* PSU 230v -> 12V; 2,1A (MeanWell RS-25-12)
* voltage regulator; 12V -> 5V
* Raspberrry Pi 3B
* B33rn4ryCounterPCB
  * RTC
  * FET (L2203N / L3705N) + resistor 1k and 100k + control-LED (330R)
  * z-diode 3V3 + resistor 47R
  * BC550C (Levelshift for counter) + 100k + 4,7k
  * BC548C
* 2 x DIN socket 5-pin
* 2 diodes (for freerun of valve); 1N1005
* LCD-Module; 3 x 21; HD44780
  * Poti for contrast adjustment
* 4 Port USB-Hub (internal)
* Arduino Metro Mini
* (USB NCF-reader 13MHz)
* (capacitor voltagestabilization)