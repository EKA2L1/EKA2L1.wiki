* This OS design is bad from start, because It's exposing C++ API everywhere, so I need to deal with specific ABI (Vtable overwriting, typeinfo...), but also try to implement HLE functions and did the GUI. Working on this is hell, because as I known, no OS exposes OS C++ API for user to use, but rather made a C interface (Windows, Linux POSIX, even game console, etc). Not only that, system calls use C++ classes as arguments! But that's what I want, and I also want you to help me with this emulation hellhole if you can!

  * Donate through my Paypal: paypal.me/Thi573
  * Or monthly through my Patron: patreon.com/fewdspuck
  * Contact: fewdspuckrito@gmail.com

- This will help me much of buying hardware, reversing various part (including how apprun.exe works, and other things...). If I bricked my phone, maybe I can get a new hardware to test and reverse quickly. This will also help with my study, so much appreciated! 