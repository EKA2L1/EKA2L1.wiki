## Needed tools
   * **IDA:** This is the only disassembler available around for exploring Symbian image formats. Ghidra and other tools will need someone to write a plugin.
   * **[aRomAt](https://github.com/EKA2L1/aRomAT)**: A tool to explore Symbian ROM. In our case, we will use it to generate IDA symbols
   * **ar2idt**: Utility which is embedded together with IDA release. For EKA1 porting, you will need this to generate libraries IDT. IDT is needed for ROM image symbols generation. If you don't have ar2idt, you can still get the fundamentals IDTs, please navigate to the ``ids`` folder of IDA residings, and extract ``epoc6.zip``.

## Generating disassembly symbols
### Preparing symbol files
- In your aRomAt executable directory, prepare a folder named dso.
  - **For EKA1:** The folder must contain IDTs files of all Symbian library stubs. You can get it from IDA as mentioned in *Needed tools*, or generate the stubs as a whole. The stub is residing in your targeted Symbian SDK's ``epoc32/release/armi/lib``.
  - **For EKA2:** The folder should contains all DSO from your targeted Symbian SDK's ``epoc32/release/armvx/lib``

* Here is how it should look like:
* ![](https://cdn.discordapp.com/attachments/744949777757896776/848849229781663764/unknown.png)
  
### Start generating symbols 
- Startup aRomAt, and load your targeted ROM. After that, a list of executable files in ROM should appear. In the image below, an N70 ROM is used.
- You can click on Show log and search links of random DLL.
- ![](https://cdn.discordapp.com/attachments/744949777757896776/848851508169932800/unknown.png)
- What we want is to exports IDC scripts, which is loadable through IDA. Please click on ``Make IDC for all``. Choose a suitable folder

### Loading exported scripts to IDA.
- Open the assemblies you need to dissect first. You can then go to File/Load script and choose the right IDC for right image. For example, euser.dll disassembly should load euser.idc script.
- After that, the disassemblies will be filled with API symbols.

## Kernel

Most Symbian system calls reside in euser.dll. There are some exceptions, but it's very little in history, barely any.

- For EKA1:
   * Most of the slow system calls are executed through a kernel service. Info is filled to a 4-arguments struct then send to kernel service through a system call, in EKA2L1 is called ``the_executor`` *(there's no exact name so just call that for fun)*.
   * Therefore, it may not be trivial to find out those service calls, but for EKA1, most of the fast and the number of the kernel service system call won't change. So you can based on that, plus the disassembly symbols to deduce others.

- For EKA2:
   *  If you have the ROM symbols already, you can just search the ``SVC a`` in the disassemblies.

## Services

- This is quite complicated, but Symbian works with IPC models. There's a session and server model.
   * Client-side Session opens, connect to targeted servers for client to send requested functions with arguments.
   * Server received it, then dispatch the function to the targeted server-side session to execute and return the result to the client.
   * This model is basically custom support. You call the support number, support number then redirect you to a responded customer assistant, to which you file complaints, and they will deliver the requests to ones that are able to fix your problem. Then later, they reported back the status of the fix.

- Function is identified through numbers. So you have to associate with disassemblies symbols and calls like ``RSessionBase::SendReceive`` to know what is the number corresponds to. Function number is also embedded with 4-slot integer arguments, which will altogether be sent to the server, with a request status variable that the client can wait on to see the results.