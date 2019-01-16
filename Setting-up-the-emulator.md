- You need a:
    * Symbian 9.4 ROM (any devices)
    * A repackage of the Z drive (the same device as where the ROM was dumped). See Dumping section on Wiki to find out how to dump it.

- Do the following:
    * Build or download EKA2L1.
    * Rename the ROM to SYM.ROM and copy it to the directory where EKA2L1 executable resides, copy the repackage too.
     ![Directory like this](https://media.discordapp.net/attachments/463217723934113795/531277339619885056/unknown.png?width=543&height=473)
    * The directory should looks like that, and also contains the repackage file.
    * In command prompt, run *eka2l1 -irpkg v94 <NAME_OF_RPKG_FILE>*. After that, there should be a *drives/v94* folder with a bunch of system files.
    * Install some random apps/games using *eka2l1 -install 0 <name_of_sis>*. EKA2L1 doesn't do any validation, and has really poor support for recursive SIS, so you should try some simple SIS file.
    * List the apps using *eka2l1 -listapp*. Remember the number of the app you want to run.
    * Run an app using *eka2l1 -app <number>*. After seeing config.yml and coreconfig.yml created, exit immidiately.
    * Put these text on coreconfig.yml
    ```yaml
          startup:
          - Z:\sys\bin\centralrepositorysrv.exe
          - Z:\sys\bin\ecomserver.exe
          - Z:\sys\bin\fbserv.exe
    ```
    * **Congrats**, you finish the setup. Now let's run game normally and test, or debug if you are a dev.

Note: Disable the disassembler and memory viewer, those can cause race condition