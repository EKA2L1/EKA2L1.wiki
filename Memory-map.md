Memory on Symbian is mapped for mutiple models:

| **Range**                 | **Usage**             | **Note**                                              |                                          
| --------------------------|:---------------------:|:-----------------------------------------------------:|
| 0x00000000 -> 0x00400000  | Unmapped Nullptr trap |                                                       |  
| 0x00400000 -> 0x38000000  | User local area       | This can not be accessed my other processes at a time |
| 0x38000000 -> 0x40000000  | DLL static data       | Actual size depends on Physical RAM                   |
| 0x40000000 -> 0x70000000  | User shared data      |                                                       |
| 0x70000000 -> 0x80000000  | RAM loaded code       |                                                       |
| 0x80000000 -> 0x90000000  | ROM                   | Will be ignored in emulation                          |
| 0x90000000 -> 0xa0000000  | User global area      | Public available with other processes                 |
| 0xa0000000 -> 0xc0000000  | RAM Drive             |                                                       |
| 0xc0000000 -> 0xc3000000  | Memory Management     |                                                       |
| 0xc3000000 -> 0xc4000000 | IO Mapping             | |
| 0xc4000000 -> 0xc8000000 | Page tables
| 0xc8000000 -> 0xc9200000 | Kernel, heap and stack | |
| 0xc9200000 -> 0xfff00000 | Kernel mappings | |

MMU in EKA2L1 will map the Symbian memory using mmap or VirtualAlloc. The most thing that is concern is dynamic allocating. When user create local code, it will be marked as Dynamic and translate or interpret as x86 when called. Since most game consoles has more low level than this (eg PSVita: SceAllocMemForVM), implemented this will not be the first time.