A EKA2L1 file design since evt sucks

Header:
- 0x00 -> 0x04: Magic ("sdbf")
- 0x04 -> 0x08: Number of apps
- 0x08 -> 0x10: UID offset
- 0x10 -> 0x18: App Name offset
- 0x18 -> 0x20: Drive offset
- 0x20 -> 0x28: Vendor Offset
- 0x28 -> 0x30: Executable Name section

UID section:
- 0x00 -> 0x04: App1 UID
- 0x04 -> 0x08: App2 UID
- ...
- 0x04 * (n-1) -> 0x04 *n: AppN UID

EKA2L1 SDB String structure:
- 0x00 -> 0x04: String length
- Later on: A UTF16 String with length that read before

App Name, Vendor Name, Executable Name Section:
- n * SDB String

Drive Section:
- n bytes, each byte represents the app drive
- 0 = C: drive, 1 = E: drive