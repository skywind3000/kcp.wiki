# 协议单元

一个纯算法的 KCP对象，组成了一个干净独立的协议单元：

![](http://skywind3000.github.io/word/images/kcp/kcp-1.png)

kcp 的 input, output 方法用来对接下层的 udp 收发模块。而 ikcp_send, ikcp_recv 提供给上层逻辑调用实现协议的收发。

# 协议组装

不同的协议单元模块可以串联起来，比如：

![](http://skywind3000.github.io/word/images/kcp/kcp-2.png)


