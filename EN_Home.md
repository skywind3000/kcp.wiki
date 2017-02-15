# Introduction

KCP is a fast reliable transport protocol, which use FEC(about 10%-20% bandwidth cost) to decrease the latency(about 30%-40% off), and in the best situation the latency is 1/3 of TCP. As KCP only defined the application-level APIs, the under-layer transport of KCP is not limited, user can choose any protocol preferred; that is, user must integrate KCP to the specific system, to define or choose the under-layer protocol, for instance, UDP or private protocol over UDP, feed data to KCP by callback, and setup the time-clock of KCP. There is no syscalls in KCP, it's well defined library for almost all popular transport server or applications.

整个协议只有 ikcp.h, ikcp.c两个源文件，可以方便的集成到用户自己的协议栈中。也许你实现了一个P2P，或者某个基于 UDP的协议，而缺乏一套完善的ARQ可靠协议实现，那么简单的拷贝这两个文件到现有项目中，稍微编写两行代码，即可使用。


# 内容概要

* [技术特性](KCP-Feature)
* [基本使用](KCP-Basic-Usage)
* [最佳实践](KCP-Best-Practice)
* [同现有 TCP服务器整合](Cooperate-With-Tcp-Server)
* [数据加密](Network-Encryption)
* [应用层流控](Flow-Control-for-Users)
* [性能评测](KCP-Benchmark)

