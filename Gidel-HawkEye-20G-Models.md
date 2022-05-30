Gidel makes many FPGA boards which have occasionally popped up on eBay cheap considering the hardware!
Gidel seems to supply software to generate hdl and appears to not document actual board pinouts beyond some boards having a "pinout" in the sense of the names available in that software, but not the actual FPGA pin names.

Commonly known by: HawkEye-20G-16, HawkEye-20G-48
There are a few models, -16 (160k LE), -48 (480k LE), with and without the 20G (we specify it here to differentiate between this and the 40G model).

[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/front.jpg|alt=front|width=600px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/back.jpg|alt=back|width=600px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/front_bare.jpg|alt=front_bare|width=600px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/gidel_hawkeye_20/back_bare.jpg|alt=back_bare|width=600px]]

Features:
* Arria 10 10AX0xxE4F29E3SG
  * xx is the sub model as mentioned above
  * NOTE: Different features and models may exist on other cards. Gidel has some base models they offer but they also do more custom orders.
  * Config Flash (U3 next to JTAG Connector): [MT25QU256ABA8E12-0AAT](https://www.micron.com/products/nor-flash/serial-nor-flash/part-catalog/mt25qu256aba8e12-0aat)
  * Clocks: (All appear to be [Abracon Ultra Miniature Pure Silicon™ Clock Oscillator](https://www.mouser.com/new/abracon/abraconoscillator/)
    * U5: 25Mhz into U7: Si5338 Pin: TODO
    * U40: 125Mhz 1.8V VDD Pin: AA16
    * U2: NO-POP Pin: TODO
    * PCIe ref clock in Pin: TODO
  * 2x [MT40A256M16GE-083E:B](https://www.micron.com/products/dram/ddr4-sdram/part-catalog/mt40a256m16ge-083e-aut)
    * 256 Meg x 16 Up to DDR4-2400
    * Gidel mentions up to 2Gb, so possible to upgrade?
  * DDR4 SODIMM Socket
    * Up to 16GB
  * Connectors:
    * J1: Standard Altera Blaster JTAG
    * PCIe x8 Gen3
    * 2 SFP+ sockets
    * 0.1" 16 pin connectors:
      * J4: EXT. IO1 TODO: Logic levels and drivers.
      * J13: EXT. IO2 TODO: Logic levels and drivers.
      * J14: IO TODO: Logic levels and drivers.
    * J2: NO-POP Config Flash QSPI Access? TODO: Confirm this!
  * Other IO possibilities:
    * NO-POP:
      * Micro SD Card/BootSel/Other: SW1, JP1, U8, J3 (Micro SD Socket)
        * This is for the HPC available on Arria 10 GS variants. These should be populated on those models!
        * Unfortunately not otherwise available as GPIO.
      * U39: Possible other programming flash location?
    * R11...R94?
      * Partially populated with resistors pulling the lines to rails. Either these are used for something on the board already or they were possibly a way for Gidel to detect board options with readable programming resistors??