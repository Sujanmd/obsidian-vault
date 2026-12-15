

- Egress- data leaving private network
- subtitling type is an integer code defined by dvb standard used to specify the format and aspect ratio of a subtitle
- subtitle pages are used when one pid can carry multiple pages composition 1 means the initial page id of graphical regions and text
- ancillary 1 means that it is secondary used to carry shared elements like graphical
- mux- ts_bitrate is the outgoing bitrate (CBR)
- **Egress** is the exit stage of the Assembler pipeline where the finished, multiplexed MPEG Transport Stream (MPEG-TS) leaves the application and gets pushed onto the network.
- the `egress` block tells the UDP sink (`amgudpsink2`) _where_ to send those packets, _how_ to wrap them, and _how smoothly_ to pace them out so downstream receivers don't stutter or drop frames.
- **`interface: eth0`**: The network adapter used to transmit the packets (1–15 characters). Use `eth0` for external network traffic, or `lo` (loopback) when routing locally to the Tardis sidecar.
- **`encapsulation: rtp`**: Defines how the MPEG-TS packets are wrapped inside UDP datagrams:

- `rtp` (default): Adds a 12-byte Real-time Transport Protocol header (sequence numbers and timestamps) so receivers like Tardis can detect packet loss and reorder packets.
    
- `raw`: Sends plain, unencapsulated MPEG-TS over UDP.
- **`ttl: 4`**: **Time-To-Live** for multicast packets. It sets how many network routers ("hops") the multicast stream can cross before being dropped—`4` allows it to traverse a few internal data-center switches/routers without accidentally leaking onto the public internet.