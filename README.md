# NanoForge328 v1.0

A compact ATmega328P development board designed from scratch in KiCad.

![Front of the board](images/NanoForge328_3D_Front.png)

## Features

- ATmega328P-AU (TQFP-32) at 16 MHz
- 7–12 V DC input with reverse-polarity protection and an L7805 5 V regulator
- 2×3 ISP header and 6-pin UART header with DTR auto-reset
- Labelled I/O headers, including ADC6 and ADC7
- Reset button, power LED and user LED on PB5
- 70 × 55 mm two-layer board with ground pours and four M3 holes

## Pinout

| Header | Pins (from pin 1) |
|---|---|
| J1 Power | VIN, GND |
| J2 ISP | MISO, 5V, SCK, MOSI, RESET, GND |
| J3 UART | GND, GND, 5V, RXD, TXD, DTR |
| J4 | PD2–PD7 |
| J5 | PB0–PB2 |
| J6 | PC0–PC5, ADC6, ADC7 |

RXD and TXD are named from the board's side: connect the adapter's TX to RXD and its RX to TXD.

## Getting started

1. Power the board through J1 **or** the UART 5 V pin, never both.
2. On a new chip, burn the Arduino bootloader through ISP. Select **Arduino Nano** with the **ATmega328P** processor.
3. Upload sketches through J3 using a 5 V USB-to-serial adapter. If uploading fails, try the **Old Bootloader** option to match the bootloader you burned.

The user LED is on Arduino pin 13 (PB5).

## Known limitations

- The L7805 needs about 7 V at its input. Because of the drop across D1, use at least 7.5 V on J1.
- The hardware has not yet been fabricated or tested.

## Repository contents

Suggested layout:

```
images/          board renders
schematic/       NanoForge328.pdf
manufacturing/   Gerber.zip, BOM.html, NanoForge328-all-pos.csv
```

## Author

Dev Vaghani
