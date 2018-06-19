- # About Chunk

    - Chunk is a big space of reserved memory. In that reserved memory, you can commit and decommit thing.

    - A chunk has:
         - Base: The pointer to the chunk base
         - Bottom: The bottom of the chunk.
         - Top: The top of the chunk. 

    - These two values is mark of a committed region, will decrease or increase when you commit things. The subtraction of these two value doesn't tell how much
have you committed. The committed size is tracked separately.

- # Type of chunk

     - Disconnected chunk: You can specified the initial bottom and top. You can commit anywhere you want, as long as the offset you want to commit doesn't make the whole committed size of the chunk bigger than the max size of chunk you specified when you create your chunk.
     - Double-ended chunk: You can specified the initial bottom and top. You can't commit anywhere you want. The top will grow.
     - Normal chunk: No more access. Only specified the committed size at the begging and max size can be committed.

     * These chunk has attributes (no protection here, if i said that, it will duplicate another category). 3 kind of attrib:
          - Read
          - Write
          - Code

     * A code chunk can be executed with I-Cache (Instruction Cache), through User::IME_Range(chunk_base, chunk_base + size_insts). This will usually be used to do JIT from user side, but to do real JIT that can do jump, you need to relocate the process near the local data or in the local data section (eg 0x10000000)

     * EKA2L1 doesn't manage these strictly, because we assumed that the app won't do any read write violation. App are allowed to read and write freely into others memory in this emulator. This behavior may change in the future though.

     * Also, while each app has a private address space, EKA2L1 shares the memory between Symbian process (Guess there won't be no sin). The current memory design in this emulator is do allocation right away in kernel, and is being changed in the next PR to use chunk. Stack, heap will use chunk, for implementation with Symbian's EUSER.

- # Example usage of chunk

    - ## Heap
        * You usually sees emulator allocating memory from a random range in the memory. This is not the case with Symbian. Symbian get a memory chunks, and do allocation from there. Allocate a block marks it as committed. Just like in Vulkan, we want to get the GPU memory, divide it to chunk and do our allocation. (*Did I explain it to hard :D*)
        * When launching a process, the heap is created, so do the allocator (RHeap). The allocator is then swapped with the thread-local allocator (which we can get using User::Heap and swapped using User::SwitchHeap). Allocation in User::Alloc and User::AllocZ uses the thread-local allocator.
        * EKA2L1 does the same. Allocating the chunk and divide it to blocks to do allocation
