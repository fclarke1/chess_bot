# Hardware

This document lists the electronic parts of the board and describes how they talk to one another. The drivers for these parts are outside the Python code in this repository (see [ARCHITECTURE.md](./ARCHITECTURE.md), "Out of scope"), but the reference main loop `esp32/main.py` (PLAN.md step 8) follows this document. The terms come from [CONTEXT.md](../CONTEXT.md). The document records the owner's decisions of 2026-12-31.

## Decisions

- DECISION (2026-12-31): one power source, two rails. A USB 5 V 2 A charger with a USB-A to USB-C cable powers the ESP32-S3-DevKitC-1. (A USB-C to USB-C cable may give no power: the DevKitC-1 may lack the CC pull-down resistors that a USB-C charger needs. Test it at stage 1.) The onboard regulator gives 3.3 V to the ESP32, the PCF8575 modules, and the OLED. The HT16K33 takes 5 V from the DevKitC 5V pin, inside its 4.5 to 5.5 V datasheet range, behind a BSS138 bidirectional I2C level shifter module. A 100 µF electrolytic capacitor on the 5 V rail next to the HT16K33 supplies the LED scan pulses. Reasons: the LED current is then in spec (25 mA pulses, full brightness), and it comes from the 5 V rail, so the 3.3 V regulator peak falls from 730 mA to 530 mA against its 800 mA rating. Cost: one module, one capacitor, 14 joints, four extra wires. The 3.3 V-only option (HT16K33 below its minimum voltage, dimmer, untested current) was rejected.
- Microcontroller: an ESP32-S3-DevKitC-1 board or a pin-compatible copy. Espressif's own N8R8 variant is end of life at DigiKey and Mouser (2026-12-31). Buy the Espressif ESP32-S3-DevKitC-1-N32R16V (board v1.1, ESP32-S3-WROOM-2 module, 32 MB flash, 16 MB octal PSRAM, same pinout; Mouser stocks it, DigiKey UK lists it on backorder) or, as a second choice, the Waveshare ESP32-S3-DEV-KIT-N8R8 with headers (ESP32-S3-WROOM-1-N8R8, same pinout, The Pi Hut, often sold out). Both have octal PSRAM, so GPIO 35 to 37 are taken, as the pin plan already assumes, and both need the `SPIRAM_OCT` MicroPython variant. The QT Py ESP32-S3 stays as a spare. With PSRAM, the 100 KB heap target in ARCHITECTURE.md is a lower bound, not a limit.
- Reed switches: 64, one per square, read by four PCF8575 I2C expanders. Each chip reads two ranks and returns 2 bytes with no register setup. The MCP23017 was rejected: since datasheet revision D (June 2022) Microchip lists GPA7 and GPB7 as output only, so the chip has 14 inputs, not 16. An 8 × 8 diode matrix on 16 GPIO was rejected: it saves 4 modules and about 12 joints but adds 64 diodes with a polarity, a scan loop, and uses 16 GPIO.
- Buttons: 10, each on one ESP32 GPIO with the internal pull-up.
- LEDs: 81 single-colour 3 mm LEDs, one at each square corner (9 × 9 grid), driven by the HT16K33 LED matrix driver over I2C. Addressable RGB LEDs were rejected: 4 legs per LED (324 joints against 162), a 5 V data line, and a chain that stops at a dead LED.
- Display: SSD1306 OLED, 128 × 32, I2C. One line of 16 characters.
- Engine: Raspberry Pi 4 (4 GB, 64-bit) at `pibot:8030` over Wi-Fi. See [ADR 0002](./adr/0002-rodent-iv-on-raspberry-pi-as-engine.md).

## System diagram

```
 USB 5 V 2 A charger, USB-A to USB-C cable
        |
        v
 +------------------------------+          Wi-Fi           +--------------------+
 | ESP32-S3-DevKitC-1 (N16R8)   |<------------------------>| Raspberry Pi 4     |
 |  5 V -> 3.3 V regulator      |   HTTP POST /move        |  Docker: Rodent IV |
 |  3V3 pin: PCF8575 x4, OLED   |   HTTP GET /personalities|  pibot:8030        |
 |  5V pin: HT16K33 + 100 uF    |                          |                    |
 |                              |                          +--------------------+
 |  GPIO 4..9, 15..18 <-- 10 buttons (to GND, internal pull-up)
 |  GPIO 38 --> onboard status LED (WS2812)
 |  GPIO 1 = SDA, GPIO 2 = SCL
 +------+-----------------------+
        |  I2C, 3.3 V, 400 kHz, module pull-ups only
        +-----+-----------+-----------+-----------+-----------+-----------+
              |           |           |           |           |           |
         PCF8575     PCF8575     PCF8575     PCF8575     SSD1306    BSS138 level
          0x20        0x21        0x22        0x23        0x3C      shifter module
        ranks 1-2   ranks 3-4   ranks 5-6   ranks 7-8    display    3.3 V | 5 V
         16 reeds    16 reeds    16 reeds    16 reeds    128 x 32         |
                                                                       HT16K33 at 5 V
                                                                        0x70, 81 LEDs
                                                                      16 x 8 matrix
```

Data flow: reed switches → PCF8575 → sensor driver → occupancy map → controller → `Output` → display driver (SSD1306), LED driver (HT16K33), engine client (Wi-Fi). Buttons → button driver → controller.

## Parts

| Part | Qty | Have | What it is for |
|---|---|---|---|
| ESP32-S3 DevKitC-1 copy, module marked ESP32-S3-N16R8 (16 MB flash, 8 MB octal PSRAM), pre-soldered headers, eBay | 1 | Ordered 2026-12-31 | Runs the controller and the drivers. Talks to `pibot` over Wi-Fi. The N8R8, N8R2, N16, and N32R8V Espressif boards are obsolete; the N16R8 is on backorder. |
| Adafruit PCF8575 breakout (5611), 16-bit I2C expander, STEMMA QT, address by solder jumpers | 4 | Ordered 2026-12-31 | Reads the 64 reed switches, 16 per module. Returns the occupancy map as 8 bytes. Addresses 0x20 to 0x23 by the A0 to A2 jumpers. Must be the PCF8575 (2.5 to 5.5 V), not the PCF8575C (4.5 V minimum). |
| Reed switch, normally open, glass, about 2 × 14 mm, 10 to 15 AT | 72 | Trial set | One under each square. Closes when a piece with a magnet stands on it. 64 plus spares. Do not bend the leads at the glass body. |
| Neodymium disc magnet, 6 × 2 mm or 10 × 3 mm, N42 | 40 | Trial set, 20 of each size | One in the base of each piece. 32 plus spares for promotion pieces. Stage 4 selects the size. |
| HT16K33 breakout | 1 | Yes | Drives the 81 corner LEDs over I2C. Constant current, so no resistors. Address 0x70. |
| LED, 3 mm, diffused, red, 100 mcd or more at 20 mA, viewing angle 40° or wider (for example Kingbright WP7104SRD/D, 150 mcd, 40°) | 100 | Trial set | One at each square corner, flush in a 3 mm hole. Shows the highlight. 81 plus spares. Red, so the matrix stays well inside the driver's voltage headroom. |
| Adafruit SSD1306 OLED, 128 × 32, I2C (4440) | 1 | Ordered 2026-12-31 | The display: one line of 16 characters. Address 0x3C. |
| Push button | 10 | Yes | confirm, undo, promote_q, promote_r, promote_b, promote_n, side, personality, strength, think_time. One GPIO each. |
| USB charger, 5 V 2 A, USB-A socket, and a USB-A to USB-C cable under 1 m | 1 | Check the drawer | Powers everything through the DevKitC USB port. |
| Capacitor, 100 nF ceramic (KEMET C320C104K5R5TA) | 10 | Ordered 2026-12-31 | One next to each chip supply pin. Modules usually carry one already. |
| Stripboard or perfboard | some | No | Holds the 64 reed wire joints and the modules. A breadboard is too small. |
| Hook-up wire, 22 to 24 AWG, plus bare tinned bus wire and enamelled bus wire | 1 roll each | Check | Bus wires for the reed grounds and the LED matrix; bare in one direction, enamelled in the other, so the wires cross without a short. |
| Pre-crimped Dupont ribbon, female to female, 40 way, 150 mm (Adafruit 3141), split as needed | 2 | Ordered 2026-12-31 | I2C, 3V3, GND, and the 10 button lines to the DevKitC header with no solder at the ESP32 end. |
| Raspberry Pi 4, 4 GB | 1 | Yes | Runs Rodent IV in Docker at `pibot:8030`. |
| Adafruit BSS138 bidirectional I2C level shifter (757), 4 channel | 1 | Ordered 2026-12-31 | Joins the 3.3 V I2C bus to the HT16K33 at 5 V. Two of its four channels used. |
| Capacitor, 100 µF electrolytic, 16 V (Panasonic ECA-1CM101) | 1 | Ordered 2026-12-31 | On the 5 V rail next to the HT16K33. Supplies the LED scan pulses. |
| SN74HCT245N | 0 | Yes (2) | Not needed. |
| QT Py ESP32-S3 | 0 | Yes | Not needed. Spare. |

Test 5 reed switches and 5 magnets through the board top before the bulk order.

Order 1 was bought on 2026-12-31: the board from eBay, the rest from Mouser UK (Adafruit 5611 × 4, Adafruit 4440, Adafruit 757, Panasonic ECA-1CM101, KEMET 100 nF × 10, Adafruit 3141 × 2). The 100 red 3 mm LEDs were not bought and stay in order 2. Whether the USB power meter was in the Mouser order is not recorded.

Purchases before order 1 (trial sets):

| Part | Source | Detail |
|---|---|---|
| Magnets, 6 mm × 2 mm, N42, 0.76 kg pull, pack of 20 | magnetexpert.com | First choice: small enough for a pawn base. |
| Magnets, 10 mm × 3 mm, N42, 2.1 kg pull, pack of 20 | magnetexpert.com | Fallback if the 6 mm magnet does not close the reed through the board top. |
| Reed switches, Standex-Meder, 10 W | CPC | Quantity in the trial set to confirm; stage 4 needs 8. |
| SN74HCT245N × 2 | CPC | Not needed. |

## Power

| Load on the 3.3 V rail | Current | Note |
|---|---|---|
| ESP32-S3 module | 100 mA typical, 500 mA peak | Wi-Fi transmit bursts. |
| SSD1306 | 20 mA | |
| PCF8575 × 4 | 10 mA worst case | Each closed reed sinks the weak pull-up current, 30 to 300 µA by the datasheet; 32 pieces × 300 µA = 9.6 mA. |
| Total | about 530 mA peak, 150 mA typical | The DevKitC regulator is an SGM2212-3.3, rated 800 mA. The peak lasts for one Wi-Fi burst; the average dissipation is about 0.3 W. |

| Load on the 5 V rail | Current | Note |
|---|---|---|
| HT16K33 and LEDs | 400 mA peak, under 40 mA average | Peak is one COM line with 16 LEDs at 25 mA for 1/9 of the time. The 100 µF capacitor supplies the pulse. |
| 3.3 V regulator input | 530 mA peak, 150 mA typical | |
| Total from the charger | under 1 A peak, about 0.2 A average | The charger gives 2 A. |

The PCF8575 modules, the OLED, and the level shifter LV side take 3.3 V from the DevKitC 3V3 pin. The HT16K33 and the level shifter HV side take 5 V from the DevKitC 5V pin, which is the USB input before the regulator. All grounds join at the DevKitC GND pins. Each chip has a 100 nF capacitor across its supply pins, and the HT16K33 also has the 100 µF electrolytic (positive lead to 5 V).

Level shifter wiring:

| From | To |
|---|---|
| DevKitC 3V3 | Module LV |
| DevKitC 5V | Module HV, HT16K33 VCC, capacitor + |
| DevKitC GND | Module GND, HT16K33 GND, capacitor − |
| Bus SDA (3.3 V) | Module A1 |
| Bus SCL (3.3 V) | Module A2 |
| Module B1 | HT16K33 SDA |
| Module B2 | HT16K33 SCL |

## I2C bus

| Device | Address | Role | Bytes per transaction |
|---|---|---|---|
| PCF8575 | 0x20 | Ranks 1 and 2 | Read 2 |
| PCF8575 | 0x21 | Ranks 3 and 4 | Read 2 |
| PCF8575 | 0x22 | Ranks 5 and 6 | Read 2 |
| PCF8575 | 0x23 | Ranks 7 and 8 | Read 2 |
| SSD1306 | 0x3C | Display | Write 512 + commands on a text change |
| HT16K33 | 0x70 | LEDs, on the 5 V side of the level shifter | Write 17 on a highlight change |

- Bus: `machine.I2C(0, sda=Pin(1), scl=Pin(2), freq=400_000)`.
- Pull-ups: add none. Each breakout module carries its own 10 kΩ pull-ups. On the 3.3 V side the four PCF8575 modules, the OLED, and the level shifter LV side give 1.67 kΩ in parallel, which sinks 2.0 mA, inside the I2C limit of 3 mA but with little margin. Remove the pull-up resistors from two or three of the PCF8575 modules so the total is 2.5 to 3.3 kΩ. The 5 V side has only the level shifter HV pull-ups and the HT16K33 breakout's own: fine as they are. With 3.3 kΩ and 200 pF of wire the rise time is about 560 ns, inside the 100 kHz limit of 1000 ns; for 400 kHz (300 ns limit) keep the total near 2 kΩ or shorten the wires.
- Wire length: the bus runs under the board, under 1 m in total. Start at 400 kHz; drop to 100 kHz if a scan is unreliable. At 100 kHz the four reed reads take 1.1 ms and a display frame 46 ms, still inside the budget.
- First test after wiring: `i2c.scan()` returns `[32, 33, 34, 35, 60, 112]`.

## ESP32 pins

| Function | GPIO | Note |
|---|---|---|
| I2C SDA | 1 | All six I2C devices |
| I2C SCL | 2 | |
| confirm | 4 | Internal pull-up, button to GND |
| undo | 5 | |
| promote_q | 6 | |
| promote_r | 7 | |
| promote_b | 15 | |
| promote_n | 16 | |
| side | 17 | |
| personality | 18 | |
| strength | 8 | |
| think_time | 9 | |
| Status LED | 38 | Onboard WS2812 RGB LED on Espressif board v1.1 (GPIO 48 on v1.0; check the Waveshare wiki for its pin). Driven with `neopixel.NeoPixel(Pin(38), 1)`. Wi-Fi state. |

Pins to avoid: 0, 3, 45, 46 (strapping pins), 19 and 20 (USB), 26 to 37 (flash and PSRAM), 43 and 44 (UART0 REPL).

## Reed switches

Wiring. Each square has one reed switch under its centre. One lead goes to a PCF8575 pin, the other to ground. The module at 0x20 reads rank 1 on P00 to P07 (file a on P00) and rank 2 on P10 to P17. The next modules follow the same pattern for ranks 3 to 8. A common ground wire runs along each rank; the eight reed leads of the rank join it.

The PCF8575 has no registers. Every pin is a quasi-bidirectional input with a weak pull-up (about 100 µA). A read returns 2 bytes: P0 then P1. An open switch reads 1, a closed switch reads 0.

Read sequence in the sensor driver, every 10 ms:

```
for n, addr in enumerate((0x20, 0x21, 0x22, 0x23)):
    data = i2c.readfrom(addr, 2)          # P0 = rank 2n+1, P1 = rank 2n+2
    raw[2 * n] = ~data[0] & 0xFF          # 1 = occupied
    raw[2 * n + 1] = ~data[1] & 0xFF
```

At start-up the driver writes `b"\xff\xff"` to each module once, so every pin is an input. (The power-on state is already high; the write guards against a restart of the ESP32 without a power cycle.)

Timing in the sensor driver, per square:

- Occupied: when the raw bit reads 1 in two reads in a row (20 ms), the driver reports the square occupied. A reed switch bounces for about 1 ms, so 20 ms is enough.
- Empty: when the raw bit reads 0 for 150 ms without a break (the removal delay from CONTEXT.md), the driver reports the square empty. A piece slid across a square edge or a wobbling piece does not report.
- The driver sends the occupancy map to the controller only when a reported bit changes.

The cost is 4 I2C reads of 2 bytes, about 0.3 ms per poll at 400 kHz.

Magnet position. A disc magnet with its axis vertical, centred over the middle of the reed, often does not close it: the reed manufacturers (Standex-Meder application notes) describe a dead zone at the centre of the switch for a perpendicular magnet, because both blades get the same pole. So mount each reed switch with its contact gap 5 to 8 mm off the square centre, so the magnet in the piece sits over one blade. A magnet must also not close the reed of the next square: with a 6 mm magnet and a 14 mm reed the pull-in distance is about 10 to 15 mm, and the square pitch is 50 mm or more. The 5-switch test confirms both through the real board top, with the piece moved around inside its square.

## Buttons

Each button connects one GPIO to ground. The pin uses the internal pull-up, so a press reads 0. The button driver polls every 10 ms and debounces for 20 ms (two reads in a row). It sends to the controller:

- `confirm` on release after a press shorter than 2 s.
- `confirm_long` when the press reaches 2 s, and nothing on the release. 2 s, because `confirm_long` resigns the game and, in RESUME, deletes the saved game; a 1 s hold happens by accident.
- Every other name on the press.

## LEDs

The HT16K33 drives a 16 × 8 matrix: ROW0 to ROW15 are current sources (anodes) and COM0 to COM7 are sinks (cathodes). The chip scans the 8 COM lines one at a time at 1/9 duty. The ROW outputs are current sources, so the LEDs need no series resistors. The datasheet (DC characteristics, IOH1) specifies them at VDD = 5 V: 20 to 40 mA (25 typical) with 2 V across the driver, 25 to 50 mA (30 typical) with 3 V across it, ±5 %. With a red LED (about 1.9 V) at 5 V the driver has about 2.8 V, inside the specified range, so each lit LED gets about 25 to 30 mA pulses and about 3 mA average. The 16-step dimming turns it down if it is too bright.

Corner grid. Corner `(f, r)` has file index `f` = 0 to 8 (0 at the left edge of the a-file) and rank index `r` = 0 to 8 (0 at the bottom edge of rank 1). Square `(x, y)` with file `x` = 0 to 7 and rank `y` = 0 to 7 has the corners `(x, y)`, `(x + 1, y)`, `(x, y + 1)`, `(x + 1, y + 1)`.

Matrix map. The 72 corners of rows 0 to 7 use a regular grid. The 9 corners of the top row (r = 8) use the spare ROW outputs:

| Corner | ROW (anode) | COM (cathode) |
|---|---|---|
| `(f, r)` with r = 0 to 7 | ROW f | COM r |
| `(f, 8)` with f = 0 to 6 | ROW 9 + f | COM 0 |
| `(7, 8)` | ROW 9 | COM 1 |
| `(8, 8)` | ROW 10 | COM 1 |

Wiring. Nine anode bus wires run top to bottom, one per corner column, on ROW0 to ROW8. Eight cathode bus wires run left to right, one per corner row, on COM0 to COM7. Each LED bends one leg to each bus wire: 162 joints. The 9 top-row LEDs get their own anode wires to ROW9 to ROW15 and cathode wires to the COM0 and COM1 bus wires. 24 wires go from the bus wires to the HT16K33 breakout.

Display RAM. The HT16K33 holds 16 bytes: COM n uses byte `2n` for ROW0 to ROW7 and byte `2n + 1` for ROW8 to ROW15. The LED at (ROW k, COM n) is bit `k & 7` of byte `2n + (k >> 3)`. The LED driver keeps a `bytearray(16)`, sets the bits for the lit corners, and writes it with `i2c.writevto(0x70, (b"\x00", frame))`, which allocates nothing. Start-up order: `0x21` (oscillator on), `0xEF` (full brightness; `0xE0` to `0xEF` give 16 steps), a blank frame, then `0x81` (display on, no blink). The blank frame goes before `0x81`, or the power-on RAM contents show for one frame.

Patterns. The HT16K33 blink setting applies to the whole matrix, so the LED driver does the per-LED pattern in software with a 250 ms tick and rewrites the 16 bytes on each tick while a blinking role is present:

| Role | Pattern |
|---|---|
| `from` | Steady |
| `to` | Steady |
| `remove` | Slow blink, 1 Hz |
| `restore` | Slow blink, 1 Hz |
| `wrong` | Fast blink, 2 Hz |

Adjacent squares share corners. When two roles meet at one corner, the role listed later in the highlight wins.

Worst case. In RESUME or after a wrong move, every square can carry `wrong`, so all 81 LEDs can be on. COM0 then sinks 16 LEDs at once. The datasheet gives 200 mA typical COM sink current at 0.3 V, which is 16 × 12.5 mA; above that the COM voltage rises and the LEDs on that line dim a little. This is the same load as a fully lit 16 × 8 Adafruit backpack and does no damage.

## Display

The SSD1306 at 0x3C shows one line of 16 characters in the 8 × 8 pixel font of MicroPython `framebuf`: 16 × 8 = 128 pixels, the full width. The display driver draws the text at y = 12 on the 128 × 32 panel and calls `show()`, which writes 512 bytes (about 11 ms at 400 kHz). The driver writes only when the text changes, so this cost does not land in every poll. The MicroPython `ssd1306` module from `micropython-lib` is the driver.

## Engine link

A Wi-Fi task joins the home network with `network.WLAN(STA_IF)` after the first occupancy read and reconnects when the link drops. The status LED shows the state: blue while connecting, off when connected.

The engine client sends `POST /move` to `pibot:8030` with the JSON from `protocol.build_request` (about 150 bytes) and reads the reply (under 100 bytes). It uses `asyncio.open_connection` so the main loop keeps polling the sensors and the buttons during the search. The timeout is `movetime_ms + 5000` ms. A timeout, a connection error, or a non-200 status becomes `on_engine_error`. `GET /personalities` runs once at start-up and feeds `on_personalities`.

## Main loop

One `asyncio` loop with these tasks:

| Task | Period | I2C cost |
|---|---|---|
| Poll reed switches | 10 ms | 4 reads, 0.3 ms |
| Poll buttons | 10 ms | none |
| `on_tick(now)` | 50 ms | none |
| LED pattern tick | 250 ms | 17-byte write when a blink toggles |
| Engine request | on `engine_request` | none |

After each controller call the loop applies the `Output`: display text to the display driver (write on change), highlight to the LED driver (write on change), `engine_request` to the engine client, `save_settings` and `save_game` to flash, and one event log line. `gc.collect()` runs after each commit.

`now` is a counter in ms that does not wrap: the loop adds `time.ticks_diff()` values to its own integer.

## Start-up sequence

1. Power on. The DevKitC 5V pin carries the USB 5 V to the HT16K33, and the regulator gives 3.3 V to the rest. The PCF8575 pins come up high (inputs). The HT16K33 comes up with the oscillator off (LEDs off). The OLED is blank.
2. MicroPython boots `main.py`. The loop creates the I2C bus and runs `i2c.scan()`. If a PCF8575 address is missing, the display (if present) shows `I2C FAULT xx` and the loop stops: the game cannot run without the sensors. A missing HT16K33 or SSD1306 goes to the event log and the loop continues without that output.
3. The loop writes `b"\xff\xff"` to each PCF8575, sends the HT16K33 start-up commands with the blank frame, and initialises the OLED.
4. The loop reads the settings and the saved game from flash and calls `load_settings`, then `load_game`.
5. The loop reads the reed switches once and calls `on_occupancy` with the first map. The controller shows the setup check or the resume check at once, before Wi-Fi is up.
6. The polling tasks start.
7. A Wi-Fi task joins the network and reconnects after a drop. It takes 2 to 30 s and never blocks the board. When the link is up and `Output.fetch_personalities` is set, the task calls `GET /personalities` and `on_personalities`. An engine request before the link is up fails at once and becomes `on_engine_error`, so the controller shows `ENGINE OFFLINE` and retries.

## Event data flow

| Event | Path | Time to the controller |
|---|---|---|
| Piece placed | Reed closes → PCF8575 bit 0 → raw 1 twice → map changes → `on_occupancy` | 20 to 30 ms |
| Piece lifted | Reed opens → raw 0 for 150 ms → map changes → `on_occupancy` | 150 to 160 ms |
| Button press | Pin reads 0 in two polls → `on_button` | 20 to 30 ms |
| Settle time | `on_tick` sees the map unchanged for 500 ms → commit | 500 to 550 ms |
| Engine move | `engine_request` → POST → reply → `on_engine_reply` → `ENGINE: Nf3` and 4 to 8 lit corners | think time + network |
| Highlight change | `Output.highlight` → LED driver frame → 17-byte I2C write | under 1 ms |
| Display change | `Output.display` → OLED `show()` | about 11 ms |

## Faults

| Fault | Effect | Handling |
|---|---|---|
| I2C read raises `OSError` | One poll lost | Retry on the next poll. After 10 failures in a row, show `I2C FAULT xx`. |
| Reed switch stuck open or closed | One square never changes | The controller shows `NO MATCH` or `WRONG`. The event log shows the stuck bit. Replace the switch. |
| Wi-Fi drop | Engine request fails | `on_engine_error` → `ENGINE OFFLINE`, the controller retries after 5 s. |
| `pibot` down | HTTP connect fails | Same as a Wi-Fi drop. |
| Brown-out during Wi-Fi burst | ESP32 resets | The saved game resumes (RESUME state). A 2 A charger and a short USB cable prevent it. |

## Buying stages

Order 1 holds everything for stages 1 to 5 of the test order. Order 2 holds the bulk parts for stage 6, after stages 3 and 4 have confirmed the LED type and the reed switch type. The owner's initial set must hold at least 8 reed switches, 8 magnets, and 10 LEDs for stages 3 to 5.

Order 1 (bought 2026-12-31): ESP32-S3 DevKitC-1 copy N16R8 with headers (eBay); 4 × Adafruit PCF8575 breakout; Adafruit SSD1306 OLED 128 × 32; Adafruit BSS138 level shifter; 100 µF electrolytic; 10 × 100 nF; 2 × 40-way Dupont ribbon (Mouser UK). Still to source from the drawer: the USB-A 5 V 2 A charger and the USB-A to USB-C cable.

Order 2 (quantities to own in total): 72 reed switches (Standex-Meder 10 W from CPC, same as the trial set), 40 magnets of the size that stage 4 selects (20 of each size are in hand, so 20 more of one size), 100 red 3 mm LEDs (Kingbright WP7104SRD/D or equivalent, Mouser; not yet bought), 2 stripboards, 10 m bare tinned copper wire 0.6 mm, 10 m enamelled copper wire 0.5 mm, hook-up wire. Same reed, magnet, and LED types as the ones that passed stages 3 and 4.

No resistors: the HT16K33 sets the LED current and the modules carry the I2C pull-ups.

## Build and test order

1. DevKitC alone: flash MicroPython, join Wi-Fi, run the controller tests with `mpremote` (PLAN.md step 9). Confirm that the board powers up from the charger and cable you will use in the board, not only from the computer.
2. Add the OLED: show `HELLO`.
3. Add the level shifter, the 100 µF capacitor, and the HT16K33 at 5 V with one red LED on ROW0 and COM0: confirm `i2c.scan()` sees 0x70 through the shifter, light the LED, and pick the dimming step that looks right through a 3 mm hole in a scrap of the board top.
4. Add one PCF8575 with 8 reed switches and 8 magnets on a scrap rank: find the reed offset at which a piece closes the switch from every position inside its square and not from the next square, then watch the bytes in the REPL and confirm the 20 ms and 150 ms timing.
5. Add the 9 LEDs of one corner row and the 10 buttons: run `esp32/main.py` with the controller and play the first moves of a game on the scrap rank against `pibot`. With a USB power meter on the cable, confirm the draw stays under 1 A peak and near 0.2 A average.
6. Full board: 64 reeds, 81 LEDs, stripboard. Run a full game.

## Firmware

Official MicroPython `ESP32_GENERIC_S3` build, `SPIRAM_OCT` variant (the boards above have octal PSRAM; the plain `SPIRAM` variant is for quad PSRAM and does not boot on them), flashed with `esptool`. The controller goes to `/lib` as `.mpy` files (see [PLAN.md](./PLAN.md), step 8). Drivers: `ssd1306` from `micropython-lib`; the PCF8575 and HT16K33 drivers are a few lines of `i2c.readfrom` and `i2c.writeto` each, as shown above.
