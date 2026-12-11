# The important diagrams

The short list out of the [[diagrams/README|full set of 138]]: the top 20 in the order the End Sem favours them (see [[CN_Study_Priority]]), then 12 more that would leave a gap if skipped.

Tick the box once you can redraw the diagram from memory.

## Top 20

### 1. Magic number: /24 into four /26 blocks
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 7](../../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=7)
- Subnetting. The block bar: 256 - mask = block size, then the network addresses jump by it (.0, .64, .128, .192).

![Magic number: /24 into four /26 blocks](01_magic_number_four_slash_26.png)

### 2. Network, usable range, broadcast table
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 8](../../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=8)
- Subnetting. The table every subnetting answer ends with: network, first-last usable host, broadcast for each subnet.

![Network, usable range, broadcast table](02_network_range_broadcast_table.png)

### 3. Public vs private subnet with route tables and IGW
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 10](../../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=10)
- VPC design. One VPC box, a public and a private subnet, each with its route table; only the public one has 0.0.0.0/0 to the IGW.

![Public vs private subnet with route tables and IGW](03_public_vs_private_subnets.png)

### 4. 3-tier VPC: web, app, database
- [ ] drawn from memory · source: [Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC, slide 12](../../notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf#page=12)
- VPC design. Web tier in a public subnet, app and database tiers in private subnets, IGW on top, one route table per tier.

![3-tier VPC: web, app, database](04_three_tier_vpc.png)

### 5. ARP: broadcast request, unicast reply
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 9](../../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=9)
- Host, switch, router. Broadcast "Who has 10.0.0.1?" to every host, unicast reply with the MAC. The gateway's MAC is what a host asks for when the destination is off-subnet.

![ARP: broadcast request, unicast reply](05_arp_request_and_reply.png)

### 6. Switch MAC table: learn, flood, forward
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 19](../../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=19)
- Switching. The port-to-MAC table: learn from the source MAC, flood when the destination is unknown, forward when it is known.

![Switch MAC table: learn, flood, forward](06_switch_mac_table.png)

### 7. One packet, two hops: IP fixed, MAC rewritten
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 18](../../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=18)
- One packet, several links. Source and destination IP stay the same end to end; source and destination MAC are rewritten on every hop.

![One packet, two hops: IP fixed, MAC rewritten](07_same_packet_three_faces.png)

### 8. 5-node weighted graph (A to E)
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 4](../../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=4)
- Routing. The weighted graph that the Dijkstra and distance-vector tables are built from. Label every edge cost.

![5-node weighted graph (A to E)](08_five_node_weighted_graph.png)

### 9. Dijkstra trace from node A
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 8](../../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=8)
- Routing. The visit order with tentative distances; in the exam, write it as a table with one row per step.

![Dijkstra trace from node A](09_dijkstra_trace_from_a.png)

### 10. Bellman-Ford update (distance-vector)
- [ ] drawn from memory · source: [Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17, slide 10](../../notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf#page=10)
- Routing. D(dest) = min over neighbours of [cost to neighbour + neighbour's distance], with one numeric update.

![Bellman-Ford update (distance-vector)](10_bellman_ford_update.png)

### 11. CRC by hand: XOR division
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 15](../../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=15)
- CRC. Append the zero bits, XOR-divide by the generator, send data + remainder.

![CRC by hand: XOR division](11_crc_division_by_hand.png)

### 12. The Shannon-Hartley formula
- [ ] drawn from memory · source: [Lecture_25_Lecture_23_The_Physical_Layer, slide 12](../../notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf#page=12)
- Physical layer. C = B log2(1 + S/N) with each symbol named and its unit.

![The Shannon-Hartley formula](12_shannon_hartley_formula.png)

### 13. Security groups vs NACLs table
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 15](../../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=15)
- Security. The comparison table: level, stateful or stateless, rule types, evaluation order, return traffic.

![Security groups vs NACLs table](13_security_group_vs_nacl.png)

### 14. Three-tier VPC with NACLs and security groups
- [ ] drawn from memory · source: [Lecture_20_Detailed_network_Security_Lecture_19, slide 17](../../notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf#page=17)
- Security. NACL around each subnet, security group around each instance, and what each tier allows in.

![Three-tier VPC with NACLs and security groups](14_three_tier_vpc_sg_and_nacl.png)

### 15. The NAT/PAT translation table
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 10](../../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=10)
- NAT/PAT. Inside IP:port, outside IP:port, destination. Two hosts may reuse an inside port; the outside port is what tells replies apart.

![The NAT/PAT translation table](15_pat_translation_table.png)

### 16. DHCP DORA: Discover, Offer, Request, Ack
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 15](../../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=15)
- DHCP. Discover, Offer, Request, Ack as four arrows between client and server; Discover and Request are broadcasts.

![DHCP DORA: Discover, Offer, Request, Ack](16_dhcp_dora.png)

### 17. Sliding window: initial window and window slides
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 17](../../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=17)
- Flow control. The numbered packet strip with the window box, drawn before and after it slides.

![Sliding window: initial window and window slides](17_sliding_window.png)

### 18. Slow start phase then congestion avoidance phase
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 14](../../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=14)
- Congestion control. cwnd against time: exponential up to ssthresh, then linear.

![Slow start phase then congestion avoidance phase](18_slow_start_and_congestion_avoidance.png)

### 19. Selective Repeat: only the damaged frame is resent
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 24](../../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=24)
- Reliable transfer. Sender and receiver timelines; only the damaged frame is resent. Draw Go-Back-N next to it.

![Selective Repeat: only the damaged frame is resent](19_selective_repeat.png)

### 20. TCP 3-way handshake (SYN, SYN-ACK, ACK)
- [ ] drawn from memory · source: [Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne, slide 20](../../notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf#page=20)
- TCP. SYN, SYN-ACK, ACK between client and server; add the sequence and acknowledgment numbers.

![TCP 3-way handshake (SYN, SYN-ACK, ACK)](20_tcp_three_way_handshake.png)

## Also essential

### 21. Go-Back-N protocol flow
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 22](../../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=22)
- The partner of Selective Repeat: one loss, then that frame and everything after it are resent. The picture on the slide is small; use it for the sequence of phases.

![Go-Back-N protocol flow](21_go_back_n.png)

### 22. Zero window: advertisement and window probes
- [ ] drawn from memory · source: [Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control, slide 20](../../notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf#page=20)
- Receiver buffer full: zero-window advertisement, then window probes from the sender.

![Zero window: advertisement and window probes](22_zero_window.png)

### 23. The TCP sawtooth (AIMD)
- [ ] drawn from memory · source: [Lecture_10_TCP_Congestion_Control_Algorithms, slide 16](../../notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf#page=16)
- AIMD: additive increase, halve on loss. The graph to draw for any "explain congestion control" answer.

![The TCP sawtooth (AIMD)](23_tcp_sawtooth_aimd.png)

### 24. How an NLB forwards traffic (4-tuple, Layer 4)
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 8](../../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=8)
- Client, load balancer, target group with healthy and unhealthy targets, and the 4-tuple the NLB reads.

![How an NLB forwards traffic (4-tuple, Layer 4)](24_nlb_forwarding.png)

### 25. High availability: ELB, Auto Scaling, Multi-AZ
- [ ] drawn from memory · source: [Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H, slide 25](../../notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf#page=25)
- Internet, load balancer, Auto Scaling in two AZs, Multi-AZ database: no single point of failure.

![High availability: ELB, Auto Scaling, Multi-AZ](25_high_availability_multi_az.png)

### 26. Traceroute: the TTL trick
- [ ] drawn from memory · source: [Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6, slide 9](../../notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf#page=9)
- TTL = 1, 2, 3: each router that drops the packet answers with ICMP Time Exceeded.

![Traceroute: the TTL trick](26_traceroute_ttl_trick.png)

### 27. VPC with IGW, NAT gateway, public and private subnets
- [ ] drawn from memory · source: [Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing, slide 21](../../notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf#page=21)
- IGW on the VPC, NAT gateway inside a public subnet, private subnets routed out through it.

![VPC with IGW, NAT gateway, public and private subnets](27_vpc_igw_and_nat_gateway.png)

### 28. RIP vs OSPF table
- [ ] drawn from memory · source: [Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18, slide 9](../../notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf#page=9)
- Distance-vector vs link-state, hop count vs cost, slow vs fast convergence.

![RIP vs OSPF table](28_rip_vs_ospf_table.png)

### 29. CSMA/CD: listen, transmit, detect, back off
- [ ] drawn from memory · source: [Lecture_23_Lecture_21_The_Data_Link_Layer, slide 15](../../notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf#page=15)
- The four steps on a shared wire and the collision between Host A and Host B.

![CSMA/CD: listen, transmit, detect, back off](29_csma_cd.png)

### 30. CSMA/CA timeline: sense, backoff, DATA, ACK
- [ ] drawn from memory · source: [Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors, slide 6](../../notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf#page=6)
- Two stations: sense idle, random backoff, frozen countdown, DATA, ACK.

![CSMA/CA timeline: sense, backoff, DATA, ACK](30_csma_ca_timeline.png)

### 31. Transit Gateway: hub and spoke
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 7](../../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=7)
- Hub and spoke: N attachments instead of n(n-1)/2 peering links. Draw a peering mesh beside it.

![Transit Gateway: hub and spoke](31_transit_gateway.png)

### 32. One HTTPS request: the whole course
- [ ] drawn from memory · source: [Lecture_26_Lecture_24_Cloud_at_Scale, slide 19](../../notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf#page=19)
- The end-to-end trace: DNS, CloudFront edge, TCP, TLS, ALB, SG/NACL, EC2, IP + Ethernet.

![One HTTPS request: the whole course](32_one_https_request.png)
