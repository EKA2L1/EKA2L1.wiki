A EKA2 ROM (Symbian 8.2 or upper), is needed for this emulator to run game. You should see an access violation warning when launch an app/game without a ROM. EKA1 ROM can be loaded, but game can't be ran.

- Dumping EKA1 ROM
   * Compile [SDumper](https://gitlab.com/tambre/rusty_starship/blob/master/symbian_dumper/symbian_dumper.cpp) or get a compiled copy on Discord, and using it to dump the ROM

- Dumping EKA2 ROM
   * Download [ROMPatcher+](http://www.symbian-toys.com/rompatcherplus.aspx). 
   * Using Dump ROM option to dump the ROM.

- Dumping ROFS+ROM to RPKG
   * EKA2L1 requires a Z drive archive, which consists of ROFS+ROM, for performance and system critical booting. To do this, first, download [Dumber](https://github.com/EKA2L1/Dumber) and install it..
   * Launch Dumberdore app in the menu. Choose Options/Dump RPKG and choose location.

After getting both of the ROM and the RPKG, use the installer in EKA2L1 UI to install them.