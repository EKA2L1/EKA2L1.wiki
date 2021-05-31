## Code structure:
   - emu: Contains emulator code
     * android: Contains Android backend implementation.
     * cpu: Contains CPU emulation, mostly ARM Recompiler and Interpreter
     * common: Code that uses frequently and referenced much in the emulator code
     * console: Contains bootstrap code for console executable on Win32 and Linux.
     * debugger: Contains code for the GUI debugger and interfaces.
     * disasm: Contains code that help disassembling ARM instructions.
     * drivers: This module contains class acts as driver, communicating and presents IO, graphical result from guest environment to host.
     * epoc: The emulator core code, includes memory, cpu, audio handling code, etc...
          * dispatcher: Handlers for routing function in Symbian library replacements (basically HLE)
          * kernel: kernel implementation
          * services: IPC services and sessions implementation
          * mem: Mem model implementations
          * utils: Utilities for helping kernel and services code.
          * loader: This is separate from kernel, it implements binary parsing of code file (DLL, EXE) and misc files (ROM, resources, etc...)
     * hle: Contains code that let emulated environment contacts with host about system calls and more.
     * manager: The library that manages configuration, installation and scripting.
     * scripting: Contains Python and Lua scripting module for EKA2L1. Lua is set as default scripting language for the emulator.

   - external: Dependencies
   - intests: Test on real hardware.
   - tests: Test for the emulator on host.
   - tools: Misc tools that help others, made from emulator's code.
   - patch: Folder contains native Symbian library source code, interacts with emulator with the intent to replace original Symbian libraries contacting hardware or causing troubles.

## Contributing convention:
### C++ Code  
  * Use ```std_naming``` convention for types and functions.
  * For enum value's name and constants, please use ```ALL_UPPER_CASE``` convention.
  * Constants that are used frequently should be declared and named properly, for ease of understanding the code.
  * Try to use constexpr or static whether you can.
  * Class/struct member name should be ended with a ```_```

### Java code: Nearly same as normal Android's coding convention
  * Use ```LambdaCase``` convention for types and functions.
  * For enum value's name and constants, please use ```ALL_UPPER_CASE``` convention.

### Commits
  * Try to separate commits to make the changes correspond with the commit name. Please avoid merging all changes together and name it for example ```fix error```.
  * Name the commit with the following form: ```<part_changed>: <changes>```. For example: ```loader: Add support for parsing old SIS```

## HLE contributing knowledge:
  * Reference to Symbian OSS repo for implementation. 
  * Pointer should be wrapped in eka2l1::ptr<struct>
  * Reference is pointer in disguise, so replace it will eka2l1::ptr<struct>