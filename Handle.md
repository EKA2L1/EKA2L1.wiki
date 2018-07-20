Symbian Handle is pretty similar to 3DS's handle. 
- EKA2: 
    - Symbian Handles are managed in DObjectIx. These DObjectIx are either stored in the thread or in process. 
    - When you create a kernel object from a wrapper based on RHandleBase, you may noticed you also pass the ownership of handle. This will indicates whether the handle belongs to the DObjectIx in thread or process.
    - First 15 bit (0 - 14) contains the index of the object in DObjectIx. Kernel object pointers are stored in an array in DObjectIx. So the first 15 bit will give us the index of object pointer in that array. So you can just get the handle by *handle_number & 0b00000000000000000111111111111111* or just *handle_number & 0x7FFF*.
    - Bit 15 indicates if user can close the handle (using RHandleBase::Close) or not. So to get if the user can close the handle or not, just check if bit 15 = 1 or not. Meaning *handle_number & 0b00000000000000001000000000000000 == 1* or *handle_number & 0x8000 == 1*
    - Bit 16 - 29 contains next instance number. This number is not really neccessary.
    - Bit 30 checks if the handle is owned by thread or by process. 
    - Bit 31 checks if the handle is special = 1. Special handles are: 0xFFFF8000 for current process (0xFFFF8001 - current process for 3DS) and 0xFFFF8001 for current thread (0xFFF8000 - for current thread in 3DS).

- Comparision
    - Both 3DS and Symbian uses first 15 bit for the index of object in handle array.
    - Special handles are similar, but swapped.

- Inspect the handle
    - EKA2: here is the preview code in EKA2L1

       ```c++
        handle_inspect_info inspect_handle(uint32_t handle) {
            handle_inspect_info info;

            // Shift 31 bits to get the highest bit, it will tell us if
            // the handle is special or not
            if (handle >> 31 == 1) {
                info.special = true;
                info.special_type = static_cast<special_handle_type>(handle);

                return info;
            } else {
                info.special = false;
            }
 
            // Shift 30 bit, get the last bit, tell us if handle array is thread-local.
            if (((handle >> 30) & 0x1) == 1) {
                info.handle_array_local = true;
            } else {
                info.handle_array_local = false;
            }

            // Get no close and index
            info.no_close = handle & 0x8000;
            info.object_ix_next_instance = (handle >> 16) & 0b0011111111111111;
            info.object_ix_index = handle & 0x7FFF;

            return info;
        }
       ```

- Implementation
    - EKA2L1's implementation of this devirded from Citra's handle table. 
    - [ObjectIx Header (EKA2)](https://github.com/bentokun/EKA2L1/blob/wsvr-back/src/emu/core/include/core/kernel/object_ix.h)
    - [ObjectIx source and inspection (EKA2)](https://github.com/bentokun/EKA2L1/blob/wsvr-back/src/emu/core/src/kernel/object_ix.cpp)