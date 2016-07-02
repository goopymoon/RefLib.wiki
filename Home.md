# Welcome to the RefLib wiki!

PURPOSE:
- This network library is designed for indi-game developer.

OVERVIEW:
- This library is simple but very close to the skeleton libraries used in the commercial game.
- NetService handles network operation such as connect, listen, accept, send, receive, close and packet handling.
- NetService manages two groups of threads. One is for network and the other is for receive function of game object which is define by application programmer.

![](https://github.com/goopymoon/RefLib/blob/master/Doc/RefLib.jpg)

USAGE:
- To communicate with server you only have to define a class which inherits NetObj class and override OnConnected(), OnDisconnected(), OnRecvPacket() and call Send().
- IocpClient and IocpServer example shows how to make echo server and client.

LIMITATION:
- It's not fully tested, since this code is still under development and not used under commercial environment.
