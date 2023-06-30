Welcome to the HD6303EVB wiki!

## General
The HD6303Y Evaluation board is a small, but substantial and expandable HD6303 system. Here is a photo of the completed board:

![board image](https://github.com/KenWillmott/HD6303EVB/blob/main/HDEVB-SN002.jpg)

This project is very new. In the interests of launching it quickly, the updates to this site will be ongoing and without version control and so forth. When there is sufficient information online, I will begin making more organized.

If you are interested in building it, or something like it, you can download the Hitachi 6301/3 handbook:
[hd6301-3_handbook](https://www.jaapsch.net/psion/pdffiles/hd6301-3_handbook.pdf)
Disclaimer - I can not vouch for the security of any site. However it appears safe.

## Monitor Program
Source code and a binary image are provided for the monitor program, Kbug. It is a superset of Motorola's Minibug, so the G, M, L, and P commands work as explained in the Motorola documentation for Mikbug/Minibug. Two new commands were added, W and X. W (write) is provided in order to safely write control registers that might be disturbed by reading first, such as those that contain self clearing flag bits. X command calls the code at $B800 as a subroutine, allowing the called program to return to the monitor, with an RTS instruction.

At start up, the monitor runs on the serial port, at 115200 baud, 8 data bits, no parity, 1 stop bit. The most recent firmware is case insensitive to input, and prints upper case.

When you run Kbug at boot, you can download S records with the L command. But it is less obvious how to run them. You can modify the program counter like this:
``P 01 FE AF FE 01 FE BF 01 01``
``M 0106 FE 80``
``M 0107 BF 00``
``P 01 FE AF FE 01 80 00 01 01``

followed by the G command, in this case run a loaded program in NVRAM that starts at $8000. This is possible because the way the G command works, is a fixed memory area in low RAM is allocated as a simulation of the stack contents that would occur after an interrupt call. Thus executing an RTI instruction begins a new execution using all the registers that are stored in the RAM locations. That is made possible by maintaining the stack pointer register SP pointing at the allocated RAM locations.

For simple convenience during initial development, it was easier to assign an arbitrary address to respond to an added X command and just assemble all test programs to begin execution at that common address without concern about the initial register contents. 

## Core Functions

The firmware includes some simple utility functions, and is expected to gain more features in future. At the moment there are the following features:

* Kbug monitor program
* non-destructive memory test
* CPU vector jump table initialization

Planned expansion of the functions will include:

* interrupt driven serial I/O
* 6850/6350 ACIA support
* the 16/32 bit math routines published in the Hitachi user guide
* a generic millisecond timing function like the Arduino millis() function
* hardware configuration in EEPROM
* firmware update from serial port

## Memory Map
Memory is a little bit complex on the 6303Y, and the circuit adds a few features. The overall memory map is a result of the design goal of trying to limit the number of "glue" logic IC's, and still provide as many options as possible.

* 0000-0027 MCU internal control registers
* 0028-003F volatile SRAM U4 24 bytes
* 0040-013F MCU internal RAM
* 0140-7FFF volatile SRAM U4 32k
* 8000-BFFF NVRAM bank 0/1 U3 16k
* C000-CFFF not assigned 4K
* D000-D7FF main bus select 2K
* D800-DFFF I/O bus select 2K
* E000-FFFF EEPROM 8K

The processor overlays the internal registers and RAM on the external memory space, therefore the 32k RAM U4 shows as two segments but many users will just ignore the lower segment of only 24 bytes.

The NVRAM U3 occupies a 16k segment contiguous with U4, so there exists almost 48k of contiguous RAM between $0140 and $BFFF. It's a 32k IC, so one half of it is selected and chosen by the bank select jumper on board. It could be wired to be software selectable with additional circuitry, but there was no room in this design for that. I noticed that some software can become "stuck" on bad code in NVRAM, which can only be fixed by removing the battery. To make an NVRAM clear operation easier, I provided a battery power jumper. When removed, no power is applied to the SRAM in a power down state.

The unassigned memory space from $C000-$CFFF can be used by any bus device without any bus contention. Any device on the external bus can decode this space, and just use it to communicate with the CPU.

Following that, are the two memory areas determined by the partially decoded bus selects BSEL* and IOSEL*. The purpose of these, is to simplify the decode circuitry on expansion boards that may be plugged into the main bus or IO bus. These two selects are also logically combined with the CPU E timing signal, optionally simplifying the expansion board decoding, for devices that use "Motorola style" bus interface. Thus, on this board, two such expansion boards can each occupy one of the two bus interface connectors that are provided. The bus design and usage will be explained further down.

The boot EEPROM is located in high memory to accommodate the hardware vector table. Boot code is installed just below the table, and it is expected that any additional firmware be installed below that, in the lower part of the EEPROM memory map. With the write protect jumper in the "1" position, the EEPROM functions as ROM only, but can be written in place by software if the jumper is changed to "0".

Note that there are three possible bus interfacing methods when attaching new bus devices:
1. Use BSEL* or IOSEL* provided on the bus connector that you are using. This will locate the device at the base address of the bus select, and address lines can further decode the device as required.
2. Use the unassigned space. The device decodes some address range inside the unassigned space, and just uses it.
3. Decodes any address range in memory, and pulls the common collector bus signal DIS* low. This will disable and over-ride any devices in the upper 32k address space from $8000 to $FFFF. In other words, its memory footprint will simply replace whatever is otherwise normally addressed in that space. This feature does not function in the lower half of CPU memory.

## M8 Expansion Bus

This is a new bus specification. "M" really stands for Motorola and "8" represents the databus width.

First and most important, the bus was really designed for MC6809. But I found that it is mostly compatible, so I changed the 6303 design only and not the 6809 bus definition or operation. Any peripheral card that works with this system could also work with a 6809 system and I'd like to pursue that. Having said that, it is probably also possible to use the bus with a 6502 processor for example.

The bus signals and auxiliary signals are available on double in line pin headers. The 40 pin bus is designed so that a 20 pin subset, which also exactly bisects the 40 pin connector, is sufficient to access I/O devices with as many as 32 register addresses. In the case of using the full 40 pin connector, a select line is still available for a peripheral, which however needs the full address bus. For example, a DMA controller.

The bus accommodates a range of interface techniques, since it provides complete 6809 compatible bus signals and also fully decoded select and timing signals. This allows a certain number of peripheral boards to share the same main board select logic circuits, reducing the overall system parts count by concentrating most of them on the main board. In that case, most of the select logic can be shared by the peripherals.

### Pin layout:

![pin diagram](https://github.com/KenWillmott/HD6303EVB/blob/main/expansion-pinout-final.jpg)

This Evaluation Board provides both a 20 and a 40 pin interface for experimental purposes. As mentioned, each has a unique select address. There are several aspects to the bus design implementation philosophy

- a 20 pin peripheral can plug into a 40 pin bus socket
- the main board can provide unique select lines to each board, or multiple connectors can share a single select, with address decoding on the peripheral boards configured to not conflict. There could be a combination of those, such that there were for example, two full 40 pin interfaces, and four peripheral slots, however with only two connector selects.
- include as many 68xx bus signal protocols as possible
- allow different available bus arbitration protocols for memory and peripherals
- no use of programmable logic, e.g. PLA's, only a minimal set of 74HC series logic IC's

In this way, different main boards could utilize whichever connectors were needed, and use the addressing as required by the peripheral boards. If a peripheral board shares a select line with another board, it must coordinate addresses in order to avoid a bus conflict. For that reason, it is most convenient when the main board provides the individual connector select line. This board provides two.

The processor can not drive an unlimited number of device loads. The two ports on the Evaluation Board are not buffered, and so peripheral boards must not present a significant load to the board. It is desirable for the CPU board to buffer the signals prior to the bus connector. Any board with more devices or connectors than this one, probably should include bus buffer IC's.