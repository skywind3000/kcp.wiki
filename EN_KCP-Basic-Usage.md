# Usage

The basic usage steps of KCP:

1. Create a KCP object handler:

   ```cpp
   // Allocate a KCP object and initialize it.
   // @param conv An IUINT32 number identifies the session id. 
   // .   Same as TCP conv, both peer(sender and receiver) must use the same conv id for packet identify.
   // @param user A user specified handler, pass-by param for callback.
   ikcpcb *kcp = ikcp_create(conv:IUINT32, user:void*);
   ```

2. Setup the callback function:

   ```cpp
   // The callback of KCP to send out data over concrete transport, for instance, over UDP.
   // @param buff/len The bytes in buffer to send.
   // @param user A user specified handler, setup by ikcp_create.
   int udp_output(const char *buf, int len, ikcpcb *kcp, void *user)
   {
     ....
   }
   // Use this callback for the KCP object.
   ikcp_setoutput(kcp, udp_output);
   ```

3. Update the status of KCP:

   ```cpp
   // Every some time, such as 10ms, call this method to update the status of KCP.
   // @param current The current clock time in milliseconds.
   // @remark User can use ikcp_check for high performance update.
   ikcp_update(kcp, current);
   ```

4. Notify KCP when received a packet from peer:

   ```cpp
   // For examle, when got a UDP packet, notify KCP.
   // @param data The received packet.
   // @param size The size of packet.
   ikcp_input(kcp, data, size);
   ```

5. Done:

   User can now use `ikcp_send` to send packets to peer.
   Peer can use `ikcp_recv` to receive packets from peer.


# Config KCP

The default mode of KCP is a standard ARQ, 
user can setup the bellow options for high efficient transport:

1. Work mode:
   ```cpp
   int ikcp_nodelay(ikcpcb *kcp, int nodelay, int interval, int resend, int nc)
   ```

   * nodelay: Whether enable `nodelay` mode. 0: Off; 1: On.
   * interval: The internal interval in milliseconds, such as 10ms or 30ms.
   * resend: Whether enable fast retransmit mode. 0: Off; 2: Retransmit when missed in 2 ACK.
   * nc: Whether disable the flow control. 0: Enable. 1: Disable.
   * For normal mode, like TCP: `ikcp_nodelay(kcp, 0, 40, 0, 0);`
   * For high efficient transport: `ikcp_nodelay(kcp, 1, 10, 2, 1);`

2. 最大窗口：
   ```cpp
   int ikcp_wndsize(ikcpcb *kcp, int sndwnd, int rcvwnd);
   ```
   该调用将会设置协议的最大发送窗口和最大接收窗口大小，默认为32. 这个可以理解为 TCP的 SND_BUF 和 RCV_BUF，只不过单位不一样 SND/RCV_BUF 单位是字节，这个单位是包。

3. 最大传输单元：

   纯算法协议并不负责探测 MTU，默认 mtu是1400字节，可以使用ikcp_setmtu来设置该值。该值将会影响数据包归并及分片时候的最大传输单元。

4. 最小RTO：

   不管是 TCP还是 KCP计算 RTO时都有最小 RTO的限制，即便计算出来RTO为40ms，由于默认的 RTO是100ms，协议只有在100ms后才能检测到丢包，快速模式下为30ms，可以手动更改该值：
   ```cpp
   kcp->rx_minrto = 10;

