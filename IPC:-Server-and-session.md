- # Introduction
    * IPC are pain in the ass to deal too, especially when you are emulating a OS, that is depends mostly on server, on send message, receive message. 3DS has a IPC mechanism too, and Citra team deal with it by emulating IPC calls. We are doing the same here.

    * First, let's talk about IPC, what it is, how does it works. This wiki page will documented Symbian's behavior on IPC, focused on EKA2.

- # What is IPC?
    * IPC aka Inter-Process Communication, is the way that process can communicate with each others. Imagine two people. They are separated far away, but they can send messages, and receive messages. One can send a request, and the other will do it for them. Now replace two people with a two processes, yeah it's the same.

- # How does IPC work in Symbian ?
    * Focused on EKA2 first: EKA2 has a clearer and much better IPC mechanism then EKA1. 
    * First, a client, sends a message to a session. 
    * A message contains the function number and the IPC args. 
    * A message can also contains arguments for the function. A function may not needed arguments. The maximum arguments that you can pass is 4, and they must all be casted to an integer. A descriptor can be also pinned, but I don't really care about that.
    * A session is a bridge between client and server. The message went through that bridged and got delivered to the server. The server can choose to accept it, or put it in a waiting queue if it's not ready
    * I'm not sure about when a message is ready to be accepted, but looked at the source code, I guess that when a message has a receive destisunation, it will be accepted
    * Message then putted in the delivered queue, until it get received by the server by using RServer2::Receive. The Receive gives us destination of where the message will be transported to, so the message get accepted! When it gets accepted, the server process will own that message.
    * When a message is processed, it will signal the client thread's request semaphore, indicates that it has finished the request. User::WaitForAnyRequest will finished (if it's there)
    * Client can choose to sends message asynchronously or synchronously. When sending synchronously message, it uses a thread-local shared message, already allocated. But when sending asynchronously message, it uses a free message in the session pool. The message will be freed again when accepted and transferred to parent. 
    * EKA1 only supports thread-local shared message, as you see it tied to RThread::ReadL and RThread::WriteL to read/write IPC args.

- # What really does User::WaitForAnyRequest do ?
    * It just wait for the request semaphore of the client thread, really. Until that semaphore is signaled, means that a request is done, it did nothing.
    * WaitForAnyRequest means that any request done will make it not wait. So you don't know exactly what request is it. I don't know either, so shouldn't depend on it unless you are sure of what you were sending.

- # Example ?
    * RFs and RFile is the clearest example. RFs creates a session connected to the server "EFILE", owned by the process EFile.exe. When RFs sends a message to the session connected to EFile, for e.g: EFileRead, with IPC arguments. EFILE - An active object server continuously checks and receives message, processes it and returns request status, plus signal client request semaphore. 

- # HLE handling
    * EKA2L1 will receive messages and execute it each 64 ticks (this time is too small, may need to adjust it). A message that is delivered will be received in server::process_ipc_async(), made it freed from the delivered queue, processed and then signal request sema (sema_ptr request_sema).
   * The implementation of the IPC is heavily modified from Citra.

- # Sub session, embedded IPC call
    * Sub-session is a session that dedicated for only one IPC function call. 
    * It may sounds weird, but it's use for performance purpose. 
    * Sometimes, there is IPC call that transfers buffer data to server. These buffer data contains a command header, which we can unpack and get another small call (opcode) to do. This is also used for performance purpose.
    * An example is RWsSession. The EWsMessCommandBuffer sends command buffers to the server, stored in arg1 (not confirmed). A command buffer has following structure
```c++
    struct TWsMsgHeader {
        short op;
        short cmd_length;
        short dest_handle;
    }
```
   * See all small opcode [here](https://github.com/SymbianSource/oss.FCL.sf.os.graphics/blob/ff133bc50e6158bfb08cc093b0f0055321dcde99/windowing/windowserver/SERVER/w32cmd.h#L143). It's huge :D