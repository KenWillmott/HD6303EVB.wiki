Welcome to the HD6303EVB wiki!

The HD6303Y Evaluation board is a small, but substantial and expandable HD6303 system. Here is a photo of the completed board:

![board image](https://github.com/KenWillmott/HD6303EVB/blob/main/HDEVB-SN002.jpg)

This project is very new. If you are interested in building it, or something like it, you can download the Hitachi 6301/3 handbook:

[hd6301-3_handbook](https://www.jaapsch.net/psion/pdffiles/hd6301-3_handbook.pdf)

Disclaimer - I can not vouch for the security of any site. However it appears safe.

When you run minibug at boot, you can download S records with the L command. But it is less obvious how to run them. You can modify the program counter like this:
`P 01 FE AF FE 01 FE BF 01 01`
`M 0106 FE 80`
`M 0107 BF 00`
`P 01 FE AF FE 01 80 00 01 01`

followed by the G command, in this case run a loaded program in NVRAM that starts at $8000.
