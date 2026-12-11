# Diagrams to practise for the End Sem

**Short on time? Start with [[diagrams/important/README|the 32 that matter most]].**

138 diagram slides cut straight from the lecture decks in `notes/`, grouped by units 3 to 6 of [[CN_Topic_Map]]. Units 1 and 2 were taught on the whiteboard (Lectures 1-7), so they have no slides to cut.

- ★ marks the 60 to draw by hand first. They are the ones a 12-mark answer (every one needs a labelled diagram) is most likely to need.
- Each heading links to the slide it came from, so the surrounding slides are one click away.
- Tick the box once you can redraw the diagram from memory.

Rebuilt by `_raw/tools/build_diagrams.py`; the list of slides lives in that script.

## Draw these first

- **3. Reliable Delivery — Transport Layer and Load Balancing:** [UDP segment and its 8-byte header](3_Transport_Layer/05_udp_segment_header.png) · [TCP 3-way handshake (SYN, SYN-ACK, ACK)](3_Transport_Layer/07_tcp_three_way_handshake.png) · [TCP segment header](3_Transport_Layer/09_tcp_segment_header.png) · [Stop-and-wait timing and utilization](3_Transport_Layer/14_stop_and_wait_utilization.png) · [Sliding window: initial window and window slides](3_Transport_Layer/15_sliding_window.png) · [Zero window: advertisement and window probes](3_Transport_Layer/16_zero_window.png) · [Go-Back-N protocol flow](3_Transport_Layer/17_go_back_n.png) · [Selective Repeat: only the damaged frame is resent](3_Transport_Layer/18_selective_repeat.png) · [Congestion control: slow start, avoidance, detection](3_Transport_Layer/21_congestion_control_phases.png) · [Slow start: 1, 2, 4 segments per RTT](3_Transport_Layer/22_slow_start_doubling.png) · [Slow start phase then congestion avoidance phase](3_Transport_Layer/24_slow_start_and_congestion_avoidance.png) · [The TCP sawtooth (AIMD)](3_Transport_Layer/25_tcp_sawtooth_aimd.png) · [Load balancer: users, LB, servers](3_Transport_Layer/30_load_balancer.png) · [How an NLB forwards traffic (4-tuple, Layer 4)](3_Transport_Layer/31_nlb_forwarding.png) · [Health checks: healthy and unhealthy target](3_Transport_Layer/35_health_checks.png) · [High availability: ELB, Auto Scaling, Multi-AZ](3_Transport_Layer/39_high_availability_multi_az.png)
- **4. Addressing the World — IP, Subnetting and Cloud Network Design:** [CIDR /24: network bits, host bits, usable hosts](4_Network_Layer_Addressing/04_cidr_network_and_host_bits.png) · [Sizing a subnet for 500 devices (/23)](4_Network_Layer_Addressing/06_subnet_for_500_devices.png) · [VPC CIDR block carved into subnets](4_Network_Layer_Addressing/08_vpc_cidr_block_and_subnets.png) · [Borrowing host bits](4_Network_Layer_Addressing/09_borrowing_host_bits.png) · [Magic number: /24 into four /26 blocks](4_Network_Layer_Addressing/10_magic_number_four_slash_26.png) · [Network, usable range, broadcast table](4_Network_Layer_Addressing/11_network_range_broadcast_table.png) · [Public vs private subnet with route tables and IGW](4_Network_Layer_Addressing/12_public_vs_private_subnets.png) · [3-tier VPC: web, app, database](4_Network_Layer_Addressing/13_three_tier_vpc.png) · [NAT: source address before and after the router](4_Network_Layer_Addressing/18_nat_before_and_after.png) · [The NAT/PAT translation table](4_Network_Layer_Addressing/21_pat_translation_table.png) · [DHCP DORA: Discover, Offer, Request, Ack](4_Network_Layer_Addressing/22_dhcp_dora.png) · [Longest prefix match and the default route](4_Network_Layer_Addressing/25_longest_prefix_match.png) · [VPC with IGW, NAT gateway, public and private subnets](4_Network_Layer_Addressing/26_vpc_igw_and_nat_gateway.png) · [Public vs private subnet route table](4_Network_Layer_Addressing/27_public_vs_private_route_table.png) · [ping: echo request and echo reply](4_Network_Layer_Addressing/29_ping_echo_request_reply.png) · [Traceroute: the TTL trick](4_Network_Layer_Addressing/30_traceroute_ttl_trick.png)
- **5. Finding the Path — Routing Algorithms and Network Security:** [5-node weighted graph (A to E)](5_Routing_and_Network_Security/02_five_node_weighted_graph.png) · [Dijkstra trace from node A](5_Routing_and_Network_Security/03_dijkstra_trace_from_a.png) · [Bellman-Ford update (distance-vector)](5_Routing_and_Network_Security/04_bellman_ford_update.png) · [Count-to-infinity on A-B-C](5_Routing_and_Network_Security/05_count_to_infinity.png) · [RIP vs OSPF table](5_Routing_and_Network_Security/10_rip_vs_ospf_table.png) · [An AWS VPC route table (local, IGW, VGW)](5_Routing_and_Network_Security/12_aws_vpc_route_table.png) · [Stateless filtering: both directions need rules](5_Routing_and_Network_Security/15_stateless_filtering.png) · [Stateful filtering: return traffic auto-allowed](5_Routing_and_Network_Security/16_stateful_filtering.png) · [Security groups vs NACLs table](5_Routing_and_Network_Security/21_security_group_vs_nacl.png) · [Three-tier VPC with NACLs and security groups](5_Routing_and_Network_Security/22_three_tier_vpc_sg_and_nacl.png) · [VPN: encrypted tunnel across an untrusted network](5_Routing_and_Network_Security/28_vpn_encrypted_tunnel.png)
- **6. The Physical Foundation and Cloud at Scale:** [ARP: broadcast request, unicast reply](6_Link_Physical_and_Cloud_at_Scale/03_arp_request_and_reply.png) · [Ethernet frame: Dst MAC, Src MAC, Type, Payload, FCS](6_Link_Physical_and_Cloud_at_Scale/05_ethernet_frame.png) · [CSMA/CD: listen, transmit, detect, back off](6_Link_Physical_and_Cloud_at_Scale/06_csma_cd.png) · [One packet, two hops: IP fixed, MAC rewritten](6_Link_Physical_and_Cloud_at_Scale/08_same_packet_three_faces.png) · [Switch MAC table: learn, flood, forward](6_Link_Physical_and_Cloud_at_Scale/09_switch_mac_table.png) · [CSMA/CA timeline: sense, backoff, DATA, ACK](6_Link_Physical_and_Cloud_at_Scale/14_csma_ca_timeline.png) · [CRC by hand: XOR division](6_Link_Physical_and_Cloud_at_Scale/17_crc_division_by_hand.png) · [CRC at the receiver: one flipped bit caught](6_Link_Physical_and_Cloud_at_Scale/18_crc_receiver_check.png) · [Bits to signals: voltage levels, light pulses, radio wave](6_Link_Physical_and_Cloud_at_Scale/22_bits_to_signals.png) · [The Shannon-Hartley formula](6_Link_Physical_and_Cloud_at_Scale/24_shannon_hartley_formula.png) · [Shannon capacity: worked example](6_Link_Physical_and_Cloud_at_Scale/25_shannon_worked_example.png) · [VPC peering (1:1, non-transitive)](6_Link_Physical_and_Cloud_at_Scale/27_vpc_peering.png) · [Transit Gateway: hub and spoke](6_Link_Physical_and_Cloud_at_Scale/29_transit_gateway.png) · [VPC endpoint: with and without](6_Link_Physical_and_Cloud_at_Scale/31_vpc_endpoints.png) · [Site-to-Site VPN: IPsec tunnel over the Internet](6_Link_Physical_and_Cloud_at_Scale/32_site_to_site_vpn.png) · [CloudFront: origin and edge locations](6_Link_Physical_and_Cloud_at_Scale/35_cloudfront_edges_and_origin.png) · [One HTTPS request: the whole course](6_Link_Physical_and_Cloud_at_Scale/36_one_https_request.png)

## 3. Reliable Delivery — Transport Layer and Load Balancing

### Encapsulation: data, segment, datagram, frame, bits
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 4](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=4)

![Encapsulation: data, segment, datagram, frame, bits](3_Transport_Layer/01_encapsulation_down_the_stack.png)

### Socket = IP address + port
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 8](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=8)

![Socket = IP address + port](3_Transport_Layer/02_socket_ip_plus_port.png)

### Multiplexing at the sender
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 9](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=9)

![Multiplexing at the sender](3_Transport_Layer/03_multiplexing_sender.png)

### Demultiplexing at the receiver
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 10](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=10)

![Demultiplexing at the receiver](3_Transport_Layer/04_demultiplexing_receiver.png)

### ★ UDP segment and its 8-byte header
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 14](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=14)

![UDP segment and its 8-byte header](3_Transport_Layer/05_udp_segment_header.png)

### DNS lookup: resolver, root, TLD, authoritative
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 15](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=15)

![DNS lookup: resolver, root, TLD, authoritative](3_Transport_Layer/06_dns_lookup_recap.png)

### ★ TCP 3-way handshake (SYN, SYN-ACK, ACK)
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 20](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=20)

![TCP 3-way handshake (SYN, SYN-ACK, ACK)](3_Transport_Layer/07_tcp_three_way_handshake.png)

### TCP connection teardown (FIN, ACK, FIN, ACK)
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 21](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=21)

![TCP connection teardown (FIN, ACK, FIN, ACK)](3_Transport_Layer/08_tcp_connection_teardown.png)

### ★ TCP segment header
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 24](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=24)

![TCP segment header](3_Transport_Layer/09_tcp_segment_header.png)

### UDP vs TCP: no handshake vs handshake
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 26](../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=26)

![UDP vs TCP: no handshake vs handshake](3_Transport_Layer/10_udp_vs_tcp_exchange.png)

### Checksum: sender's sum and receiver's all-1s check
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 10](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=10)

![Checksum: sender's sum and receiver's all-1s check](3_Transport_Layer/11_checksum_verification.png)

### Round trip time (RTT) on a ladder diagram
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 11](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=11)

![Round trip time (RTT) on a ladder diagram](3_Transport_Layer/12_round_trip_time.png)

### Stop-and-wait: one packet, one ACK
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 15](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=15)

![Stop-and-wait: one packet, one ACK](3_Transport_Layer/13_stop_and_wait_flow.png)

### ★ Stop-and-wait timing and utilization
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 16](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=16)

![Stop-and-wait timing and utilization](3_Transport_Layer/14_stop_and_wait_utilization.png)

### ★ Sliding window: initial window and window slides
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 17](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=17)

![Sliding window: initial window and window slides](3_Transport_Layer/15_sliding_window.png)

### ★ Zero window: advertisement and window probes
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 20](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=20)

![Zero window: advertisement and window probes](3_Transport_Layer/16_zero_window.png)

### ★ Go-Back-N protocol flow
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 22](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=22)

![Go-Back-N protocol flow](3_Transport_Layer/17_go_back_n.png)

### ★ Selective Repeat: only the damaged frame is resent
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 24](../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=24)

![Selective Repeat: only the damaged frame is resent](3_Transport_Layer/18_selective_repeat.png)

### Congestion window (cwnd) over the sequence numbers
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 8](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=8)

![Congestion window (cwnd) over the sequence numbers](3_Transport_Layer/19_congestion_window.png)

### Lost ACK and premature timeout
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 9](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=9)

![Lost ACK and premature timeout](3_Transport_Layer/20_lost_ack_and_premature_timeout.png)

### ★ Congestion control: slow start, avoidance, detection
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 10](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=10)

![Congestion control: slow start, avoidance, detection](3_Transport_Layer/21_congestion_control_phases.png)

### ★ Slow start: 1, 2, 4 segments per RTT
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 12](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=12)

![Slow start: 1, 2, 4 segments per RTT](3_Transport_Layer/22_slow_start_doubling.png)

### cwnd graph: slow start ends at ssthresh
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 13](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=13)

![cwnd graph: slow start ends at ssthresh](3_Transport_Layer/23_slow_start_until_ssthresh.png)

### ★ Slow start phase then congestion avoidance phase
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 14](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=14)

![Slow start phase then congestion avoidance phase](3_Transport_Layer/24_slow_start_and_congestion_avoidance.png)

### ★ The TCP sawtooth (AIMD)
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 16](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=16)

![The TCP sawtooth (AIMD)](3_Transport_Layer/25_tcp_sawtooth_aimd.png)

### Fast retransmit on three duplicate ACKs
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 18](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=18)

![Fast retransmit on three duplicate ACKs](3_Transport_Layer/26_fast_retransmit.png)

### Fast recovery
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 19](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=19)

![Fast recovery](3_Transport_Layer/27_fast_recovery.png)

### cwnd per RTT: worked table
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 20](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=20)

![cwnd per RTT: worked table](3_Transport_Layer/28_fast_recovery_cwnd_table.png)

### TCP CUBIC vs classic AIMD
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 21](../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=21)

![TCP CUBIC vs classic AIMD](3_Transport_Layer/29_tcp_cubic.png)

### ★ Load balancer: users, LB, servers
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 5](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=5)

![Load balancer: users, LB, servers](3_Transport_Layer/30_load_balancer.png)

### ★ How an NLB forwards traffic (4-tuple, Layer 4)
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 8](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=8)

![How an NLB forwards traffic (4-tuple, Layer 4)](3_Transport_Layer/31_nlb_forwarding.png)

### ALB path routing vs NLB forward-all
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 10](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=10)

![ALB path routing vs NLB forward-all](3_Transport_Layer/32_alb_vs_nlb_paths.png)

### TLS termination at the ALB
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 12](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=12)

![TLS termination at the ALB](3_Transport_Layer/33_tls_termination.png)

### NLB vs ALB comparison table
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 13](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=13)

![NLB vs ALB comparison table](3_Transport_Layer/34_nlb_vs_alb_table.png)

### ★ Health checks: healthy and unhealthy target
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 16](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=16)

![Health checks: healthy and unhealthy target](3_Transport_Layer/35_health_checks.png)

### Automatic removal of a failed server
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 17](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=17)

![Automatic removal of a failed server](3_Transport_Layer/36_self_healing.png)

### ALB in a VPC across two AZs
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 19](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=19)

![ALB in a VPC across two AZs](3_Transport_Layer/37_alb_across_two_azs.png)

### Availability Zones inside a region
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 22](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=22)

![Availability Zones inside a region](3_Transport_Layer/38_availability_zones.png)

### ★ High availability: ELB, Auto Scaling, Multi-AZ
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 25](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=25)

![High availability: ELB, Auto Scaling, Multi-AZ](3_Transport_Layer/39_high_availability_multi_az.png)

### Global, regional and zonal load balancers
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 26](../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=26)

![Global, regional and zonal load balancers](3_Transport_Layer/40_final_load_balancing_architecture.png)

## 4. Addressing the World — IP, Subnetting and Cloud Network Design

### IPv4 address: four octets in binary
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 8](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=8)

![IPv4 address: four octets in binary](4_Network_Layer_Addressing/01_ipv4_octets_in_binary.png)

### IPv4 classes A, B, C: network ID and host ID
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 11](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=11)

![IPv4 classes A, B, C: network ID and host ID](4_Network_Layer_Addressing/02_ipv4_classes_a_b_c.png)

### CIDR notation and the binary mask
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 17](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=17)

![CIDR notation and the binary mask](4_Network_Layer_Addressing/03_cidr_notation.png)

### ★ CIDR /24: network bits, host bits, usable hosts
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 18](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=18)

![CIDR /24: network bits, host bits, usable hosts](4_Network_Layer_Addressing/04_cidr_network_and_host_bits.png)

### CIDR examples table (/8 to /32)
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 19](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=19)

![CIDR examples table (/8 to /32)](4_Network_Layer_Addressing/05_cidr_examples_table.png)

### ★ Sizing a subnet for 500 devices (/23)
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 20](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=20)

![Sizing a subnet for 500 devices (/23)](4_Network_Layer_Addressing/06_subnet_for_500_devices.png)

### RFC 1918 private ranges
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 22](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=22)

![RFC 1918 private ranges](4_Network_Layer_Addressing/07_private_address_ranges.png)

### ★ VPC CIDR block carved into subnets
- [ ] drawn from memory · source: [Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR, slide 23](../notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf#page=23)

![VPC CIDR block carved into subnets](4_Network_Layer_Addressing/08_vpc_cidr_block_and_subnets.png)

### ★ Borrowing host bits
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 6](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=6)

![Borrowing host bits](4_Network_Layer_Addressing/09_borrowing_host_bits.png)

### ★ Magic number: /24 into four /26 blocks
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 7](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=7)

![Magic number: /24 into four /26 blocks](4_Network_Layer_Addressing/10_magic_number_four_slash_26.png)

### ★ Network, usable range, broadcast table
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 8](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=8)

![Network, usable range, broadcast table](4_Network_Layer_Addressing/11_network_range_broadcast_table.png)

### ★ Public vs private subnet with route tables and IGW
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 10](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=10)

![Public vs private subnet with route tables and IGW](4_Network_Layer_Addressing/12_public_vs_private_subnets.png)

### ★ 3-tier VPC: web, app, database
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 12](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=12)

![3-tier VPC: web, app, database](4_Network_Layer_Addressing/13_three_tier_vpc.png)

### Public entry, private data
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 13](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=13)

![Public entry, private data](4_Network_Layer_Addressing/14_public_entry_private_data.png)

### Subnets duplicated across two AZs
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 14](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=14)

![Subnets duplicated across two AZs](4_Network_Layer_Addressing/15_subnets_across_two_azs.png)

### The 5 reserved IPs in an AWS subnet
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 16](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=16)

![The 5 reserved IPs in an AWS subnet](4_Network_Layer_Addressing/16_aws_five_reserved_ips.png)

### AWS subnet rules: no overlap, fit inside the VPC
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 20](../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=20)

![AWS subnet rules: no overlap, fit inside the VPC](4_Network_Layer_Addressing/17_aws_subnet_rules.png)

### ★ NAT: source address before and after the router
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 6](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=6)

![NAT: source address before and after the router](4_Network_Layer_Addressing/18_nat_before_and_after.png)

### Many devices behind one public IP
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 7](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=7)

![Many devices behind one public IP](4_Network_Layer_Addressing/19_many_devices_one_public_ip.png)

### PAT: one public IP, a unique port per host
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 9](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=9)

![PAT: one public IP, a unique port per host](4_Network_Layer_Addressing/20_pat_unique_ports.png)

### ★ The NAT/PAT translation table
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 10](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=10)

![The NAT/PAT translation table](4_Network_Layer_Addressing/21_pat_translation_table.png)

### ★ DHCP DORA: Discover, Offer, Request, Ack
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 15](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=15)

![DHCP DORA: Discover, Offer, Request, Ack](4_Network_Layer_Addressing/22_dhcp_dora.png)

### DORA on the wire: sources and broadcasts
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 16](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=16)

![DORA on the wire: sources and broadcasts](4_Network_Layer_Addressing/23_dhcp_dora_on_the_wire.png)

### A route table: destination prefix to next hop
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 18](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=18)

![A route table: destination prefix to next hop](4_Network_Layer_Addressing/24_route_table.png)

### ★ Longest prefix match and the default route
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 19](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=19)

![Longest prefix match and the default route](4_Network_Layer_Addressing/25_longest_prefix_match.png)

### ★ VPC with IGW, NAT gateway, public and private subnets
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 21](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=21)

![VPC with IGW, NAT gateway, public and private subnets](4_Network_Layer_Addressing/26_vpc_igw_and_nat_gateway.png)

### ★ Public vs private subnet route table
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 26](../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=26)

![Public vs private subnet route table](4_Network_Layer_Addressing/27_public_vs_private_route_table.png)

### ICMP message inside an IP datagram
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 5](../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=5)

![ICMP message inside an IP datagram](4_Network_Layer_Addressing/28_icmp_inside_ip_datagram.png)

### ★ ping: echo request and echo reply
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 7](../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=7)

![ping: echo request and echo reply](4_Network_Layer_Addressing/29_ping_echo_request_reply.png)

### ★ Traceroute: the TTL trick
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 9](../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=9)

![Traceroute: the TTL trick](4_Network_Layer_Addressing/30_traceroute_ttl_trick.png)

### IPv6 address: 8 groups, 128 bits
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 15](../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=15)

![IPv6 address: 8 groups, 128 bits](4_Network_Layer_Addressing/31_ipv6_128_bits.png)

### IPv6 shortening with ::
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 16](../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=16)

![IPv6 shortening with ::](4_Network_Layer_Addressing/32_ipv6_double_colon.png)

### Dual-stack host (IPv4 + IPv6)
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 18](../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=18)

![Dual-stack host (IPv4 + IPv6)](4_Network_Layer_Addressing/33_dual_stack_host.png)

## 5. Finding the Path — Routing Algorithms and Network Security

### A router and its routing table
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 3](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=3)

![A router and its routing table](5_Routing_and_Network_Security/01_router_and_routing_table.png)

### ★ 5-node weighted graph (A to E)
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 4](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=4)

![5-node weighted graph (A to E)](5_Routing_and_Network_Security/02_five_node_weighted_graph.png)

### ★ Dijkstra trace from node A
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 8](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=8)

![Dijkstra trace from node A](5_Routing_and_Network_Security/03_dijkstra_trace_from_a.png)

### ★ Bellman-Ford update (distance-vector)
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 10](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=10)

![Bellman-Ford update (distance-vector)](5_Routing_and_Network_Security/04_bellman_ford_update.png)

### ★ Count-to-infinity on A-B-C
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 11](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=11)

![Count-to-infinity on A-B-C](5_Routing_and_Network_Security/05_count_to_infinity.png)

### Split horizon and poisoned reverse
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 12](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=12)

![Split horizon and poisoned reverse](5_Routing_and_Network_Security/06_split_horizon_poisoned_reverse.png)

### Link-state vs distance-vector table
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 13](../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=13)

![Link-state vs distance-vector table](5_Routing_and_Network_Security/07_link_state_vs_distance_vector.png)

### Interior vs exterior routing
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 6](../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=6)

![Interior vs exterior routing](5_Routing_and_Network_Security/08_interior_vs_exterior_routing.png)

### OSPF picks lower cost, not fewer hops
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 8](../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=8)

![OSPF picks lower cost, not fewer hops](5_Routing_and_Network_Security/09_ospf_cost_vs_hops.png)

### ★ RIP vs OSPF table
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 9](../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=9)

![RIP vs OSPF table](5_Routing_and_Network_Security/10_rip_vs_ospf_table.png)

### Autonomous systems and BGP between them
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 11](../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=11)

![Autonomous systems and BGP between them](5_Routing_and_Network_Security/11_bgp_autonomous_systems.png)

### ★ An AWS VPC route table (local, IGW, VGW)
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 14](../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=14)

![An AWS VPC route table (local, IGW, VGW)](5_Routing_and_Network_Security/12_aws_vpc_route_table.png)

### On-prem to VPC: BGP over VPN / Direct Connect
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 15](../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=15)

![On-prem to VPC: BGP over VPN / Direct Connect](5_Routing_and_Network_Security/13_bgp_over_vpn_direct_connect.png)

### The firewall 5-tuple
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 4](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=4)

![The firewall 5-tuple](5_Routing_and_Network_Security/14_firewall_five_tuple.png)

### ★ Stateless filtering: both directions need rules
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 7](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=7)

![Stateless filtering: both directions need rules](5_Routing_and_Network_Security/15_stateless_filtering.png)

### ★ Stateful filtering: return traffic auto-allowed
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 8](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=8)

![Stateful filtering: return traffic auto-allowed](5_Routing_and_Network_Security/16_stateful_filtering.png)

### Security group: one guard per instance
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 11](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=11)

![Security group: one guard per instance](5_Routing_and_Network_Security/17_security_group.png)

### Security groups chained: web-SG, app-SG, db-SG
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 12](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=12)

![Security groups chained: web-SG, app-SG, db-SG](5_Routing_and_Network_Security/18_sg_referencing_sg.png)

### NACL: gate guard for the whole subnet
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 13](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=13)

![NACL: gate guard for the whole subnet](5_Routing_and_Network_Security/19_nacl.png)

### The ephemeral port gotcha (NACL return rule)
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 14](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=14)

![The ephemeral port gotcha (NACL return rule)](5_Routing_and_Network_Security/20_ephemeral_port_gotcha.png)

### ★ Security groups vs NACLs table
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 15](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=15)

![Security groups vs NACLs table](5_Routing_and_Network_Security/21_security_group_vs_nacl.png)

### ★ Three-tier VPC with NACLs and security groups
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 17](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=17)

![Three-tier VPC with NACLs and security groups](5_Routing_and_Network_Security/22_three_tier_vpc_sg_and_nacl.png)

### Least-privilege SG and NACL rules per tier
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 18](../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=18)

![Least-privilege SG and NACL rules per tier](5_Routing_and_Network_Security/23_least_privilege_rules.png)

### Man-in-the-middle attack flow
- [ ] drawn from memory · source: [Lecture_21_Lecture_20_Network_Security_II, slide 5](../notes/Lecture_21_Lecture_20_Network_Security_II.pdf#page=5)

![Man-in-the-middle attack flow](5_Routing_and_Network_Security/24_man_in_the_middle.png)

### DNS spoofing flow
- [ ] drawn from memory · source: [Lecture_21_Lecture_20_Network_Security_II, slide 6](../notes/Lecture_21_Lecture_20_Network_Security_II.pdf#page=6)

![DNS spoofing flow](5_Routing_and_Network_Security/25_dns_spoofing.png)

### DDoS: fake traffic blocks real users
- [ ] drawn from memory · source: [Lecture_21_Lecture_20_Network_Security_II, slide 7](../notes/Lecture_21_Lecture_20_Network_Security_II.pdf#page=7)

![DDoS: fake traffic blocks real users](5_Routing_and_Network_Security/26_ddos.png)

### Attack, trust exploited, countermeasure table
- [ ] drawn from memory · source: [Lecture_21_Lecture_20_Network_Security_II, slide 8](../notes/Lecture_21_Lecture_20_Network_Security_II.pdf#page=8)

![Attack, trust exploited, countermeasure table](5_Routing_and_Network_Security/27_attack_trust_countermeasure.png)

### ★ VPN: encrypted tunnel across an untrusted network
- [ ] drawn from memory · source: [Lecture_21_Lecture_20_Network_Security_II, slide 11](../notes/Lecture_21_Lecture_20_Network_Security_II.pdf#page=11)

![VPN: encrypted tunnel across an untrusted network](5_Routing_and_Network_Security/28_vpn_encrypted_tunnel.png)

### Layered defence: Shield, WAF, ACM + TLS, SG + NACL
- [ ] drawn from memory · source: [Lecture_21_Lecture_20_Network_Security_II, slide 20](../notes/Lecture_21_Lecture_20_Network_Security_II.pdf#page=20)

![Layered defence: Shield, WAF, ACM + TLS, SG + NACL](5_Routing_and_Network_Security/29_layered_defence.png)

## 6. The Physical Foundation and Cloud at Scale

### IP address vs MAC address table
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 6](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=6)

![IP address vs MAC address table](6_Link_Physical_and_Cloud_at_Scale/01_ip_vs_mac_table.png)

### IP datagram inside an Ethernet frame
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 7](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=7)

![IP datagram inside an Ethernet frame](6_Link_Physical_and_Cloud_at_Scale/02_ip_datagram_inside_ethernet_frame.png)

### ★ ARP: broadcast request, unicast reply
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 9](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=9)

![ARP: broadcast request, unicast reply](6_Link_Physical_and_Cloud_at_Scale/03_arp_request_and_reply.png)

### ARP cache before and after a ping
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 10](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=10)

![ARP cache before and after a ping](6_Link_Physical_and_Cloud_at_Scale/04_arp_cache_before_and_after.png)

### ★ Ethernet frame: Dst MAC, Src MAC, Type, Payload, FCS
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 13](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=13)

![Ethernet frame: Dst MAC, Src MAC, Type, Payload, FCS](6_Link_Physical_and_Cloud_at_Scale/05_ethernet_frame.png)

### ★ CSMA/CD: listen, transmit, detect, back off
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 15](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=15)

![CSMA/CD: listen, transmit, detect, back off](6_Link_Physical_and_Cloud_at_Scale/06_csma_cd.png)

### Hub vs switch: collision domains
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 16](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=16)

![Hub vs switch: collision domains](6_Link_Physical_and_Cloud_at_Scale/07_hub_vs_switch_collision_domains.png)

### ★ One packet, two hops: IP fixed, MAC rewritten
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 18](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=18)

![One packet, two hops: IP fixed, MAC rewritten](6_Link_Physical_and_Cloud_at_Scale/08_same_packet_three_faces.png)

### ★ Switch MAC table: learn, flood, forward
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 19](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=19)

![Switch MAC table: learn, flood, forward](6_Link_Physical_and_Cloud_at_Scale/09_switch_mac_table.png)

### ARP spoofing
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 20](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=20)

![ARP spoofing](6_Link_Physical_and_Cloud_at_Scale/10_arp_spoofing.png)

### Laptop, Router 1, Router 2, Server: IP tag vs MAC tags
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 22](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=22)

![Laptop, Router 1, Router 2, Server: IP tag vs MAC tags](6_Link_Physical_and_Cloud_at_Scale/11_ip_tag_and_mac_tag_per_hop.png)

### VLANs: one switch, two broadcast domains
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 26](../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=26)

![VLANs: one switch, two broadcast domains](6_Link_Physical_and_Cloud_at_Scale/12_vlans.png)

### Wire (CSMA/CD, detect) vs air (CSMA/CA, avoid)
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 5](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=5)

![Wire (CSMA/CD, detect) vs air (CSMA/CA, avoid)](6_Link_Physical_and_Cloud_at_Scale/13_csma_cd_vs_csma_ca.png)

### ★ CSMA/CA timeline: sense, backoff, DATA, ACK
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 6](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=6)

![CSMA/CA timeline: sense, backoff, DATA, ACK](6_Link_Physical_and_Cloud_at_Scale/14_csma_ca_timeline.png)

### CSMA/CA: collision, no ACK, new backoff, retry
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 8](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=8)

![CSMA/CA: collision, no ACK, new backoff, retry](6_Link_Physical_and_Cloud_at_Scale/15_csma_ca_no_ack_retry.png)

### Parity vs checksum vs CRC
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 14](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=14)

![Parity vs checksum vs CRC](6_Link_Physical_and_Cloud_at_Scale/16_parity_checksum_crc.png)

### ★ CRC by hand: XOR division
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 15](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=15)

![CRC by hand: XOR division](6_Link_Physical_and_Cloud_at_Scale/17_crc_division_by_hand.png)

### ★ CRC at the receiver: one flipped bit caught
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 16](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=16)

![CRC at the receiver: one flipped bit caught](6_Link_Physical_and_Cloud_at_Scale/18_crc_receiver_check.png)

### The frame assembled: FCS = CRC
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 17](../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=17)

![The frame assembled: FCS = CRC](6_Link_Physical_and_Cloud_at_Scale/19_frame_with_fcs.png)

### The four transmission media
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 5](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=5)

![The four transmission media](6_Link_Physical_and_Cloud_at_Scale/20_four_transmission_media.png)

### Transmission media compared
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 6](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=6)

![Transmission media compared](6_Link_Physical_and_Cloud_at_Scale/21_media_compared_table.png)

### ★ Bits to signals: voltage levels, light pulses, radio wave
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 9](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=9)

![Bits to signals: voltage levels, light pulses, radio wave](6_Link_Physical_and_Cloud_at_Scale/22_bits_to_signals.png)

### Attenuation, noise, distortion
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 10](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=10)

![Attenuation, noise, distortion](6_Link_Physical_and_Cloud_at_Scale/23_attenuation_noise_distortion.png)

### ★ The Shannon-Hartley formula
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 12](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=12)

![The Shannon-Hartley formula](6_Link_Physical_and_Cloud_at_Scale/24_shannon_hartley_formula.png)

### ★ Shannon capacity: worked example
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 13](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=13)

![Shannon capacity: worked example](6_Link_Physical_and_Cloud_at_Scale/25_shannon_worked_example.png)

### Regions, AZs and undersea fibre
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 17](../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=17)

![Regions, AZs and undersea fibre](6_Link_Physical_and_Cloud_at_Scale/26_regions_azs_and_undersea_fibre.png)

### ★ VPC peering (1:1, non-transitive)
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 4](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=4)

![VPC peering (1:1, non-transitive)](6_Link_Physical_and_Cloud_at_Scale/27_vpc_peering.png)

### Full-mesh peering: n(n-1)/2 connections
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 5](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=5)

![Full-mesh peering: n(n-1)/2 connections](6_Link_Physical_and_Cloud_at_Scale/28_peering_connection_count.png)

### ★ Transit Gateway: hub and spoke
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 7](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=7)

![Transit Gateway: hub and spoke](6_Link_Physical_and_Cloud_at_Scale/29_transit_gateway.png)

### Peering vs Transit Gateway
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 8](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=8)

![Peering vs Transit Gateway](6_Link_Physical_and_Cloud_at_Scale/30_peering_vs_transit_gateway.png)

### ★ VPC endpoint: with and without
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 11](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=11)

![VPC endpoint: with and without](6_Link_Physical_and_Cloud_at_Scale/31_vpc_endpoints.png)

### ★ Site-to-Site VPN: IPsec tunnel over the Internet
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 13](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=13)

![Site-to-Site VPN: IPsec tunnel over the Internet](6_Link_Physical_and_Cloud_at_Scale/32_site_to_site_vpn.png)

### Direct Connect: dedicated fibre
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 14](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=14)

![Direct Connect: dedicated fibre](6_Link_Physical_and_Cloud_at_Scale/33_direct_connect.png)

### VPN vs Direct Connect
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 15](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=15)

![VPN vs Direct Connect](6_Link_Physical_and_Cloud_at_Scale/34_vpn_vs_direct_connect.png)

### ★ CloudFront: origin and edge locations
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 17](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=17)

![CloudFront: origin and edge locations](6_Link_Physical_and_Cloud_at_Scale/35_cloudfront_edges_and_origin.png)

### ★ One HTTPS request: the whole course
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 19](../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=19)

![One HTTPS request: the whole course](6_Link_Physical_and_Cloud_at_Scale/36_one_https_request.png)
