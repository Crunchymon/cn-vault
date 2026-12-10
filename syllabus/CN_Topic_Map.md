# CN — Topic Map (Topics → Sub-topics → Concepts)

Computer Networks (CN - E + CN Lab - E), 2024 batch, Semester 5, 2026-27. A blended course: every concept is taught traditionally and through its AWS equivalent.

**See also:** [[CN_Study_Priority]], which says what to study first.

**How to read this**
- `##` **Topic** = course module (the six blocks of the handbook's Programme Outline)
- `###` **Sub-topic** = lecture-level unit (one or two portal lectures each)
- bullets = **Concepts** (handbook wording, filled out with what the slides, quizzes, contests and labs actually cover)
- The italic line under each sub-topic says where to study and practise it:
  - **Lec** = CN - E lecture number on the portal (each number links to that lecture's page); **Lab** = CN Lab - E lecture number
  - **Notes** = files in `../notes/`. `Lecture_01`–`Lecture_07` are whiteboard notes. From `Lecture_08` on, the files are the instructor's slide decks, which use their own numbering (e.g. "Lecture_14_Lecture_15" is the instructor's lecture 15) and are often attached one portal lecture early or late, so this map links each deck by topic. [[notes/1 2.pdf|1 2.pdf]] is your own 485-slide compilation of the decks for Topics 1–4.3 (intro through NAT/PAT/DHCP); it's a good single file for pre-mid-sem revision.
  - **Exams** = which exam syllabus includes it: C1 = Contest 1, RC = Re-contest, MS = Mid Sem, C2 = Contest 2, ES = End Sem only (nothing on the portal tests it yet)
  - **Practice** = files in `../quizzes/`, `../contests/`, `../assignments/`. Each of those files also links back to the original question on the portal.

**Sources:** [[syllabus/CN_Syllabus|CN_Syllabus.md]] (handbook outline; [[syllabus/CN_Syllabus_Computer_Networks.pdf|PDF]]), lecture titles and notes, and every quiz, contest and assignment question. There is no exam-wise syllabus doc for CN.

**Exam coverage at a glance**

| Exam | Date | Covers |
|---|---|---|
| Contest 1 (MCQ, bonus, 2 subjective, AWS lab) | 3–4 Sep | Topics 1–2 (lectures 1–7), plus ports/demultiplexing (3.1), and a VPC + Security Group build (4.2, 5.3) in the AWS lab |
| Re-contest (comprehension, bonus, subjective) | 15 Sep | Topics 1–2 again, plus load balancing and multi-AZ (3.4) and port filtering (5.3) |
| Mid Sem (quiz, subjective, Packet Tracer bonus) | 13 Oct | Topics 1–3 and 4.1–4.2 (CIDR, subnetting, VPC), plus the Packet Tracer lab skills (4.3, 4.5) in the bonus |
| Contest 2 (Packet Tracer) | 30 Oct | 4.3 and 4.5 only: VLANs, router-on-a-stick, DHCP pools and DNS entries on a router |
| End Sem | upcoming | Whole course (40% of the grade), with the handbook's stated **emphasis on Weeks 7–12** (Topics 4–6) and scenario-based Wireshark and VPC diagram questions |

Exam coverage is inferred: the handbook only says Mid Sem = Weeks 1–6 and End Sem = Weeks 1–12, so the table matches each paper's questions and date against the lecture dates. The Mid Sem actually went past Week 6 into CIDR and subnetting (lectures 12–14).

---

## 1. How Does the Internet Actually Work?

### 1.1 Internet Architecture — Edge, Core and Access Networks
*Lec [1](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/ewnd0gyuzkm7) · Lab [1](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/95sh2ez9y6xn)–[3](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/eiruiqvq85wk) · Notes: [[notes/Lecture_01_Whiteboard.pdf|Lecture_01]] · Exams: C1, MS · Practice: [[quizzes/Quiz_01_Computer_Networks_Revision|Quiz_01]]*
- What the Internet is: a "network of networks" of independently run ISPs joined by shared protocols
- Network edge (hosts, clients, servers) vs network core (routers, ISPs, tier-1 backbones)
- Access networks: home DSL/cable/fibre, cellular, enterprise/campus Ethernet and WiFi, satellite
- The last-mile access link as the usual bottleneck (reel buffers on cellular but not on home WiFi)
- What "the cloud" is: someone else's data centres, reached over this same Internet

### 1.2 Packet vs Circuit Switching — Delay, Loss and Throughput
*Lec [2](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/ccf0o8w9d7uq) · Notes: [[notes/Lecture_02_Whiteboard.pdf|Lecture_02]] · Exams: C1, RC, MS · Practice: [[quizzes/Quiz_02_Circuit_Switching|Quiz_02]], [[contests/CN_MCQ_Contest_1_Batch_E|Contest_1_MCQ]], [[contests/CN_Contest_Sample_MCQ_E|Sample_MCQ]], [[contests/Re_Contest_Bonus_Question_Batch_E|Re_Contest_Bonus]], [[contests/Re_Contest_Comprehension_Batch_E|Re_Contest_Comprehension]], [[contests/Re_contest_Subjective_Batch_E|Re_Contest_Subjective]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]]*
- Circuit switching: reserved end-to-end capacity, constant delay (PSTN voice calls)
- Packet switching: data split into packets and forwarded hop by hop; statistical multiplexing suits bursty traffic
- Statistical sharing improves utilisation but doesn't stop bursts from overflowing queues
- Store-and-forward: a router sends only after the whole packet has arrived
- Four delays: processing, queuing, transmission (L/R) and propagation (d/s)
- Transmission delay per link, e.g. 10,000 bits at 10/2/5 Mbps = 1/5/2 ms
- Propagation delay depends on distance and signal speed, not link rate (GEO satellite ≈ 240 ms one way)
- Queuing delay and packet loss when buffers fill at peak hours
- End-to-end throughput = the slowest (bottleneck) link; upgrading another link doesn't help

### 1.3 Protocol Layers — OSI vs TCP/IP and Encapsulation
*Lec [3](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/l7v4i3qv39fj) · Lab [4](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/b93vimqhk7mm) · Notes: [[notes/Lecture_03_Whiteboard.pdf|Lecture_03]] · Exams: C1, RC, MS · Practice: [[quizzes/Quiz_03_OSI_Model|Quiz_03]], [[contests/CN_Contest_Sample_MCQ_E|Sample_MCQ]], [[contests/CN_Contest_1_Bonus_Question_E|Contest_1_Bonus]], [[contests/CN_Subjective_Contest_1_Batch_E_part2|Contest_1_Subjective_2]], [[contests/Re_Contest_Bonus_Question_Batch_E|Re_Contest_Bonus]], [[contests/Re_contest_Subjective_Batch_E|Re_Contest_Subjective]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]]*
- Why layering: modularity and interoperability; swap WiFi for Ethernet without changing the browser
- OSI 7 layers vs TCP/IP 5 layers (Application → Transport → Network → Link → Physical)
- Presentation (encoding, encryption, compression) and Session (establish, synchronise, resume, close) folded into the TCP/IP application layer
- PDUs: message, segment, datagram, frame, bits
- Encapsulation going down the sender's stack, decapsulation going up the receiver's
- Mapping a symptom to the layer that failed: wrong process (transport), can't reach another network (network/router), indiscriminate local delivery (link/switch), unreadable format (presentation)
- Routers process up to the IP header only; they don't read the HTTP body

### 1.4 Network Devices, Topologies and AWS Global Infrastructure
*Lec [4](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/tqebqof9i1u8) · Lab [6](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/j0ofn03dwes0) · Notes: [[notes/Lecture_04_Whiteboard.pdf|Lecture_04]], [[notes/Lecture_01_Whiteboard.pdf|Lecture_01]] · Exams: C1, RC, MS · Practice: [[contests/CN_Contest_Sample_MCQ_E|Sample_MCQ]], [[contests/CN_MCQ_Contest_1_Batch_E|Contest_1_MCQ]], [[contests/CN_Contest_1_Bonus_Question_E|Contest_1_Bonus]], [[contests/Re_contest_Subjective_Batch_E|Re_Contest_Subjective]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]]*
- Devices and their layers: hub (physical, repeats to all), switch (link, MAC-based forwarding), router (network, between IP networks), firewall, load balancer
- Switch vs router: local delivery inside a LAN vs forwarding between networks
- Topologies: star, mesh, bus, ring, hybrid; choosing one by environment
- AWS Regions, Availability Zones (one or more isolated data centres in a Region) and Edge Locations
- VPC as a software-defined network; subnets live in exactly one AZ

---

## 2. Applications You Use Every Day — HTTP, DNS and the Web

### 2.1 Application Architectures, HTTP and REST APIs
*Lec [5](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/0dbflu0yig4q) · Lab [7](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/r98x71agf4qe)–[9](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/qsn42kpkmhge) · Notes: [[notes/Lecture_05_Whiteboard.pdf|Lecture_05]] · Exams: C1, RC, MS · Practice: [[contests/CN_Contest_Sample_MCQ_E|Sample_MCQ]], [[contests/CN_MCQ_Contest_1_Batch_E|Contest_1_MCQ]], [[contests/Re_Contest_Bonus_Question_Batch_E|Re_Contest_Bonus]], [[contests/Re_Contest_Comprehension_Batch_E|Re_Contest_Comprehension]], [[contests/Re_contest_Subjective_Batch_E|Re_Contest_Subjective]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]]*
- Client-server vs P2P architectures
- APIs and REST: a published contract lets the backend change its internals without breaking clients
- HTTP request/response structure, methods (GET, POST, PUT, DELETE), safe vs state-changing methods
- Headers: Content-Type (what is sent) vs Accept (what the client wants back)
- Status codes: 3xx redirect (301 moved permanently) vs 403 forbidden vs 404 vs 5xx
- HTTP is stateless; cookies and session tokens carry state across requests
- HTTP/1.0 (new connection per object) → HTTP/1.1 (persistent connections, pipelining, ordered responses and head-of-line blocking)
- HTTP/2: binary framing, multiplexed streams on one TCP connection; TCP loss still stalls every stream
- HTTP/3: QUIC over UDP, independent streams
- Lab skills: browser DevTools / web inspect (headers, caching, DOM changes)

### 2.2 Cryptography, TLS/SSL and HTTPS
*Lec [6](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/4uvpim3tvi67) · Notes: [[notes/Lecture_06_Whiteboard.pdf|Lecture_06]], [[notes/Lecture_21_Lecture_20_Network_Security_II.pdf|Lecture_21 Security II]] · Exams: C1, RC, MS · Practice: [[contests/CN_MCQ_Contest_1_Batch_E|Contest_1_MCQ]], [[contests/CN_Contest_Sample_MCQ_E|Sample_MCQ]], [[contests/CN_Subjective_Contest_1_Batch_E|Contest_1_Subjective]], [[contests/Re_Contest_Comprehension_Batch_E|Re_Contest_Comprehension]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]]*
- Security goals: confidentiality, integrity, authentication
- Symmetric encryption and the key-distribution problem
- Asymmetric (public/private key) encryption; key exchange (Diffie-Hellman, RSA)
- Certificates: bind a domain to a public key, signed by a CA; validating the chain to a trusted root
- TLS handshake: certificate check, then shared session keys, then symmetric encryption of data
- How TLS defeats a MITM presenting a fraudulent certificate on public WiFi
- HTTPS = HTTP over TLS; the presentation-layer role of encryption

### 2.3 DNS and Route 53
*Lec [7](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/ed807lqkzlfi)–[9](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/8ftuo7cffirw) · Lab [10](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/ayr8rm14edan) · Notes: [[notes/Lecture_07_Whiteboard.pdf|Lecture_07]] · Exams: C1, RC, MS · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]], [[assignments/Lab_03_CN_Lab_NPT_E|Lab_03]]*
- Why DNS comes first: a name must resolve to an IP before TCP can connect
- Hierarchy: root → TLD → authoritative servers; local/recursive resolver
- Recursive vs iterative resolution (root returns a referral to the .com TLD servers)
- Record types: A, AAAA, CNAME, MX, NS; TTL and caching
- DNS uses port 53, mostly over UDP
- Route 53: hosted zones, A and CNAME records, routing policies (simple, weighted, latency, failover, geolocation)
- Lab skills: Wireshark DNS capture, nslookup; static host entries on a Cisco router

### 2.4 CDNs, Caching and Email Protocols
*Lec [7](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/ed807lqkzlfi), [25](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/35f8w96i48tl) · Notes: [[notes/Lecture_07_Whiteboard.pdf|Lecture_07]], [[notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf|Lecture_26 Cloud at Scale]] · Exams: C1, RC, MS · Practice: [[quizzes/Quiz_04_DNS|Quiz_04]], [[quizzes/Quiz_01_Computer_Networks_Revision|Quiz_01]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]]*
- CDNs and edge servers: content cached close to users
- Cache hit (lower latency and origin load) vs cache miss (object missing or expired)
- Cache-Control max-age sets cache lifetime
- Static content from the edge vs dynamic requests that still go to the origin Region (CloudFront images fast, checkout slow)
- Email: SMTP (server-to-server relay, 25/587), POP3 (download and keep locally, 110/995), IMAP (server-side sync across devices, 143/993)

---

## 3. Reliable Delivery — Transport Layer and Load Balancing

### 3.1 Multiplexing, Ports, UDP and the TCP Connection
*Lec [8](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/fdhbqg3b1lgt), [9](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/8ftuo7cffirw) · Lab [10](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/ayr8rm14edan)–[16](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/yc1alysfl24l) · Notes: [[notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf|Lecture_08 Transport Layer]] · Exams: C1, MS · Practice: [[contests/CN_MCQ_Contest_1_Batch_E|Contest_1_MCQ]], [[contests/CN_Contest_1_Bonus_Question_E|Contest_1_Bonus]], [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]]*
- Transport layer delivers to processes; IP only delivers to hosts
- Ports and sockets; well-known vs ephemeral ports
- Multiplexing at the sender, demultiplexing at the receiver using port numbers
- UDP: connectionless, no handshake, 8-byte header; suits games, live video, DNS
- Why a real-time game should stay on UDP (TCP retransmits stale updates)
- TCP: connection-oriented, reliable, ordered byte stream
- 3-way handshake (SYN, SYN-ACK, ACK) and the FIN/ACK teardown, including half-close
- Sequence and acknowledgement numbers; TCP segment header preview
- Lab skills: Wireshark capture of the handshake, sequence numbers and retransmissions

### 3.2 Reliable Data Transfer and TCP Flow Control
*Lec [9](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/8ftuo7cffirw), [10](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/68gq0al12tl9) · Notes: [[notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf|Lecture_09 RDT & Flow Control]] · Exams: MS · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]]*
- Building reliability over an unreliable network: checksums, ACKs, timeouts, retransmission
- RTT and choosing a timeout
- Stop-and-wait and its poor utilisation
- Sliding window protocols
- Go-Back-N (resend the lost packet and everything after it) vs Selective Repeat (resend only the lost one)
- Handling out-of-order, corrupted and lost segments, and lost ACKs
- Flow control: receiver's advertised window (rwnd); zero-window condition
- Receiver-limited (flow control) vs network-limited (congestion control) transmission

### 3.3 TCP Congestion Control
*Lec [10](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/68gq0al12tl9), [11](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/dxn80a7pinpc) · Notes: [[notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf|Lecture_10 Congestion Control]] · Exams: MS · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]]*
- Why flow control isn't enough: congestion is a network problem, not a receiver problem
- Congestion window (cwnd); effective window = min(cwnd, rwnd)
- Slow start: cwnd doubles each RTT until ssthresh
- Congestion avoidance: +1 MSS per RTT
- AIMD and the sawtooth
- 3 duplicate ACKs → fast retransmit and fast recovery (ssthresh = cwnd = cwnd/2)
- Timeout → ssthresh = cwnd/2, cwnd = 1 MSS
- Tracing cwnd/ssthresh through a sequence of losses
- TCP CUBIC (preview)

### 3.4 Cloud Load Balancing — ALB vs NLB, ELB and High Availability
*Lec [11](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/dxn80a7pinpc) · Notes: [[notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf|Lecture_11 Load Balancing]] · Exams: RC, MS · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]], [[contests/Re_Contest_Comprehension_Batch_E|Re_Contest_Comprehension]], [[contests/Re_contest_Subjective_Batch_E|Re_Contest_Subjective]], [[contests/CN_Contest_1_Bonus_Question_E|Contest_1_Bonus]]*
- What a load balancer does; Elastic Load Balancing
- NLB: Layer 4, TCP/UDP flows, very high throughput, low latency, preserves source IP, static IPs
- ALB: Layer 7, host- and path-based routing (/api/* vs /images/*), TLS termination
- Target groups and health checks; automatic removal of unhealthy targets (self-healing)
- Elasticity and Auto Scaling groups
- Availability Zones and multi-AZ deployment: survive a data-centre failure
- High-availability architecture: DNS → load balancer → target groups → healthy servers across AZs

---

## 4. Addressing the World — IP, Subnetting and Cloud Network Design

### 4.1 IPv4 Addressing — Classful History and CIDR
*Lec [12](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/8hyhb7qz33u8), [13](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/ipppt0287onp) · Notes: [[notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf|Lecture_12 IPv4 & CIDR]] · Exams: MS · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[assignments/Lab_02_Application_Layer|Lab_02]]*
- IPv4 address structure: 32 bits, dotted decimal, network and host parts
- Classful addressing (A, B, C) and why it wasted addresses
- CIDR: prefix length, subnet mask, block size = 2^(32 − prefix)
- Usable hosts = 2^(host bits) − 2 (network and broadcast)
- Prefix from a host count (500 usable → /23; 1000 usable → /22) and from total addresses (1024 → /22, 8192 → /19)
- Number of subnets when splitting a block = 2^(new prefix − old prefix)
- Private address ranges (10/8, 172.16/12, 192.168/16)
- VPCs use the same CIDR math

### 4.2 Subnetting in Practice and AWS VPC Design
*Lec [13](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/ipppt0287onp), [14](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/o8y2ssev53lw) · Lab [21](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/z20q28blyeun), [23](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/eu41qws321q9)–[27](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/vwtxn5ch3vwi) · Notes: [[notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf|Lecture_13 Subnetting & VPC]] · Exams: C1, MS · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]], [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]], [[contests/CN_AWS_lab_Contest_1_Batch_E|Contest_1_AWS_Lab]], [[assignments/Lab_02_Application_Layer|Lab_02]], [[assignments/CN_03_CN_LAB_SG_E|CN_03]], [[contests/CN_Contest_Sample_MCQ_E|Sample_MCQ]]*
- Subnetting = borrowing host bits; the magic-number shortcut
- Network address, usable host range and broadcast address of each subnet (e.g. 192.168.50.0/24 into four /26s)
- Choosing the prefix that fits the hosts without wasting addresses
- Public vs private subnets: public = has a route to an internet gateway
- 3-tier architecture (web, app, database) and duplicating subnets across AZs
- AWS reserves 5 IPs per subnet (a /24 leaves 251); VPC and subnet size limits (/16 to /28)
- Lab skills: build a VPC, subnets in two AZs, an IGW, route tables, a security group and EC2 instances in the AWS Learner Lab, tagged for the grader

### 4.3 NAT, PAT, DHCP and VPC Route Tables
*Lec [15](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/4523hq2o8r4e) · Lab [17](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/nj85k7qqttwf)–[20](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/y20pbopusj8y) · Notes: [[notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf|Lecture_14 NAT, PAT, DHCP]] · Exams: MS, C2 · Practice: [[assignments/CN_01_CN_LAB_DHCP_SectionE|CN_01]], [[assignments/Lab_03_CN_Lab_NPT_E|Lab_03]], [[assignments/Lab_05_CN_LAB_NAT_E|Lab_05]], [[assignments/Lab_06_CN_LAB_NAT_C|Lab_06]], [[assignments/Lab_04_CN_Lab_NPT_E_post|Lab_04]], [[contests/Mid_Sem_BONUS_2024_E|Mid_Sem_Bonus]], [[contests/CN_Contest2_NPT_E|Contest_2_NPT]], [[contests/CN_AWS_lab_Contest_1_Batch_E|Contest_1_AWS_Lab]]*
- Why private hosts need NAT; what NAT rewrites at the border
- PAT: many hosts share one public IP using port numbers; the translation table
- What NAT gains (address reuse, hiding hosts) and breaks (inbound connections, end-to-end principle)
- Static NAT to publish internal servers (`ip nat inside` / `outside`, `ip nat inside source static`)
- DHCP: automatic IP, mask, gateway and DNS; DORA (Discover, Offer, Request, Ack); leases
- DHCP relay with `ip helper-address` for clients on other subnets
- Route tables: destination prefix → next hop; longest match; 0.0.0.0/0 default route
- AWS: IGW for public subnets, NAT Gateway (in a public subnet) for outbound-only private subnets, public vs private route tables (`rt-pub` with 0.0.0.0/0 → IGW, `rt-priv` local only)

### 4.4 ICMP Diagnostics and IPv6
*Lec [16](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/4php3r7n7g9o) · Notes: [[notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf|Lecture_15 ICMP & IPv6]] · Exams: ES · Practice: none yet*
- ICMP: IP's control and error channel (echo request/reply, destination unreachable, time exceeded)
- ping: reachability and RTT
- traceroute: the TTL trick, reading where a path breaks (* * *)
- IPv4 exhaustion; NAT as the patch
- IPv6: 128-bit addresses, hex notation and the :: shortcut, no NAT needed
- Transition: dual stack, tunnelling

### 4.5 Lab — Multi-Segment Campus Networks in Packet Tracer
*Lab [17](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/nj85k7qqttwf)–[20](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/y20pbopusj8y) · Notes: [[notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf|Lecture_14 NAT, PAT, DHCP]] · Exams: MS, C2 · Practice: [[assignments/CN_02_CN_Lab_Router_on_stick_Section_E|CN_02]], [[assignments/Lab_03_CN_Lab_NPT_E|Lab_03]], [[assignments/Lab_04_CN_Lab_NPT_E_post|Lab_04]], [[contests/Mid_Sem_BONUS_2024_E|Mid_Sem_Bonus]], [[contests/CN_Contest2_NPT_E|Contest_2_NPT]], [[assignments/Lab_05_CN_LAB_NAT_E|Lab_05]], [[assignments/Lab_06_CN_LAB_NAT_C|Lab_06]]*
- Router interface IPs and `no shutdown`
- VLANs on a managed switch: create and name VLANs, access ports, the 802.1Q trunk port
- Router-on-a-stick: `encapsulation dot1Q` subinterfaces as each VLAN's gateway (inter-VLAN routing)
- One DHCP pool per segment on the router (network, default-router, dns-server)
- `ip host` DNS entries on the router; static IPs and HTTP pages on servers
- PCs in DHCP mode (`ipconfig`), then verify by browsing across segments
- Discovering commands with `?` in "discovery mode" labs (no commands given)

---

## 5. Finding the Path — Routing Algorithms and Network Security

### 5.1 Routing Algorithms — Dijkstra and Bellman-Ford
*Lec [16](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/4php3r7n7g9o), [17](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/i020nyfayfjo) · Notes: [[notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf|Lecture_16 Dijkstra & Bellman-Ford]] · Exams: ES · Practice: [[assignments/CN_05_OSPF_NPT_E|CN_05]] (OSPF runs Dijkstra)*
- Routing as a shortest-path problem on a weighted graph
- Link state: every router learns the whole map, runs Dijkstra; tracing Dijkstra from a source
- Distance vector: Bellman-Ford update from neighbours only
- Count-to-infinity ("good news travels fast, bad news crawls")
- Split horizon and poisoned reverse
- Link state vs distance vector comparison
- Lab skill: implement Dijkstra in Python

### 5.2 Routing Protocols — RIP, OSPF, BGP and AWS Route Tables
*Lec [18](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/blwep7tqjh84) · Notes: [[notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf|Lecture_19 RIP, OSPF, BGP]] · Exams: ES · Practice: [[assignments/CN_05_OSPF_NPT_E|CN_05]], [[assignments/Lab_05_CN_LAB_NAT_E|Lab_05]]*
- Interior (inside an AS) vs exterior (between ASes) routing; fewer hops ≠ faster
- RIP: distance vector, hop count, 15-hop limit
- OSPF: link state, cost-based, areas (area 0), fast convergence
- RIP vs OSPF comparison
- BGP: path-vector between autonomous systems; policy beats shortest path
- AWS route tables: declarative routes instead of a routing protocol; BGP at the hybrid edge
- Static and default routes (`ip route 0.0.0.0 0.0.0.0 <next hop>`)
- Lab skills: OSPF process 1, area 0 on a full-mesh of four routers in Packet Tracer, with DHCP relay

### 5.3 Firewalls, Security Groups and NACLs
*Lec [19](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/a7l3xs79x0c1) · Lab [21](https://my.newtonschool.co/course/wjk80zs7wsfg/lecture/z20q28blyeun) · Notes: [[notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf|Lecture_20 Security I]] · Exams: C1, RC · Practice: [[assignments/CN_03_CN_LAB_SG_E|CN_03]], [[assignments/CN_04_CN_LAB_NACL_E|CN_04]], [[assignments/Lab_01_Sample_CN_Contest_Coding|Lab_01]], [[contests/CN_AWS_lab_Contest_1_Batch_E|Contest_1_AWS_Lab]], [[contests/Re_Contest_Comprehension_Batch_E|Re_Contest_Comprehension]], [[contests/CN_Contest_1_Bonus_Question_E|Contest_1_Bonus]]*
- Firewall as a 5-tuple filter; the forwarding path can be right while a port rule rejects traffic
- Stateless filtering (each packet judged alone) vs stateful (connections tracked, replies auto-allowed)
- Security Groups: stateful, instance-level, allow-only; a new SG has no inbound rules
- SG referencing another SG (tier-to-tier rules without hard-coded IPs; bastion → app)
- NACLs: stateless, subnet-level, allow and deny, rules evaluated in number order
- The ephemeral-port gotcha: a NACL needs an outbound rule for 1024–65535 replies
- Blocking one IP needs a NACL deny (SGs can't deny)
- Defence in depth: 3-tier VPC with least-privilege rules (80/443 public, 22 from My IP only)

### 5.4 Attacks, VPNs and Cloud Defences
*Lec [20](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/4f6c0bqn6y77) · Notes: [[notes/Lecture_21_Lecture_20_Network_Security_II.pdf|Lecture_21 Security II]] · Exams: ES (MITM was asked in C1) · Practice: [[contests/CN_Subjective_Contest_1_Batch_E|Contest_1_Subjective]]*
- MITM, DNS spoofing / cache poisoning, DDoS: the trust each exploits and its countermeasure
- What a VPN does: an encrypted tunnel over an untrusted network
- VPN technologies compared: WireGuard, IPSec, OpenVPN
- AWS Certificate Manager (free, auto-renewed TLS certs on an ALB)
- AWS WAF (layer-7 filtering) and Shield (managed DDoS protection)
- VPC Flow Logs for traffic visibility
- Layered defence for a web app: mapping each threat to a control

---

## 6. The Physical Foundation and Cloud at Scale

### 6.1 Data Link Layer — MAC, ARP, Ethernet and Switching
*Lec [20](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/4f6c0bqn6y77), [21](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/r2vik1hycra6) · Notes: [[notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf|Lecture_23 Data Link]] · Exams: ES (switch vs router asked in C1, RC) · Practice: [[contests/CN_Contest_1_Bonus_Question_E|Contest_1_Bonus]], [[contests/Re_contest_Subjective_Batch_E|Re_Contest_Subjective]], [[assignments/CN_02_CN_Lab_Router_on_stick_Section_E|CN_02]]*
- Link layer delivers frames one hop at a time
- MAC addresses: flat 48-bit, burned in; IP vs MAC (two addresses, two jobs)
- ARP: "who has this IP?", ARP cache (`arp -a`), why ARP doesn't cross a router; ARP spoofing
- Ethernet frame fields (destination MAC, source MAC, type, payload, CRC)
- CSMA/CD: listen, talk, back off; why switches made collisions disappear
- Switches learn MAC tables by listening
- Across hops: IP stays the same, MAC is rewritten at every hop
- VLANs: one switch, many networks (802.1Q tagging)

### 6.2 WiFi, CSMA/CA, WPA2/WPA3 and Error Detection
*Lec [22](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/6l273xsyv8oc)–[24](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/u60sf6e1jtaw) · Notes: [[notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf|Lecture_24 WiFi & Errors]] · Exams: ES · Practice: none yet*
- Why wireless can't detect collisions (hidden terminal, can't hear while sending)
- CSMA/CA: sense, random backoff, ACK; no ACK → assume loss and retry
- 802.11 network structure (stations, access point)
- WPA2 (4-way handshake, PSK) vs WPA3 (SAE, forward secrecy)
- Error detection: parity, checksum, CRC
- CRC by hand: modulo-2 division, appending the remainder, catching a flipped bit

### 6.3 Physical Layer — Transmission Media, Encoding and the Shannon Limit
*Lec [23](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/nlr3dltw0zha)–[25](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/35f8w96i48tl) · Notes: [[notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf|Lecture_25 Physical Layer]] · Exams: ES · Practice: none yet*
- Guided media: twisted pair, coaxial, fibre (immune to EMI); wireless media
- Comparing media by bandwidth, distance and interference
- Encoding bits as signals (NRZ, Manchester)
- Signal degradation: attenuation, noise, distortion
- Shannon–Hartley: C = B · log₂(1 + S/N), worked examples (B = 3000 Hz)
- Undersea fibre as the physical layer of the cloud

### 6.4 Cloud at Scale — Peering, Transit Gateway, Endpoints and Hybrid Connectivity
*Lec [25](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/35f8w96i48tl) · Notes: [[notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf|Lecture_26 Cloud at Scale]] · Exams: ES · Practice: none yet*
- VPC Peering: direct private 1:1 link, non-transitive; full mesh needs n(n−1)/2 connections
- Transit Gateway: hub-and-spoke for many VPCs; peering vs TGW
- VPC Endpoints: private access to S3, DynamoDB
- Site-to-Site VPN (IPsec over the Internet) vs Direct Connect (dedicated private link)
- CloudFront: edge caching, origin failover, streaming
- Hybrid cloud

### 6.5 The Semester in One Request — End-to-End Trace
*Lec [26](https://my.newtonschool.co/course/vkj9ehlvrwsn/lecture/bjaah8kv2ipp) · Notes: [[notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf|Lecture_26 Cloud at Scale]] · Exams: ES · Practice: [[contests/CN_Mid_Sem_Quiz_2024|Mid_Sem_Quiz]] (Q1 DNS-before-TCP), [[contests/CN_Mid_Sem_Subjective_2024|Mid_Sem_Subjective]] (Q2 diagram)*
- One HTTPS request through every layer: DNS → TCP handshake → TLS → HTTP → IP routing and NAT → ARP and frames → bits on the wire
- Which AWS service sits at each step (Route 53, CloudFront, ALB, VPC route tables, Security Groups/NACLs)
- Practise drawing the labelled end-to-end diagram (the handbook promises scenario-based VPC diagram questions)
