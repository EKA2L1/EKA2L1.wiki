A EKA2 ROM (Symbian 8.2 or upper), is needed for this emulator to run game. You should see an access violation warning when launch an app/game without a ROM. EKA1 ROM can be loaded, but game can't be ran.

- Dumping EKA1 ROM
   * Compile [SDumper](https://gitlab.com/tambre/rusty_starship/blob/master/symbian_dumper/symbian_dumper.cpp) or get a compiled copy on Discord, and using it to dump the ROM

- Dumping EKA2 ROM
   * Download [ROMPatcher+](http://www.symbian-toys.com/rompatcherplus.aspx). 
   * Using Dump ROM option to dump the ROM.

After you got the ROM, copy it to your PC, uses File/Install ROM in the emulator.

- Dumping ROFS+ROM to RPKG
   * EKA2L1 requires a Z drive archive, which consists of ROFS+ROM, for performance and system critical booting. To do this, first, download [Dumber](https://github.com/EKA2L1/Dumber) and install it.
   * Make sure you have about ~200 MB free on the E drive. If you don't have a memory card, this don't work.
   * Hack your phone and open and run C:\sys\bin\Dumber.exe. A console will pop up and will display a success message on successful dump.
   * Get your RPKG in E:\SYM.RPKG
 
- Installing RPKG from EKA2L1 console
   * Install your RPKG using ./eka2l1_cons -irpkg <symbian_version> <package_file>
   * <symbian_version> is the version of your Symbian OS you have dumped from: v94, v93, belle, etc