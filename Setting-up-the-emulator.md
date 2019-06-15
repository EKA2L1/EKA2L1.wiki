## Basic

- You need a:
    * ROM (any devices)
    * A repackage of the Z drive (the same device as where the ROM was dumped). See Dumping section on Wiki to find out how to dump it.

- Do the following:
    * Build or download EKA2L1.
    * Rename the ROM to SYM.ROM and copy it to the directory where EKA2L1 executable resides, copy the repackage too.
     ![Directory like this](https://media.discordapp.net/attachments/463217723934113795/531277339619885056/unknown.png?width=543&height=473)
    * The directory should looks like that, and also contains the repackage file.
    * cd to the place where your EKA2L1 executable is.
    * Run *eka2l1 --help/--h" to get command line usage help
    * Install an app using *eka2l1 --install <SIS_FILE>*. If something crash, please open an issue. You can also use the GUI to install applications, though it's recommended to install before running.
    * Install the repackage file using: *eka2l1 --irpkg <PATH_TO_RPKG_FILE>*. After that, in the drives/z/ folder, there should be another folder which has the name of the product code of phone you dumped the RPKG from.
    ![Image](https://cdn.discordapp.com/attachments/463217723934113795/538972192927645745/unknown.png)
    * List the apps using *eka2l1 --listapp*. Remember the UID/name/path the app you want to run.
    * Run an app using *eka2l1 --app <UID/name/executable_virtual_path>*.
    * **Congrats**, you finish the setup. Now let's run game normally and test, or debug if you are a dev.

## Some notes
   * Disable the disassembler and memory viewer, those can cause race condition.
   * Emulator can detect Symbian version and phone models at RPKG install time, through files in Z:\Resource\Versions\platform.txt and Z:\Resource\Versions\product.txt. Those files are generally always available, but if it doesn't, please tell me so I can get a workaround.
   * Having an accurate experience requires some servers to be LLEd. They will be automatically launched if HLE version doesn't exist. A list of HLE servers can be toogle with config options form **enable-<srv-name>** in config.yml.
   * Multi devices can be installed on the emulator, but only Symbian 9.4 devices are supported the moment. Submitting a PR which registers the system calls for your target Symbian version.
     * Switching devices is trivial.
        * Run *eka2l1 --listdevices*, and remembers the index of your device.
        * Open config.yml and set the *devices:* value to the index of your target device.
   