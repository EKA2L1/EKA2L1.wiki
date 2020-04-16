A EKA2 ROM (Symbian 8.2 or upper), is needed for this emulator to run game. You should see an access violation warning when launch an app/game without a ROM. EKA1 ROM can be loaded, but game can't be ran.

- Dumping EKA1 ROM
   * Compile [SDumper](https://gitlab.com/tambre/rusty_starship/blob/master/symbian_dumper/symbian_dumper.cpp) or get a compiled copy on Discord, and using it to dump the ROM

- Dumping EKA2 ROM
   * Download [ROMPatcher+](http://www.symbian-toys.com/rompatcherplus.aspx). 
   * Using Dump ROM option to dump the ROM.

After you got the ROM, copy it to your PC, uses File/Install ROM in the emulator.

- Dumping ROFS+ROM to RPKG
   * EKA2L1 requires a Z drive archive, which consists of ROFS+ROM, for performance and system critical booting. To do this, first, download [Dumber](https://github.com/EKA2L1/Dumber) and install it.
   * Make sure you have about ~200 MB free on the E drive. If you don't have a memory card, this won't work.
   * Run the **Dumber** app in *Rnd Tools* folder on your menu. If it is not there, hack your phone and open and run **C:\sys\bin\Dumber.exe**
   * Get your RPKG in E:\SYM.RPKG
 
- Installing new device on EKA2L1
   * EKA2L1 has a GUI to install new device. With the GUI, go to Files/Install device.
    ![install](https://media.discordapp.net/attachments/565196457435594755/700250617238650971/unknown.png)
   * Your companion En should guide you through the installation. If a **sudden crash** appears or **device revert installation** because of **falsify reason**, please **contact the developer** for support and fixes if neccessary.
   * If part like determine the Symbian version failed, you should also contact the developers to help improve this automated process.