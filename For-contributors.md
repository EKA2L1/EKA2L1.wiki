- emu: Contains emulator code
     * common: Code that uses frequently and referenced much in the emulator code
     * core: The emulator core code, includes memory, cpu, audio handling code, etc...
          * modules: contains all modules
          * arm: contains ARM Jitter and Interpreter
     * imgui: ImGui Interface

- external: Dependencies

- Naming convention:
    * Use ```std_naming``` convention for types and functions.
    * For modules implementation, please reference to Symbian naming convention

- Headers: EPOC32 headers are taken from Symbian Open Source project, which was released under Eclipse code License