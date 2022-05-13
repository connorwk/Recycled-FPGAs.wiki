These are G-Sync modules out of many Dell/Alienware/etc G-Sync monitors.

[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/small_gsync/overall.jpg|alt=overall|width=400px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/small_gsync/top.jpg|alt=top|width=400px]]
[[https://github.com/connorwk/Recycled-FPGAs/blob/main/photos/small_gsync/bottom.jpg|alt=bottom|width=400px]]


Features:
* Arria V 5AGXMA3D4F31I3N
  * 9x 6-Gbps Transceivers, 1 PCIe and 2 mem ctrls, 156K LEs, 896 pins, Industrial (TJ = -40° C to 100° C), Fastest Fabric Speed grade!
  * https://www.intel.com/content/www/us/en/docs/programmable/683440/current/arria-v-device-overview.html
  * Config Flash: MT25QL128ABA1ESE-0SIT
  * Clocks:
    * Y501: Si511 135Mhz LVDS Oscillator (P/N: 511FBA135M000BAG)
* 3x MT41K128M16JT-107G:K
  * 16 Meg x 16 x 8 banks 1866 1866 MT/s
  * https://www.micron.com/-/media/client/global/documents/products/data-sheet/dram/ddr3/2gb_1_35v_ddr3l.pdf
* MSP430G2553
  * TODO: Figure out use!
* Connectors:
  * DDR3 SODIMM Connector: 5V input, 25x 2.5V GPIO, 2 open-collector GPIO?, 3 MSP430 GPIO?, 49 LVDS pairs (mostly TX, some CLKin/CLKout)
  * J501: 4 FPGA GPIO (3 have pulldowns), Unpopulated FPC on bottom of board
  * J502: MSP430/Power Stuff, Upper pin-header
  * J503: FPGA JTAG, Lower pin-header
  * "J1": 8 FPGA GPIO, Above S1 on top of board. On dev boards a header & switch are populated. Later boards just have TPs on the bottom.

Known Part Numbers:
* 900-12324-0020-000
* 699-12324-0020-601
* 180-12324-1002-A05

Other resources:
https://gist.github.com/captain-amygdala/5ee4d2b23ffac8f2b583b99698a03b0a