Environment data acts pretty much like command line argument on Windows or Linux. When you call a process with a command line - like style, or spawning new process, you can set these environment data (aka environment data), and the new process will receive those.

Environment data layout by default:
- There are total 16 slots of parameter available. Slot 0 is always size = 0 and not empty by defaullt.
- Slot 1 contains the command line called (This is pretty much confirmed as I counted the length of the path to executable and compare characters). The size in this slot is the size of the string array
- Slot 2 to 15 are reserved for user use, empty. Games use them for debugging, parameters can be set from debugger. 

- User::CommandLine returns the arguments called in command line. This is slot 1 content but filter the executable path.
- User::CommandLineLength returns the length of User::CommandLine.

For example, The Sims 3 check slot 1 for executable path to make sure everything is all right. Slot 2, and 3 are for debugging.