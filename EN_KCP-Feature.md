# Algorithms

The design of TCP focus on transport bandwidth, to transmit as more data as possible. While, KCP is designed for high transport speed and low latency, to transmit as fast as possible, for some special use scenario, for example, realtime communication, low latency message system. KCP transmit faster than TCP(30%-40%), use FEC/ARQ which cost 10%-20% bandwidth. KCP support normal and fast mode, use bellow algorithms to improve the transport speed and decrease the latency:

#### Exponential backoff or Not

When retransmission, TCP use exponential backoff(Karn/Partridge Algorithm) for congestion avoidance, which means the RTOx2, so the timeout will be very large when network is heavy, for example, the RTO will change to RTOx8 for just drop 3 segments. KCP use different algorithm, use RTOx1.5(not RTOx2), it's better in practice.

#### Retransmit All or Partial

For retransmission in TCP, all the data after the lost segment will be retransmitted, while KCP only retransmit the really dropped part of segment.

#### Fast Retransmission

   For example, the sender has sent segments 1,2,3,4,5, then got the ACK message from peer 1,3,4,5. When got ACK 1,3, KCP notice the segment 2 maybe dropped; when got ACK 1,3,4, the segment 2 almost dropped and KCP will directly retransmit segment 2 without wait util timeout. This algorithm can improve the transport speed when network is heavy and segment loss occurs.

#### ACK Delayed or Not

TCP will try to reply ACK as late as possible(even TCP_NODELAY), which will cause large RTT and RTO, it need more time to find out whether segments are lost. Certainly it causes larger latency, especially for heavy network. KCP allows to config to send ACK immediately without any delay.

#### UNA vs ACK+UNA：

   ARQ(Automatic Repeat reQuest) includes UNA and ACK responding mode. UNA specifies the last completely series(group) of received packet number, while ACK specifies the received packet number; when use UNA, all packets will retransmit the whole group when any packet dropped; when use ACK, it cost a lot when packets dropped. Other protocols use either UNA or ARQ, but KCP use a mix model of UNA and ACK, each packet contains UNA and there is also ACK packets.

#### Flow Control

   KCP use the same algorithm as TCP for congestion window, the send window size depends on: send buffer size, the receive peer buffer size, packets dropping rate and slow startup. User can config KCP to only use the send and receive buffer size, not use the last two factors, for fast transmission for very small packet but require realtime delivery. It's impressive to fast transmit in bad networking with packets dropped.
