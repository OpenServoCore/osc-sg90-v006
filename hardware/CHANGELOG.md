# OSC SG90 V006 - Changelog

Hardware revisions of the OSC SG90 V006 (`osc-sg90-v006`) swap board. Newest first.

## Rev 1A

**Status:** Ordered from JLCPCB. No board has been built yet. Every figure in the README and under `docs/` is therefore a design target and no figure is a measurement. The pad positions are not yet checked against a physical servo case.

Rev 1A is the first revision. It puts a CH32V006F8U7 and a DRV8837 H-bridge on a 13 x 10 mm, 4-layer board, with every assembled part on the front. The sense chain follows the osc-dev-v006 dev board, with its own shunt (100 mOhm) and gain (8). The 3.3 V regulator is a 1 x 1 mm DFN (PJ54M33DE). The shunt is an 0805 alloy part. Most other passives are JLCPCB basic 0402 parts. The board silk reads `SG90 V006 Rev 1A`.
