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

Currently a PS/2 connector for keyboards is planned. The exact schematics are currently undecided, as some PS/2-keyboards expect 5 V, while the FPGA is can only safely handle voltages up to 3.3 V.

**Proposal**: Don't put a PS/2-connector directly on the board. Instead, let's have a pin connector with GND, 3.3 V, 5 V, CLK and DATA that can receive a daughter-board. This gives us flexibility to try out different approaches to interfacing with keyboards.

For the keyboard connector, **2 GPIO pins** are needed.

## SD card socket

SD cards can be interfaced to via SPI interface.

This needs **4 GPIO pins** (CLK, CS, MISO, MOSI).

Note that full-sized SD cards and microSD card have slightly different pin layouts. Weak pullups to data lines are sometimes recommended.

**Proposal**: Just utilize a cheap Arduino microSD adapter from eBay to avoid problems with sourcing microSD-sockets that can be soldered by hand?

## UART connector

Having a UART connector is useful for, e.g., console output on another computer or loading arbitrary data into RAM via bootloader. UARTs offer a cheap and easy-to-program-for way to communicate.

This needs **3 GPIO pins** (RX, TX, some reset line to be operated, e.g., by RTS signal to enter bootloader)

## SPI EEPROM and SPI-bus connector

SPI EEPROMs such as [Winbond W25Q32](https://www.winbond.com/resource-files/w25q32jv%20dtr%20revf%2002242017.pdf ) offer a cheap way to store very useful amounts of data, for instance, firmware (the W25Q32 stores 4 Megabytes and costs less than a buck).

The SPI-bus can also be shared with other devices by employing a chip-select per device.


**Proposal**: Include a SPI-EEPROM to be able to store firmware. Additionally, have a pin connector with SPI-signals and additional chip-selects:

* SPI signals: CLK, MISO, MOSI
* one chip select for SPI-EEPROM
* two chip selects for pin connector

The proposal needs **6 GPIO pins**
