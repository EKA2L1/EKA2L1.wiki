- Adding a new Symbian version is trivial if your Symbian version to add is EKA2.
- We don't have much idea on EKA1, but here is some guide:
   * Below 5.0: SWI calls are not directly called, but is being called through some kernel services. This old source code will give you a little bit idea: http://cd.textfiles.com/psion/disk2/PRO_0006/SYM_0004/CPP/CPP_0001/E32/UCDT/UC_KSVR.CPP
   * 6.0: SWI calls seems to be directly called.
   * Kernel objects in EKA1 are created and stored with an UCS-2 name, unlike EKA2, which name is UTF-8 in kernel.
   * Fast calls doesn't exist.

- Some guide on EKA2:
   * I pretty much implement everything needed. Your work is to reorder the system calls index to fit your platform.