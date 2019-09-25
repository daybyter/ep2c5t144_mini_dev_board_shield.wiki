# Features

The PCB shall contain following features:

## VGA and audio

* 12-bit color VGA (4 bits per color channel). That's Amiga level (4096 colors) and more colors can be achieved via dithering in the VGA output stage.
* analog stereo output on 3.5 mm stereo jack, line level

In total, this is **16 GPIO pins** (12 for color, 2 for vsync/hsync, 2 for stereo audio).

**Proposal**: VGA and audio signals should be buffered via [74VHC245](https://assets.nexperia.com/documents/data-sheet/74VHC_VHCT245.pdf) octal bus transceivers. These provide some protection for the FPGA output pins to avoid over-
voltage or over-load situations in case something goes wrong on the receiving end.

## 512 KByte of SRAM

256kx16 SRAM such as [ISSI IS61WV25616BLL-10TLI](http://www.issi.com/WW/pdf/61-64WV25616EDBLL.pdf)

SRAM is chosen due to its favorable properties regarding ease of interfacing and timing.

For this **39 GPIO pins** are needed:
 * 18 pins for address
 * 16 pins for data (bidirectional)
 * 5 pins for control signals (~ce, ~oe, ~we, ~lb, ~ub)

(~ce can be tied to GND if we need to save a pin - but then the SRAM cannot utilize its low-power mode)

## Keyboard connector

