Symbian Handle is pretty similar to 3DS's handle. 
- EKA2: 
    - Symbian Handles are managed in DObjectIx. These DObjectIx are either stored in the thread or in process. 
    - When you create a kernel object from a wrapper based on RHandleBase, you may noticed you also pass the ownership of handle. This will indicates whether the handle belongs to the DObjectIx in thread or process.
    - First 15 bit (0 - 14) contains the index of the object in DObjectIx. Kernel object pointers are stored in an array in DObjectIx. So the first 15 bit will give us the index of object pointer in that array. So you can just get the handle by *handle_number & 0b00000000000000000111111111111111* or just *handle_number & 0x7FFF*.
    - Bit 15 indicates if user can close the handle (using RHandleBase::Close) or not. So to get if the user can close the handle or not, just check if bit 15 = 1 or not. Meaning *handle_number & 0b00000000000000001000000000000000 == 1* or *handle_number & 0x8000 == 1*