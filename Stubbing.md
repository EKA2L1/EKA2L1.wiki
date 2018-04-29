- Function names are already extracted and publicly available. EKA2L1 takes advantage of that. Instead of extracting the HLE symbols and stubbed them, instead EKA2L1 hash them. This method is safe and fast
     * New symbol is unique and staticlly available
     * App won't mess up, since there was a swi interrupt call before that handle the new UHID

- All other libraries will be loaded into memory as normal without a swi call.
- Adaptation takes from PSP NID