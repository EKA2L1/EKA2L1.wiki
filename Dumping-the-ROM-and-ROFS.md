A EKA2 ROM (Symbian 8.2 or upper), is needed for this emulator to run game. You should see an access violation warning when launch an app/game without a ROM. EKA1 ROM can be loaded, but game can't be ran.

- Dumping EKA1 ROM
   * Compile [SDumper](https://gitlab.com/tambre/rusty_starship/blob/master/symbian_dumper/symbian_dumper.cpp) or get a compiled copy on Discord, and using it to dump the ROM

- Dumping EKA2 ROM
   * Download [ROMPatcher+](http://www.symbian-toys.com/rompatcherplus.aspx). 
   * Using Dump ROM option to dump the ROM.

- Dumping ROFS+ROM to RPKG
   * EKA2L1 requires a Z drive archive, which consists of ROFS+ROM, for performance and system critical booting. To do this, first, download [Dumber](https://github.com/EKA2L1/Dumber) and install it..
   * Launch Dumberdore app in the menu. Choose Options/Dump RPKG and choose location.

- Alternative solution: 
   If Dumber didn't work for you:

   PHONE SIDE:
   * Go to [ROMPatcher+](http://www.symbian-toys.com/rompatcherplus.aspx) and select Dump ROM option to dump the ROM.
   * Activate the Caps on your Rompatcher (to see contents of 'Private' Folders)
   * Go to your favorite explorer (Xplore for example)
   * Show your Z drive in options
   * Select the entire Z disk and copy it to zip in your E drive (E:\myZ.zip for example) and extract your card (with safety in power options)
   * Do *#0000# on your phone to have the "RM" (note it somewhere)
   PC SIDE:
   * take both file.dmp and your myZ.zip on your PC

   Now the tricky part : 
   * in EKA2L1\data\roms\ create a folder with your RM-### and put your dmp in it renaming it in "SYM.ROM"
   * in EKA2L1\data\drives\z create a folder with your RM-### and extract the zip you had in it
   Launch Eka2L1 and don't forget to rescan your folders, your phone model should appear

After getting both of the ROM and the RPKG, use the installer in EKA2L1 UI to install them.