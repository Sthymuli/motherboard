# Sthymuli-motherboard
This repo contains the PCB for the Sthymuli motherboard. Sthymuli is an educational robot for children that promotes collaborative learning.

The motherboard is a doughnut shape with add-on boards that plug in the center. This shape lets up to four children use the device at the same time, with equal access.

## 3D view

| Top | Bottom |
|---|---|
| ![Top side 3D render](exports/Sthymuli-motherboard_3d_top.png) | ![Bottom side 3D render](exports/Sthymuli-motherboard_3d_bottom.png) |

## Exports

Regenerated automatically by the [export workflow](.github/workflows/export.yml) on every push to `main` that changes the design:

* [Schematic (PDF)](exports/Sthymuli-motherboard_schematic.pdf)
* [Layout (PDF, one page per layer)](exports/Sthymuli-motherboard_layout.pdf)
* [3D model (STEP)](exports/Sthymuli-motherboard.step), with only the parts placed on the board
* [3D render, top](exports/Sthymuli-motherboard_3d_top.png) / [bottom](exports/Sthymuli-motherboard_3d_bottom.png)
* JLCPCB fabrication files:
  * [Gerbers + drill files (zip)](exports/Sthymuli-motherboard_gerbers.zip), 6 layers
  * [BOM (CSV)](exports/Sthymuli-motherboard_bom.csv): Comment, Designator, Footprint, LCSC Part #, Quantity
  * [Placement / CPL (CSV)](exports/Sthymuli-motherboard_cpl.csv): Designator, Mid X, Mid Y, Rotation, Layer; only the parts in the BOM

  Bottom-side rotations are converted to JLC's convention (180 - KiCad angle), because KiCad mirrors bottom parts and JLC does not.

  Check part rotations in JLC's placement preview before ordering. KiCad and JLC sometimes use a different 0� for the same package.

To run the same export locally: `scripts/export.sh` (see the comment at the top of the script for the Flatpak KiCad variant).

## Board

* 6-layer board for JLCPCB (outer layers 1 oz, inner layers 0.5 oz), with via-in-pad.
* All parts come from the project library `lib/sthymuli_jlc`, with the JLC part number in the `LCSC` field.
* The board is held by clips; it has no mounting holes.

## Features

* **MCU**: ESP32-S3-WROOM-1 (N16). Firmware is flashed and logged over native USB on the USB-C port; BOOT button (SW102, ALPS SKRTLAE010 side-push, flush with the top edge).
* **Power button** (SW101, SKRTLAE010 on the bottom side, stacked under SW102) with a soft-power latch: the ESP holds the rail on through `ESP_PWR_HOLD`.
* **USB-C** input with USB PD: the CH224K requests 9 V. Input path: PTC fuse, TVS and LM74700 ideal diode.
* **Battery**: single-cell **LiFePO4** (by design; not Li-ion).
  * CN3801 buck charger, charging to 3.625 V, with a 10k NTC (TH301) on the board.
  * HY2112-AB cell protection (3.75 V / 2.10 V) with 2× WSD20100 MOSFETs.
  * Each of the four sides has its own 2 A polyfuse (F401–F404).
* **Rails**: 5 V from a TPS61088 boost, with an SY6280 current-limited switch at about 2 A. 3.3 V from a TPS63802 buck-boost.
* **Audio input**: ES7210 4-channel microphone ADC (I2S/TDM to the ESP), one analog microphone input per side.
* **IR remote receiver** (IRM-H638T).
* **RGB LED**: one WS2812B on the motherboard, which starts a chain that runs through the four side boards.
* **I2C**: a TCA9548A mux (address 0x77) gives the four side boards and the add-on connector each their own bus.

## Connectors

### Side boards: FPC101–FPC104 (15 pins, 1.0 mm pitch)

There is one connector per side: East, South, West and North.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | +5V | 9 | MIC P |
| 2 | +3V3 | 10 | GND |
| 3, 4 | BAT+ (through the side's polyfuse) | 11 | WS2812 data in (to the side) |
| 5, 6 | B- | 12 | WS2812 data out (from the side) |
| 7 | GND | 13 | SDA (side's mux channel) |
| 8 | MIC N | 14 | SCL (side's mux channel) |
| | | 15 | Accelerometer interrupt |

### Add-on connector: RJ101 (RJ45 with LEDs)

The pinout keeps every Ethernet pair (1-2, 3-6, 4-5, 7-8) free of supply-to-supply and supply-to-I2C combinations. A plugged-in Ethernet cable or switch therefore cannot short a rail through its transformer windings.

| Pin | Signal | Ethernet pair |
|---|---|---|
| 1 | GND | 1-2 |
| 2 | EXT_GPIO_3 (IO42, 100R) | 1-2 |
| 3 | EXT_GPIO_2 (IO8, 100R) | 3-6 |
| 4 | SDA_EXT (mux channel 4, 33R) | 4-5 |
| 5 | SCL_EXT (mux channel 4, 33R) | 4-5 |
| 6 | +3V3 | 3-6 |
| 7 | EXT_GPIO_1 (IO7, 100R) | 7-8 |
| 8 | +5V | 7-8 |

The jack's two LEDs show the charger status: pins 9-10 light when charging is done (`ESP_CHG_DONE`), and pins 11-12 light while charging (`ESP_CHG_CHRG`).

> The pinout changed on 2026-12-13: SDA moved from pin 6 to pin 4, +3V3 from pin 7 to pin 6, and GPIO1 from pin 4 to pin 7. Add-on boards made for the old pinout must be updated.

## Add-on boards (planned)

These plug into the RJ45 in the center:

* IMU
* Color sensor
* 2 DC motor channels (the motor driver is on the add-on board, not on the motherboard)
* LEDs
* IR proximity sensor / analog pin for sensing

## Cost estimate (JLCPCB, 2026-12-13)

One robot set is 1 motherboard + 4 [cardinal boards](../Sthymuli-cardinalboard) (one per side). Order totals in USD, before shipping, VAT and duties.

| Robot sets | 1* | 3 | 5 | 10 | 20 | 50 | 100 | 1000 |
|---|---|---|---|---|---|---|---|---|
| **Motherboard** (count) | 2 | 3 | 5 | 10 | 20 | 50 | 100 | 1000 |
| PCB, 6 layers (estimate) | 32 | 32 | 32 | 45 | 68 | 125 | 210 | 1 550 |
| Parts | 49 | 67 | 105 | 186 | 358 | 778 | 1 423 | 12 345 |
| Assembly | 179 | 181 | 184 | 192 | 208 | 255 | 331 | 1 480 |
| **Cardinal board** (count) | 4 | 12 | 20 | 40 | 80 | 200 | 400 | 4000 |
| PCB, 2 layers (estimate) | 7 | 10 | 13 | 22 | 38 | 75 | 130 | 950 |
| Parts | 47 | 121 | 198 | 346 | 684 | 1 521 | 3 037 | 29 073 |
| Assembly | 100 | 104 | 108 | 119 | 139 | 201 | 304 | 2 157 |
| **Total** | **414** | **515** | **641** | **909** | **1 495** | **2 956** | **5 435** | **47 554** |
| **Per robot** | 414 | 172 | 128 | 91 | 75 | 59 | 54 | 47.6 |
| One motherboard | 130 | 93 | 64 | 42 | 32 | 23 | 19.6 | 15.4 |
| One cardinal board | 38.6 | 19.6 | 16.0 | 12.2 | 10.8 | 9.0 | 8.7 | 8.0 |

\* JLC assembles at least 2 boards, so ordering 1 set gets you 2 motherboards.

How the figures were made:

* **Parts:** live JLC/LCSC prices on 2026-12-13, bought at JLC's minimum order quantity plus attrition.
* **Assembly:** Standard PCBA, because both boards have parts on both sides plus through-hole parts. Fees are from the [JLC PCBA price page](https://jlcpcb.com/help/article/pcb-assembly-price) (Oct 2026).
  * Setup, double-sided: $51.12.
  * Stencil: $16.42.
  * SMT: $0.0016 per joint, with a minimum of $0.48 per board. Joints per board: 618 (motherboard), 173 (cardinal board).
  * Hand soldering: $0.0164 per joint plus $3.58 per order. Through-hole joints per board: 36 (motherboard, USB-C and RJ45), 2 (cardinal board, 18650 holder).
  * Feeder loading: $1.53 per unique part.
* **PCBs:** estimates, not a live quote. Check on the JLC quote page.
  * Motherboard: 6 layers, 102 × 38 mm, ENIG, via-in-pad (free on 6+ layers).
  * Cardinal board: 2 layers, 140 × 45 mm panel including the sensor board.
* **Not included:** shipping, VAT, duties, X-ray and fixture fees, batteries, enclosure.

Main cost drivers:

* **Small runs:** about $274 of fixed fees per batch (setup, stencil and feeder loading for the two orders).
* **Motherboard parts, about $14 per board at volume:** ESP32-S3-WROOM-1-N16, then LM74700, TPS61088 and the USB-C connector.
* **Cardinal board parts, about $7.6 per board, so about $30 per robot:** the VL53L5CX alone costs $4.8–7.2 per board, the largest single cost in the set.
* **Panelising the cardinal board:** 4 boards per panel would avoid the $0.48 per-board SMT minimum (about $800 at 1000 sets).

Stock at JLC on 2026-12-13:

* **Out of stock:** CH224K (C970725), BAT54WS (C7502694) and APDS-9960 (C93222). Replace them with in-stock parts before ordering.
* **Short from 100 sets:** WSD20100DN56, the 47 mΩ shunt (C859912) and the SMD header (C5242198).
* **Short at 1000 sets:** USB-C, VL53L5CX and the 18650 holder.
