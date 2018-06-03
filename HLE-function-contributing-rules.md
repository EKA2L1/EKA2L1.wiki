- Reference must be turned into emulator eka2l1::ptr<> type
- Declare a HLE function by using BRIDGE_FUNC()
- All method in a class (except static, pure virtual) must have the first argument as the pointer to the class. 

- For example: implementing RChunk::Create(TChunkCreateInfo&), we will have to declare like this:
BRIDGE_FUNC(TInt, RChunkCreate, eka2l1::ptr<TChunkCreateInfo> aInfo)

- Following the Symbian naming convention for function declaration. Inside the function, you don't have to
- Register the function in the provided HLE functions map in each source, using BRIDGE_REGISTER(id, func_name)