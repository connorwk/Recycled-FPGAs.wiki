The Alibaba Cloud AS02MC04 is a retired cloud SmartNIC with an AMD Kintex UltraScale+ XCKU3P, now cheap second hand. Alibaba published no schematic or manual, but the community has mapped the board thoroughly, and the XCKU3P is covered by Vivado's free edition.

Commonly known by: AS02MC04, AS02_MC04, "XiaoAli board", openFPGALoader `alibaba_u3p`, LiteX `alibaba_xcku3p`. One card was labelled R1291-F9003-02. No board revisions reported.

<!-- Add photos here once they're in photos/alibaba_as02mc04/ -->

## Board
* FPGA: XCKU3P-FFVB676 (DNA lookups report -1E; build for xcku3p-ffvb676-1-e). 162k LUTs, 360 BRAM36, 48 URAM, 1368 DSP, 16 GTY.
* PCIe Gen3 x8 edge (GTY quads 224/225, lane order reversed relative to Vivado's default).
* 2x SFP28 cages (GTY quad 227, 156.25 MHz refclk), tested at 10G and 25G.
* 100 MHz LVDS system clock, 32 MiB MT25QU256 QSPI flash, JTAG header, 9 LEDs, reset button, I2C EEPROMs.
* **No external DRAM.**

## Before you power it up
* **Back up the QSPI flash first.** The factory image can't be downloaded anywhere and there is no fallback image.
* Some PCs fail POST with the factory image; writing a simple image is reported to fix it.
* PCIe trains at x4 in most hosts, even in x8/x16 slots. Cause unknown.

## Pinout status

**Full pin table: [pinouts/alibaba_as02mc04/pins.csv](https://github.com/connorwk/Recycled-FPGAs/blob/main/pinouts/alibaba_as02mc04/pins.csv)** (78 signals, with sources and a status for each pin; README in the same folder).

The table is derived (MIT licence) from the cross-checked pin table in [yeoshuyi/AS02MC04-BSP](https://github.com/yeoshuyi/AS02MC04-BSP), which compares six community sources and keeps hardware logs.

### Figured out
* 71 pins agreed by at least three independent sources: clocks, all PCIe lanes, refclk and PERST#, both SFP28 lanes with status and I2C pins, LEDs, button, local I2C and PCIe SMBus.
* Tested on hardware by others: clock frequencies, GTY IBERT at 10.3125 and 25 Gb/s, 10G/25G Ethernet, PCIe DMA at Gen3 x4, SYSMON, flash backup and programming.
* Bank voltages: HD banks 86/87 are 3.3 V (LVCMOS33), HP bank 67 is 1.8 V.

### Not figured out
* J5 header GPIOs and the 1-Wire authenticator pin (7 pins, only in commented-out constraints).
* Why PCIe trains at x4.
* No schematic: power rails, EEPROM contents and the 1-Wire authenticator's use.

## Open-source toolchain
openFPGALoader programs it (JTAG and flash) and Yosys synthesizes for it. A public (CC0) bitstream database for the XCKU3P die appeared in September 2026 (Tim Ansell's Project U-Ray work), so open bitstream and place-and-route support looks feasible. Notes and plan: [future-projects/xcku3p_open_toolchain](https://github.com/connorwk/Recycled-FPGAs/blob/main/future-projects/xcku3p_open_toolchain/README.md).

## Thanks
Yeo Shu Yi (yeoshuyi), Alex Forencich (Taxi/Corundum), Tifer King (first reverse engineering), Chester Gillon, Derek Kozel, Si Chen (quake0day), jyohukuchan, HChai (OneB1ank), Cupiad, bit-otter-jp, Miqeo, BushyToaster88, P. Trujillo, fox_charon, Gwenhael Goavec-Merou (openFPGALoader) and Tim Ansell (Project U-Ray). Full source list with links in the [pinout README](https://github.com/connorwk/Recycled-FPGAs/blob/main/pinouts/alibaba_as02mc04/README.md).
