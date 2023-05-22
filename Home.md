Welcome to the HD6303EVB wiki!

The HD6303Y Evaluation board is a small, but substantial and expandable HD6303 system. Here is a photo of the completed board:

![board image](https://github.com/KenWillmott/HD6303EVB/blob/main/HDEVB-SN002.jpg)

This project is very new. If you are interested in building it, or something like it, you can download the Hitachi 6301/3 handbook:

[hd6301-3_handbook](https://www.jaapsch.net/psion/pdffiles/hd6301-3_handbook.pdf)

Disclaimer - I can not vouch for the security of any site. However it appears safe.

Source code and a binary image are provided for the monitor program, Kbug. It is a superset of Motorola's Minibug, so the G, M, L, and P commands work as explained in the Motorola documentation for Mikbug/Minibug. Two new commands were added, W and X. W (write) is provided in order to safely write control registers that might be disturbed by reading first, such as those that contain self clearing flag bits. X command calls the code at $8000 as a subroutine, allowing the called program to return to the monitor, with an RTS instruction.

At start up, the monitor runs on the serial port, at 115200 baud, 8 data bits, no parity, 1 stop bit.

When you run minibug at boot, you can download S records with the L command. But it is less obvious how to run them. You can modify the program counter like this:
``P 01 FE AF FE 01 FE BF 01 01``
``M 0106 FE 80``
``M 0107 BF 00``
``P 01 FE AF FE 01 80 00 01 01``

followed by the G command, in this case run a loaded program in NVRAM that starts at $8000.

Memory is a little bit complex on the 6303Y, and the circuit adds a few features. The overall memory map is a result of the design goal of trying to limit the number of "glue" logic IC's, and still provide as many options as possible.

Here is the memory map:

* 0000-0027 internal control registers
* 0028-003F volatile SRAM U4 24 bytes
* 0040-013F internal RAM
* 0140-7FFF volatile SRAM U4 32k
* 8000-BFFF NVRAM bank 0/1 U3 16k
* C000-CFFF not assigned 4K
* D000-D7FF main bus select 2K
* D800-DFFF I/O bus select 2K
* E000-FFFF EEPROM 8K

The boot EEPROM is located in high memory to accommodate the hardware vector table. Boot code is installed just below the table, and it is expected that any additional firmware be installed below that, in the lower part of the EEPROM memory map. With the write protect jumper in the "1" position, the EEPROM functions as ROM only, but can be written in place by software if the jumper is changed to "0".


