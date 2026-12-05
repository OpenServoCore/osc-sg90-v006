# OSC SG90 V006 board reference

This file describes Rev. 1A. It covers the parts, the MCU pinout, the connectors, the design targets, the reference designators and the fit in the servo case. No figure here is measured on a built board.

## Parts

- **MCU** - CH32V006F8U7 (RISC-V, 48 MHz, 62 KB flash, 8 KB RAM, UQFN-20, 105 C grade).
- **Motor driver** - TI DRV8837DSGR (U2). H-bridge with IN1/IN2 PWM, 1.8 A peak, overcurrent trip from 1.9 A, VM up to 11 V. Its exposed pad is on a small `PGND` pour that runs straight to the shunt. Two vias in the pad tie it to a second `PGND` pour on the back, to spread the heat of a long stall. The vias stop at the outer layers, because the inner ground plane is `GND`.
- **Current sense** - 100 mOhm kelvin-connected low-side shunt (R2) that feeds the MCU's on-chip op-amp in bare mode. An external four-resistor difference network sets G = 12000 / 1500 = 8. R5 / R8 (1K5) bring the shunt taps into the op-amp inputs. R10 (12K) is the feedback resistor. R7 (12K) ties the + input to `VREF`. `VREF` is a 2K / 1K divider off `+3V3` (R3 / R4, about 1.09 V). Two pull-ups (R6 / R9, 4K7) lift the op-amp inputs to about 0.82 V. With the divider's source resistance and the pull-ups included, the chain gives about 0.804 V/A (about 1 mA per count). Zero current reads at about 1.09 V, so both current directions are visible. The output saturates near +2.56 A and -1.32 A nominal. The network uses 1 % parts. Thus the zero spreads about +/-0.25 V from board to board, and firmware has to measure it at boot. With every resistor at 1 %, 999 boards of 1000 still read past +2.2 A. That clears an MG90 stall (about 1.7 A on 8.4 V) and the lowest overcurrent trip of the DRV8837, so the range fits the two servos this board is for. A gain of 10 would not fit. With a gain of 10, about one board in twenty would stop reading under 1.9 A.
- **LDO** - PJSEMI PJ54M33DE (U1), 350 mA, DFN1x1-4L (1 x 1 mm), 3-45 V input (55 V absolute max), +/-2 % output at 25 C, with current limit and thermal shutdown. It is picked for size over accuracy. `+3V3` is also the ADC reference, so the 2 % is a fixed scale error on every ADC reading of the board. Therefore `+3V3` should be measured on each board at bring-up. EN has no internal pull, so it is tied to `VSYS`. The package's centre pad is not in the pin table, so it is soldered but left unconnected. C1 (1 uF) is the input capacitor. C2 and C3 (10 uF each, 0402, 6.3 V) are the output capacitors. The datasheet asks for at least 10 uF on the output. One 6.3 V 0402 part keeps only about 4 uF of that at 3.3 V, so the board has two. `+3V3` still needs a check for ringing on the first board. The LDO runs straight off `VSYS`. At 8.4 V, each milliamp of `+3V3` costs about 5 mW in the LDO, at 250 C/W junction to ambient. The board draws about 17 mA, which gives about 22 C of rise.
- **Servo bus** - single-wire half-duplex UART on `PC0`, wired straight to the MCU through a 22 Ohm series resistor (R11). There is no buffer. D1 (H3V3U10B, 3.3 V, 0.3 pF) clamps the line at the connector, ahead of R11. D1 is a JLCPCB preferred part, so it has no loading fee. R12 is a 100K idle keeper to `+3V3` on the MCU side, so `DATA` never floats when no host is on the wire. R12 is too weak to be the bus pull-up. The bus pull-up is at the host end.
- **Power input** - 2S Li-ion (up to 8.4 V) on the servo cable. There is no bulk capacitor, only about 10 uF of ceramic capacitance. Thus it is best to avoid hot-plugging into a stiff 2S supply until a first board has been checked with a scope.
- **Debug** - WCH-LinkE over the CH32V006 1-wire SWDIO, on four pogo pads on the back (J4). An open solder jumper (JP1) can put SWDIO on the servo cable's `DATA` wire instead, in order to flash through the cable.
- **Position feedback** - potentiometer or a single-output analog sensor on J3, one channel on ADC A5.
- **Supply and terminal sense** - `VSYS` is measured through its own divider. Both motor terminals are referenced to a common bias (`VB`), so back-EMF is readable while the bridge coasts.
- **Temperature** - onboard NTC (TH1, 10K, B25/50 3950) under a 10K pull-up (R14), on ADC A6. C10 (100 nF) filters the node.
- **Board** - 13 x 10 mm, 4-layer 1.6 mm FR4 TG135 on JLCPCB's default stackup (JLC04161H-7628), HASL. Every part is on the front. Only the position sensor pads (J3) and the debug pads (J4) are on the back. The back silkscreen reads "SG90 V006 Rev 1A".

## MCU pinout

CH32V006F8U7, UQFN-20.

|Pin|Port|Net|Function used|
|---|---|---|---|
|1|PD7|`RST`|NRST, on the debug pads (J4 pin 4). PA4 is bonded to the same pin in this package, so PA4 must stay an input.|
|2|PA1|`OPA_N`|Op-amp - input (OPN0)|
|3|PA2|`VSNS`|ADC A0, supply sense|
|4|VSS|`GND`||
|5|PD0|-|Not connected|
|6|VDD|`+3V3`||
|7|PC0|`DATA`|USART1 TX (Remap3), half-duplex bus|
|8|PC1|-|Not connected|
|9|PC2|-|Not connected|
|10|PC3|`DRV_EN`|DRV8837 nSLEEP, GPIO|
|11|PC4|`VSNA`|ADC A2, terminal A sense|
|12|PC5|`IN1`|TIM1 CH2 (Remap8), DRV8837 IN1|
|13|PC6|`IN2`|TIM1 CH3 (Remap8), DRV8837 IN2|
|14|PC7|-|Not connected|
|15|PD1|`SWDIO`|Debug pads, and onto `DATA` when JP1 is bridged|
|16|PD2|`VSNB`|ADC A3, terminal B sense|
|17|PD3|`OPA_P`|Op-amp + input (OPP2)|
|18|PD4|`OPA_OUT`|Op-amp output, ADC A7|
|19|PD5|`VPOS1`|ADC A5, position|
|20|PD6|`VNTC`|ADC A6, NTC|
|EP|VSS|`GND`||

On this board `IN1` / `IN2` are on TIM1 CH2 / CH3. That is the reverse of the dev board ([osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006)), so firmware written for the dev board has to swap the two motor channels. The analog inputs do not follow the dev board either. The supply is on `A0`, terminal A on `A2`, terminal B on `A3`, position on `A5` and the NTC on `A6`. `DRV_EN` is on PC3. The pins were picked for the layout. `IN2`, `IN1` and `DRV_EN` leave the MCU on the side that faces the driver. The op-amp + input and terminal B are on the bottom edge next to their parts, and the NTC is on the corner pin nearest TH1. The op-amp - input can only be PA1 or PD0, and both are on the right edge. It uses PA1, which is nearer the network.

The op-amp inputs are PD3 (OPP2) and PA1 (OPN0). The dev board uses PD7 (OPP1) and PD0 (OPN1). PD7 is the reset pin until a one-time `RST_MODE` write. For the first flash, the dev board needs a jumper to keep the amplifier network off PD7. On PD3 this board needs neither. The dev board's amplifier runs on PD7 and PD0, so its timing and offset figures were measured on other pins.

## Connectors

Every connector is a set of solder pads. There are no through-hole parts. Every connector pad has a short silkscreen label next to it, so the wires can go on without this file. J1 and J2 are labeled on both sides.

|Silk|Meaning|
|---|---|
|`G`|`GND`|
|`V`|`VSYS`|
|`D`|`DATA` (J1)|
|`SW`|`SWDIO` (J4)|
|`R`|`RST` (J4)|
|`+`|`+3V3` (J3)|
|`P`|`POS1` (J3)|
|`A` / `B`|`MOT_A` / `MOT_B` (J2)|
|`SWD`|JP1, the jumper that puts `SWDIO` on `DATA`|

### Servo cable - J1 (3 plated through-hole pads, 2.0 mm pitch, right edge)

The pads are plated through. Thus the cable can be soldered from either side, and a second servo can be chained off the back.

|Pin|Net|Notes|
|---|---|---|
|1|`GND`||
|2|`VSYS`|2S Li-ion, up to 8.4 V|
|3|`DATA`|Half-duplex UART, osc-native protocol|

### Motor - J2 (2 plated through-hole pads, 2.0 mm pitch, left edge)

Both pads are on the left edge, at the position of the SG90 motor tabs.

|Pin|Net|
|---|---|
|1|`MOT_A`|
|2|`MOT_B`|

### Position sensor - J3 (3 wire pads, 1.55 mm pitch, back, under the MCU)

|Pin|Net|Notes|
|---|---|---|
|1|`+3V3`|Pot top rail / sensor supply|
|2|`GND`||
|3|`POS1`|Wiper|

The wiper goes through a 4K7 + 100 nF RC filter (R13 / C9, fc about 340 Hz).

### Debug - J4 (4 pogo pads, 1.27 mm pitch, back)

|Pin|Net|Notes|
|---|---|---|
|1|`VSYS`|Powers the board from the probe, through the LDO|
|2|`GND`||
|3|`SWDIO`|PD1|
|4|`RST`|PD7 / NRST, so the probe can hold the chip in reset|

### Flashing through the cable - JP1 (open solder jumper, front)

When JP1 is bridged, it joins `SWDIO` to `DATA` on the MCU side of R11. JP1 is open when the board ships.

- **To flash through the servo cable** - bridge JP1. Wire a WCH-LinkE to the cable (SWDIO to `DATA`, GND to `GND`, 5 V to `VSYS`, which is enough for the LDO). Flash the board, then clear the bridge.
- **Before the board goes on a bus** - JP1 must be open. The debug interface stays live on PD1. With JP1 bridged, every bus packet would reach the debug interface as if a probe sent it.

## Design targets

These are the targets the board was laid out around. None are measured.

- **Ground split** - `PGND` (driver and motor current) and `GND` meet only at R2. The driver supply caps (C4 - C6) return to `GND`, so the motor loop has to cross the shunt.
- **Current sense** - the shunt taps are kelvin net ties (NT1 / NT2) on the shunt pads, straight into the gain resistors. The front ground pour is kept off the op-amp network, with solid ground on In1 underneath.
- **Voltage sensing** - 6K8 / 1K5 dividers (ratio 0.181) on `VSNS`, `VSNA` and `VSNB`, each with a 100 pF C0G filter. 8.4 V reads 1.52 V at the ADC. The dividers, the filter caps and the `VB` network use the dev board's Rev. 3A values on purpose. Firmware samples the taps inside a short PWM window, and its timing is measured on the dev board. Thus the taps here have to settle the same way, with 1229 Ohm into 100 pF, or 123 ns. The bottoms of the terminal dividers return to `VB` (R15 470 / R16 100, 0.58 V) and not to GND, so a terminal that swings below ground still reads. The 6K8 (C25917) is a JLCPCB preferred part, not a basic one. Economic assembly charges no loading fee for it.
- **Precision parts** - only the shunt is picked with care. It is an 0805 metal alloy part (Yageo PE0805FRF470R1L, 1 %, 100 ppm, 0.5 W). An MG90 stall puts about 0.29 W in it. Every other resistor is a 1 % 100 ppm 0402 part from the JLCPCB basic library, or the preferred part for the 6K8. Firmware measures the current zero and `VB` at boot, and motor identification absorbs the fixed gain error of each board. The terminal filter caps are C0G.
- **Motor path** - the motor outputs are short pours on the front, from the driver straight to J2 on the left edge. They stay clear of the op-amp network along the bottom edge, with solid ground on In1 under both.
- **Supply path** - `VSYS` runs from J1 to the driver as a pour on In2, next to the `+3V3` plane.

## Reference designators

References run in one sequence per prefix (R1 - R22, C1 - C15 and so on). They follow the schematic block by block, left to right along each row and then down to the next row. Inside a block they run top to bottom down each column, then on to the column to its right. The order of the blocks is power, motor driver, shunt, op-amp network, MCU, bus, position, NTC, VB reference, terminal and supply sense, and connectors. The references do not match the dev board's references.

## Mechanical fit

The board is designed to fit in a standard SG90 / MG90 case:

- Motor tabs solder to J2.
- The pot or sensor wires solder to J3.
- The servo cable solders to J1.
- J4 is on the back and JP1 is on the front. In order to reflash the board in the case, one of them has to be reachable. Otherwise the board has to come out of the case.

The pad positions are not yet confirmed against a physical case.
