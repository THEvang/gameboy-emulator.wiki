The Gameboy has reserved address 0x0000 - 0x7FFF to the cartridge ROM. 
0x0000 - 0x7FFF amounts to 32 767 bytes = 32 kB.

If the cartridge size is less than 32 kB, then the whole thing can be loaded into memory.

If the cartridge size is larger than 32 kB, then it contains a Memory Bank Controller responsible for swapping in and out different chunks of the cartridge ROM. 

There are several type of cartridges with different MBCs.

0x0000 - 0x3FFF always contains the first 16 kB of the ROM
0x4000 - 0x7FFF can contain any 16 kB bank from the cartridge ROM

Memory banks are switched by writing to the 0x0000 - 0x7FFF address space. The MBC will detect that the program is trying to write to read only memory and will interpret this as the signal to switch memory banks.  
