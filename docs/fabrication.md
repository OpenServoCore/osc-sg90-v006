# Fabricating the OSC SG90 V006

This file covers how to order Rev. 1A from JLCPCB. It gives the board options, the assembly files and three ways to order.

## The board

- 4-layer, 1.6 mm, FR4 TG135, on JLCPCB's default stackup JLC04161H-7628. HASL finish. This is the cheapest 4-layer order, and it is the same order that the dev board (osc-dev-v006 Rev. 3A) uses.
- 0.1 mm tracks and clearance, 0.3 / 0.45 mm vias. That via is the smallest via at the standard price.
- Vias are tented, with no plugging and no epoxy fill. A via may be in a pad or right beside one. Solder mask cannot cover a via inside a pad, so that via stays an open hole and takes some solder at reflow.
- Copper stays 0.2 mm from the board edge, which is JLCPCB's minimum for a routed edge. Order single boards or a mouse-bite panel. A V-cut panel needs 0.4 mm, so it will not work.
- No fiducials and no tooling holes. JLCPCB panelizes a board this small itself.
- The design rules are in `hardware/osc-sg90-v006.kicad_dru`. They are the dev board's rules, apart from the differences listed at the top of that file.

## Assembly

- Every assembled part is on the front, so one Economic assembly order builds the whole board. Only the position sensor pads (J3) and the debug pads (J4) are on the back, and neither takes a part. Double-sided assembly would be Standard assembly. Standard assembly charges a feeder loading fee on every BOM line, basic parts included. For this board that comes to about $100 more per order.
- Five parts are JLCPCB extended parts and each one costs a loading fee: U1 PJ54M33DE (C22470321), U2 DRV8837DSGR (C39159), U3 CH32V006F8U7 (C55112440), R2 PE0805FRF470R1L (C2935234) and TH1 10K/3950 (C49247682). D1 and the 6K8 resistors also show as extended. They are preferred parts, so they cost nothing extra.
- The BOM and placement files come from the kicad-jlcpcb-tools plugin. J1 - J4, JP1, NT1 and NT2 are left out of both files. The "exclude from BOM" and "exclude from position files" flags leave them out, and these flags are set in the schematic. Update PCB from Schematic copies the flags onto the footprints. The plugin reads them from the board every time it starts. Thus a flag set only on the board is lost at the next update. If a part is in the placement file but not in the BOM, JLCPCB's upload warns that the part will not be assembled.
- U1 uses its own footprint, `PJSEMI_DFN1x1-4L_Tight`. The copper is the TI X2SON-4 land, turned so that pin 1 (VOUT) is at the bottom left at 0 degrees. The PJSEMI datasheet draws the part from the top in this way (its package drawing is a bottom view). JLCPCB's part model is drawn in the same way. Therefore U1 goes into the placement file at 0 degrees and needs no rotation correction in the plugin. On the stock X2SON footprint, JLCPCB's preview puts pin 1 on the wrong corner. After the upload, check that JLCPCB's pin 1 dot is on U1's bottom left corner, next to C3.

## Ordering options

There are three ways to order this board. The prices below are JLCPCB quotes for 5 boards, plus 10 boards for full assembly. Prices change, so they are a rough guide.

### 1. Full JLCPCB assembly - $41.61 for 5, $47.22 for 10

JLCPCB builds the whole board, and the board arrives ready to flash. This is the easiest way, and for most builders the best one.

|Item|5 boards|10 boards|
|---|---|---|
|PCB|$8.00|$8.00|
|Assembly setup fee|$8.24|$8.24|
|Stencil|$1.55|$1.55|
|Components (22 lines)|$6.33|$10.92|
|Extended components fee|$15.45|$15.45|
|SMT assembly|$1.13|$2.07|
|Nitrogen reflow|$0.91|$0.99|
|**Total**|**$41.61**|**$47.22**|
|Per board|$8.32|$4.72|

![JLCPCB quote with every part assembled, 5 boards](../hardware/docs/jlcpcb-quote-all-parts.webp)

![JLCPCB quote with every part assembled, 10 boards](../hardware/docs/jlcpcb-quote-all-parts-10.webp)

The extended components fee is the loading fee for the five extended parts (U1, U2, U3, R2 and TH1), about $3.09 each.

Most of the price is fixed fees. The PCB, the setup fee, the stencil and the extended part loading fees come to about $33 for any number of boards. Each board past the fifth adds only about $1.12, and almost all of that is parts. Thus 10 boards cost only $5.61 more than 5, and spare boards help at bring-up.

### 2. Partial JLCPCB assembly - $20.98

JLCPCB assembles every part except the five extended parts. These five are soldered by hand afterwards. Before the order, untick U1, U2, U3, R2 and TH1 in JLCPCB's parts list.

|Item|Price|
|---|---|
|PCB|$8.00|
|Assembly setup fee|$8.24|
|Stencil|$1.55|
|Components (17 lines)|$1.58|
|SMT assembly|$0.70|
|Nitrogen reflow|$0.91|
|**Total**|**$20.98**|

![JLCPCB parts list with the five extended parts left out](../hardware/docs/jlcpcb-bom-hand-solder-5.webp)

![JLCPCB quote with the five extended parts left out](../hardware/docs/jlcpcb-quote-hand-solder-5.webp)

This option makes sense only when the five parts are already on hand. Otherwise option 1 is better. The five parts cost about $4.75 from LCSC for 5 boards. With shipping added, the total is about the same as the loading fees that this option saves.

The five parts are not equally easy to solder by hand. R2 (0805) and TH1 (0402) are simple. U2 (WSON-8) and U3 (UQFN-20) have fine-pitch pads underneath and need solder paste and hot air. U1 is a 1 x 1 mm DFN at 0.625 mm pitch. It is the hardest of the five to place.

### 3. Board only - $8.00

Order the bare PCB and solder every part by hand. This is the minimal order, for a builder who has the parts or prefers to solder. The passives are 0402 apart from C6 (0603) and R2 (0805). U1, U2 and U3 need paste and hot air, so a stencil helps.
