- # Introduction
    * IPC are pain in the ass to deal too, especially when you are emulating a OS, that is depends mostly on server, on send message, receive message. 3DS has a IPC mechanism too, and Citra team deal with it by emulating IPC calls. We are doing the same here.

    * First, let's talk about IPC, what it is, how does it works. This wiki page will documented Symbian's behavior on IPC, focused on EKA2.

- # What is IPC?
    * IPC aka Inter-Process Communication, is the way that process can communicate with each others. Imagine two people. They are separated far away, but they can send messages, and receive messages. One can send a request, and the other will do it for them. Now replace two people with a two processes, yeah it's the same.

- # How does IPC work in Symbian ?
    * Focused on EKA2 first: EKA2 has a clearer and much better IPC mechanism then EKA1. 
    * First, a client, sends a message to a session. Message is owned by the kernel. A session is a bridge between client and server. The message went through that bridged and got delivered to the server. The server can choose to accept it, or put it in a waiting queue if it's not ready
    * I'm not sure about when a message is ready to be accepted, but looked at the source code, I guess that when a message has a receive destination, it will be accepted
    * Message then putted in the delivered queue, until it get received by the server by using RServer2::Receive. The Receive gives us destination of where the message will be transported to, so the message get accepted! When it gets accepted, the server process will own that message.
    * When a message is processed, it will signal the client thread's request semaphore, indicates that it has finished the request. User::WaitForAnyRequest will finished (if it's there)

- # Example ?
    * RFs and RFile is the clearest example. RFs creates a session connected to the server "EFILE", owned by the process EFile.exe. When RFs sends a message to the session connected to EFile, for e.g: EFileRead, with IPC arguments.