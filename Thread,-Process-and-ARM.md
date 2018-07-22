# Thread
   - Symbian uses pre-emptive thread scheduling. The highest priority thread will run first.
   - A thread has its own heap, stack. User can provides their own heap through User::SwitchAllocator.
   - A thread has its stack pointer started near the end of stack chunk. It's stack chunk end address subtract with the size of the thread create info. Yes, every thread has its own thread create info embed at the end of stack chunk. That way, the process can initialize the heap (if not initialize yet), based on the create info's heap min size and max grow size.
   - The create info struct is varied in Symbian version.
   - A peek of this struct on s60v5

     ```c++ 
       struct epoc9_thread_create_info {
            int handle;
            int type;
            address func_ptr;
            address ptr;
            address supervisor_stack;
            int supervisor_stack_size;
            address user_stack;
            int user_stack_size;
            int init_thread_priority;
            uint32_t name_len;
            address name_ptr;
            int total_size;
        };

        struct epoc9_std_epoc_thread_create_info : public epoc9_thread_create_info {
            address allocator;
            int heap_min;
            int heap_max;
            int padding;
        };
     ```

# Process
   - Each process has its own CodeSegment object, and its own address space. Except the global data address space and ram code address (EKA2L1), these are shared.

# Critical
   - A thread and process can be critical by setting critical flags using SVC call ProcessSetFlags or ThreadSetFlags. Shutting those down manually will results in the system rebooted. Here in EKA2L1, the window and app will be shutdown immediately to prevent data corruption.