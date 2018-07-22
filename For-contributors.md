- Code structure:
   - emu: Contains emulator code
     * common: Code that uses frequently and referenced much in the emulator code
     * core: The emulator core code, includes memory, cpu, audio handling code, etc...
          * hle/epoc9: contains epoc9 HLE implementation
          * arm: contains ARM Jitter and Interpreter
          * abi: contains abi related code
          * hle: contains code that resolves bridging, functions management, etc...
          * kernel: kernel implementation
          * services: IPC services and sessions implementation
     * lazarus: GUI written in Pascal
     * qt: GUI using QT

   - external: Dependencies

- Naming convention:
  * Use ```std_naming``` convention for types and functions.
  * For modules implementation, please reference to Symbian naming convention for function. Implementation doesn't need to use that naming convention.

- HLE contributing knowledge:
  * Reference to Symbian OSS repo for implementation. 
  * Pointer should be wrapped in eka2l1::ptr<struct>
  * Reference is pointer in disguise, so replace it will eka2l1::ptr<struct>
  * Use the Symbian naming convention for arguments and function naming. Inside the function, use normal EKA2L1 coding
convention.

- Overview: [Here](https://bentokun.github.io/eka2l1/doc/html/)