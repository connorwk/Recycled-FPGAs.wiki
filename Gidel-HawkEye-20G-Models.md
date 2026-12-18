Gidel makes many FPGA boards which have occasionally popped up on eBay cheap considering the hardware!
Gidel seems to supply software to generate hdl and appears to not document actual board pinouts beyond some boards having a "pinout" in the sense of the names available in that software, but not the actual FPGA pin names.

Commonly known by: HawkEye-20G-16, HawkEye-20G-48
There are a few models, -16 (160k LE), -48 (480k LE), with and without the 20G (we specify it here to differentiate between this and the 40G model).

[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/front.jpg|alt=front|width=600px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/back.jpg|alt=back|width=600px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/front_bare.jpg|alt=front_bare|width=600px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/back_bare.jpg|alt=back_bare|width=600px]]

## Pinout status

**Full pin table: [pinouts/gidel_hawkeye_20/pins.csv](https://github.com/connorwk/Recycled-FPGAs/blob/main/pinouts/gidel_hawkeye_20/pins.csv)** (305 nets, with sources and a status for each pin).

No schematic or project files from Gidel are public. The table comes from three public projects that agree with each other:
* [AEW2015/Arria10-HawkEye-20G-48](https://github.com/AEW2015/Arria10-HawkEye-20G-48): full net list for the HawkEye-20G-480, PCB rev 5B23, using Gidel's own shell net names, plus designs tested on hardware (SFP+, DDR4, PCIe, Si5338).
* [pavelfpl/gidel_hawkeye_pcie_design](https://github.com/pavelfpl/gidel_hawkeye_pcie_design): working PCIe design, pins found by experiment.
* [debugordie/kyokko](https://github.com/debugordie/kyokko): HawkEye-40G (4x SFP+). Its clock, reset and middle two SFP+ lanes match the 20G, so the 20G looks like the same PCB with the outer two cages left off.

What the status column means:
* **tested**: used in a design that ran successfully on real hardware (225 pins).
* **two-sources**: two independent projects agree, but nothing exercised it (5 pins, the LEDs).
* **shell-only**: only in Gidel's shell net list, not exercised (75 pins).

### Figured out
| Feature | Pins | Status |
| --- | --- | --- |
| 125 MHz board clock (U40) | AA16 | tested |
| Si5338 (U7) I2C, address 0x71 | SCL H20, SDA H21 | tested |
| Si5338 CLK1 to transceiver refclk (Gck0) | W24 / W23 | tested, measured 156.25 MHz |
| Si5338 CLK3 to SO-DIMM memory refclk | L3 | tested |
| Onboard DDR4 refclk | FPGA PLL out on E15, looped on the PCB back into D15 | tested |
| PCIe refclk | R24 / R23 (HCSL) | tested |
| PCIe x8 lanes | RX V26, T26, P26, M26, K26, H26, F26, D26. TX W28, U28, R28, N28, L28, J28, G28, E28 | tested, Gen3 x8 |
| PCIe PERST | AB11 | tested |
| SFP+ J17 (Gidel "b") | RX AD26, TX AE28, plus MOD_ABS, TX_FAULT, TX_DISABLE, RX_LOS | tested at 10G |
| SFP+ J18 (Gidel "c") | RX AB26, TX AC28, plus control pins | tested at 10G |
| DDR4 onboard, 2x MT40A256M16 (1 GiB, x32) | Banks 2J/2K | tested, full span |
| DDR4 SO-DIMM (x64 tested; table has x72 with ECC) | Banks 3A to 3D | tested, full span with a 4 GiB single-rank DIMM |
| LEDs | Green H23, E20. Red H22, D20. Status F17 | two-sources |

### Not figured out yet
* **Header pin numbers.** The table has 29 header-related nets (bank 2L, 3.0 V LVTTL) but nothing says which J4, J13 or J14 pin each one reaches. The net names suggest:
  * J4 (EXT IO1): `J4_rs422_in[1:4]`, `J4_opt_in[1]`, so RS-422 receivers and an opto-isolated input, not raw FPGA pins.
  * J13 (EXT IO2): `J13_rs422_in[5:8]`, `J13_opt_in[2:4]`, `J13_hv_drv_o[1:2]`, so RS-422 receivers, opto inputs and two high-voltage outputs.
  * J14 (IO): probably `ext_io[0:11]`, plus `ext_clk`, `lvttl_io`, `lvds`. Unverified.
* **Board-ID straps (R11 to R94).** Gidel's shell has eleven 1.2 V inputs `g_reservedi[0:10]` in bank 2K. These may be the strap resistors. Unverified.
* **Other Gidel "reserved" pins.** `g_reserved[0,1,2,5,7]` purpose unknown. [1:2] sit on a PLL clock output pair (C23/C22) and may feed a Si5338 input.
* **Si5338 CLK0 and CLK2.** CLK0 reached U24 (alternate transceiver refclk) in one sweep. CLK2's destination is unknown.
* **Board I2C on K23/J23** (`scl`/`sda`): probably the SO-DIMM SPD. Unverified.
* **SO-DIMM ECC byte and second rank** (`dq_b[64:71]`, `cs_b[1]` and similar): in the shell net list, but not tested.
* **SFP+ I2C and rate-select pins**: in the shell net list, but not tested.
* **-16 variant**: same F29 package, so the pins very likely carry over. No one has tested one.
* **PCB revision**: the main source is PCB rev 5B23. Check other boards against that before trusting every pin.

### Thanks
Thanks to [AEW2015](https://github.com/AEW2015), [pavelfpl](https://github.com/pavelfpl), Yasunori Osana ([debugordie](https://github.com/debugordie), University of the Ryukyus) and [COMPAS-Lab](https://github.com/COMPAS-Lab) for publishing the work this pin map is built on. The [pin map README](https://github.com/connorwk/Recycled-FPGAs/blob/main/pinouts/gidel_hawkeye_20/README.md) says what each one contributed.

Cheapest next step for the open items: a small design that reads `g_reservedi` over JTAG, and toggles the header nets one at a time while metering the header pins. No probing under the DDR4 needed.

## Features
* Arria 10 10AX0xxE4F29E3SG
  * xx is the sub model as mentioned above
  * NOTE: Different features and models may exist on other cards. Gidel has some base models they offer but they also do more custom orders.
  * Config Flash (U3 next to JTAG Connector): [MT25QU256ABA8E12-0AAT](https://www.micron.com/products/nor-flash/serial-nor-flash/part-catalog/mt25qu256aba8e12-0aat). Uses the dedicated configuration pins.
  * Clocks: (All appear to be [Abracon Ultra Miniature Pure Silicon™ Clock Oscillator](https://www.mouser.com/new/abracon/abraconoscillator/)
    * U5: 25Mhz into U7: Si5338 (IN3). Si5338 I2C on H20/H21. Outputs: CLK1 to W24, CLK3 to L3, CLK0 to U24 (one sweep), CLK2 unknown.
    * U40: 125Mhz 1.8V VDD Pin: AA16
    * U2: NO-POP Pin: TODO
    * PCIe ref clock in Pin: R24
  * 2x [MT40A256M16GE-083E:B](https://www.micron.com/products/dram/ddr4-sdram/part-catalog/mt40a256m16ge-083e-aut)
    * 256 Meg x 16 Up to DDR4-2400
    * Gidel mentions up to 2Gb, so possible to upgrade?
  * DDR4 SODIMM Socket
    * Up to 16GB
  * Connectors:
    * J1: Standard Altera Blaster JTAG
    * PCIe x8 Gen3
    * 2 SFP+ sockets (J17, J18)
    * 0.1" 16 pin connectors:
      * J4: EXT. IO1. Net names suggest RS-422 receivers and an opto input. Pin numbers TODO.
      * J13: EXT. IO2. Net names suggest RS-422 receivers, opto inputs and high-voltage drivers. Pin numbers TODO.
      * J14: IO. Probably the 3.0 V LVTTL `ext_io` nets. Pin numbers TODO.
    * J2: NO-POP Config Flash QSPI Access? TODO: Confirm this!
  * Other IO possibilities:
    * NO-POP:
      * Micro SD Card/BootSel/Other: SW1, JP1, U8, J3 (Micro SD Socket)
        * This is for the HPC available on Arria 10 GS variants. These should be populated on those models!
        * Unfortunately not otherwise available as GPIO.
      * U39: Possible other programming flash location?
    * R11...R94?
      * Partially populated with resistors pulling the lines to rails. Either these are used for something on the board already or they were possibly a way for Gidel to detect board options with readable programming resistors?? Possibly read through the `g_reservedi[0:10]` inputs (see above).
