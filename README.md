# OSC SG90 V006

[![License: CERN-OHL-P-2.0](https://img.shields.io/badge/license-CERN--OHL--P--2.0-blue)](LICENSE-HARDWARE)

A KiCad swap board that replaces the controller PCB inside an SG90 or MG90 hobby servo and turns it into an [OpenServoCore](https://github.com/OpenServoCore) smart servo.

A stock hobby servo takes a PWM pulse and reports nothing back. This 13 x 10 mm board fits in the servo case in place of the factory PCB. It keeps the servo's motor and potentiometer, and adds a CH32V006 RISC-V microcontroller, an H-bridge and a sense chain. The signal wire of the servo cable becomes a half-duplex serial bus. Over this bus the servo takes commands from a host, through a bus controller such as the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) USB adapter. It reports its position, motor current, voltages and temperature back to the host in the [OSC protocol](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md). This repository holds the board's KiCad project. The board's firmware images are built and released from [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware), from the board config `boards/osc-sg90-v006/1A.toml`. [hardware/CHANGELOG.md](hardware/CHANGELOG.md) gives the state of each revision.

![Front](hardware/docs/front.webp)

![Back](hardware/docs/back.webp)

KiCad renders of Rev. 1A, front and back.

## Highlights

- 13 x 10 mm, with every part on the front, so JLCPCB assembles it in one pass.
- CH32V006 (RISC-V, 48 MHz) and a DRV8837 H-bridge, 1.8 A peak.
- Motor current in both directions at about 1 mA resolution. Also both motor terminal voltages, the supply and an onboard NTC.
- Runs on 2S Li-ion (up to 8.4 V) over the three-wire servo cable. The cable chains from servo to servo.
- One position channel only. A second channel, a motor encoder or an external NTC needs the [OSC Dev V006](https://github.com/OpenServoCore/osc-dev-v006) dev board.

## Getting started

1. Open `hardware/osc-sg90-v006.kicad_pro` in KiCad 10.
2. Generate the BOM and placement files with the kicad-jlcpcb-tools plugin.
3. Order from JLCPCB with Economic assembly, 4 layers, 1.6 mm, HASL and single boards (no V-cut panel). [docs/fabrication.md](docs/fabrication.md) has the full settings, one placement check to do after the upload, the quotes and two cheaper ways to order with hand soldering.
4. Flash the board with [wlink](https://github.com/ch32-rs/wlink) and a WCH-LinkE on the four pogo pads J4 on the back (`VSYS` / `GND` / `SWDIO` / `RST`). The probe powers the board through `VSYS`. The images are in the board's zip of an [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) release, `osc-sg90-v006-1A-firmware-<version>.zip`. The bootloader goes into system flash (`wlink flash --address 0x1FFF0000 boot.bin`), the app to `0x08000000` (`wlink flash --address 0x08000000 app.bin`).
5. Open the servo.
6. Unsolder the factory PCB.
7. Fit this board in its place. Solder the motor tabs to J2, the pot wires to J3 and the servo cable to J1.

## Using the board

**Power.** The servo cable carries a 2S Li-ion supply, up to 8.4 V. The board has no bulk capacitor. It has only about 10 uF of ceramic capacitance. Thus hot-plugging into a stiff 2S supply is a risk until a first board has been checked with a scope.

**Flashing through the cable.** When the solder jumper JP1 is bridged, it puts `SWDIO` on the cable's `DATA` wire. A WCH-LinkE can then flash a servo that is already in its case (SWDIO to `DATA`, GND to `GND`, 5 V to `VSYS`). JP1 must be open again before the servo goes on a bus. With JP1 bridged, every bus packet reaches the debug interface as if a probe sent it.

**The bus.** `DATA` is a single-wire half-duplex UART on `PC0`, with no buffer, a 22 Ohm series resistor and an ESD clamp. The bus pull-up is at the bus controller's end, for example in the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) USB adapter. The bus speaks the OSC protocol. The [osc-protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md) describes it.

**Calibration per board.** The 3.3 V regulator is picked for size and is +/-2 %. It is also the ADC reference, so `+3V3` should be measured on each board. The current-sense network uses 1 % parts. Thus the zero-current output differs by up to about +/-0.25 V from board to board, and firmware has to measure it at boot. The sense range is about -1.32 A to +2.56 A, which is enough for an MG90 stall.

**Pins differ from the dev board.** The motor PWM channels, the ADC inputs and the op-amp inputs are on other pins than on the OSC Dev V006, and the board has no STAT lamp. Its board config in osc-servo-firmware states this board's pin map, so its images are built for it. [docs/board-reference.md](docs/board-reference.md#mcu-pinout) has the pinout.

## Further reading

- [docs/board-reference.md](docs/board-reference.md) - parts, MCU pinout, connectors, design targets, reference designators and the fit in the case.
- [docs/fabrication.md](docs/fabrication.md) - board options, assembly files and three ways to order, with JLCPCB quotes.
- [hardware/CHANGELOG.md](hardware/CHANGELOG.md) - the board revisions and their state.
- [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) - the board config, the firmware build and the firmware releases.
- [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) - the development board with the same sense chain.
- [osc-protocol](https://github.com/OpenServoCore/osc-protocol) - the bus protocol.
- [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) - the USB adapter for the bus.

## Contributing

The board is edited in KiCad 10. Parts that are not in the KiCad standard libraries go into the board library, as described below.

### Adding a part

The KiCad project is `hardware/osc-sg90-v006.kicad_pro`. Its parts that are not in the KiCad standard libraries are in the board library under `hardware/lib/`. Symbols are in `osc-sg90-v006.kicad_sym`, footprints in `osc-sg90-v006.pretty/` and 3D models in `osc-sg90-v006.3dshapes/`. The project's `sym-lib-table` and `fp-lib-table` load the library under the nickname `osc-sg90-v006`.

To import a part from LCSC with [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py), run this in `hardware/`:

```bash
easyeda2kicad --full --lcsc_id <LCSC_ID> --output lib/osc-sg90-v006 --overwrite --project-relative
```

Then check the new part:

- The symbol's `Footprint` property reads `osc-sg90-v006:<FOOTPRINT_NAME>`.
- The footprint's 3D model path reads `${KIPRJMOD}/lib/osc-sg90-v006.3dshapes/<MODEL_NAME>.wrl`. If easyeda2kicad wrote another form, correct the path by hand.
- The symbol has an `LCSC` property with the part number. easyeda2kicad writes it as `LCSC Part`, so rename it.
- Every pin has a type. Supply and ground pins are power_in, signal pins are input or output, and connector pins are passive. No pin is `unspecified`.
- The 3D model shows correctly in the KiCad 3D viewer.

### Releases

A `rev-<revision>` tag, such as `rev-1A`, releases the fabrication outputs of that revision. The release workflow checks the board with ERC and DRC and builds the Gerbers, the drill files, the BOM, the placement file and the schematic PDF with kicad-cli. The tag's revision must have a section in [hardware/CHANGELOG.md](hardware/CHANGELOG.md).

## License

The hardware design files in `hardware/` (schematic, layout and the board library) are licensed under [CERN-OHL-P v2.0](LICENSE-HARDWARE).
