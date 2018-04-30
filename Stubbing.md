- Function names are already extracted and publicly available. EKA2L1 takes advantage of that. Instead of extracting the HLE symbols and stubbed them, instead EKA2L1 hash them. This method is safe and fast
     * New symbol is unique and staticlly available
     * App won't mess up, since there was a swi interrupt call before that handle the new UHID

- All other libraries will be loaded into memory as normal without a swi call.
- Adaptation takes from PSP NID

- Stubbing design
    * Basic stub structure:

         ```python
              struct stub:
                  sid sym_id
                  string descriptor
                  ptr<void> where_it_reside_in_memory

                  [virtual] func write_stub()
         ```
   
   * Each stub will have there own unique ID and a string which describes what it's. The ptr<void> points to where the stub resides in virtual memory

- There are other four types based on this: typeinfo_stub, vtable_stub, class_stub and module_stub. These are heavily depends on the information in db.yml and meta.yml

    * db.yml is where we stored all the nid of functions, which generated with hashing from its name
    * meta.yml is where we store the metadata of the class, includes the nid, typeinfo and vtable structure. These are generated from parsing result from EPOC headers using libclang, and the db.yml results.