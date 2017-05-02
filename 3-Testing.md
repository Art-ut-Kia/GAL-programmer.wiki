Before installing any GAL on the DIL socket, connect the two power supplies (5V and 12V respectively) and verify that the relevant voltages are retrieved on the DIL socket:
- +5V is to be measured between pin #24 (VCC) and pin #12 (GND)
- +12V between pin #2 and pin #12

Then connect the SUB-D25 to the PC printer port and launch "debug" DOS command.
This utility permits to activate each of the eight data pins of the LPT port one after each other.
For instance, the debug command ...:

```
- o 378 01
```
... set signal D0 to logical one (provided that you are using LPT1 at address 0x378).

D0 activation can be checked with a multimeter.

Repeat for D1, D2 ... D7 (01, 02, 04, 08, 10, 20, 40, 80) and verify on the DIL socket that the relevant signal goes high:

| bit | GAL signal |
| --- | ---------- |
| D0  | SDIN       |
| D1  | RA0        |
| D2  | RA1        |
| D3  | RA2        |
| D4  | RA3        |
| D5  | RA4        |
| D6  | RA5        |
| D7  | SCLK       |

The last two signals (SDOUT & STB) requires an oscilloscope to be observed. At least their correct wiring can be checked again with an ohm-meter.

Now its time to program our first GAL.