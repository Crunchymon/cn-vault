# CN — Study Priority List (for the End Sem)

Built from every question on the portal: 93 questions across 4 revision quizzes, 13 contest papers (Contest 1, Re-contest, Mid Sem, Contest 2) and 11 assignments. Read it alongside [[CN_Topic_Map]]. Every sub-topic number (e.g. [[CN_Topic_Map#4.3 NAT, PAT, DHCP and VPC Route Tables|4.3]]) links to that sub-topic's concept list, notes and practice files.

**Assumptions**
- You're familiar with the pre-mid-sem syllabus (Topics 1–3, [[CN_Topic_Map#4.1 IPv4 Addressing — Classful History and CIDR|4.1]]–[[CN_Topic_Map#4.2 Subnetting in Practice and AWS VPC Design|4.2]]) but not fully comfortable with it, so it gets a proper **revision pass**, not just a skim.
- The **End Sem is next** and is 40% of the grade. The handbook says it covers Weeks 1–12 with **emphasis on Weeks 7–12** (Topics 4–6) and includes scenario-based Wireshark and VPC diagram questions, so later topics come first.

---

## 1. What the data shows

### Questions per sub-topic (all portal questions so far)

| Sub-topic | Questions | XP (marks proxy) | Question types |
|---|---|---|---|
| [[CN_Topic_Map#4.2 Subnetting in Practice and AWS VPC Design\|4.2]] Subnetting, AWS VPC design | 4 (+1 also) | 184 | 1 subjective (120 XP), 2 AWS labs, 1 MCQ |
| [[CN_Topic_Map#1.2 Packet vs Circuit Switching — Delay, Loss and Throughput\|1.2]] Packet vs circuit switching, delay, throughput | 14 | 162 | 11 MCQ, 1 subjective (120 XP), 1 match, 1 fill-in |
| [[CN_Topic_Map#4.5 Lab — Multi-Segment Campus Networks in Packet Tracer\|4.5]] Packet Tracer multi-segment lab | 5 (+2) | 140 | 5 labs (Mid Sem bonus, Contest 2, 3 assignments) |
| [[CN_Topic_Map#3.4 Cloud Load Balancing — ALB vs NLB, ELB and High Availability\|3.4]] ALB vs NLB, health checks, multi-AZ | 7 (+3) | 104 | 5 MCQ, 1 match, 1 subjective |
| [[CN_Topic_Map#1.3 Protocol Layers — OSI vs TCP/IP and Encapsulation\|1.3]] OSI vs TCP/IP layers, encapsulation | 10 (+1) | 101 | 7 MCQ, 2 subjective, 1 match |
| [[CN_Topic_Map#3.3 TCP Congestion Control\|3.3]] TCP congestion control | 4 | 92 | 2 match, 1 MCQ (cwnd trace), 1 subjective |
| [[CN_Topic_Map#3.1 Multiplexing, Ports, UDP and the TCP Connection\|3.1]] Ports, multiplexing, UDP, TCP connection | 4 (+3) | 91 | 2 MCQ, 1 fill-in, 1 subjective |
| [[CN_Topic_Map#3.2 Reliable Data Transfer and TCP Flow Control\|3.2]] Reliable data transfer, flow control | 2 (+3) | 86 | 1 MCQ, 1 subjective |
| [[CN_Topic_Map#4.3 NAT, PAT, DHCP and VPC Route Tables\|4.3]] NAT, PAT, DHCP, route tables | 4 (+8) | 80 | 4 Packet Tracer labs; also part of 8 more labs |
| [[CN_Topic_Map#5.3 Firewalls, Security Groups and NACLs\|5.3]] Firewalls, Security Groups, NACLs | 4 (+3) | 62 | 3 AWS labs, 1 MCQ |
| [[CN_Topic_Map#2.2 Cryptography, TLS/SSL and HTTPS\|2.2]] Cryptography, TLS, HTTPS | 5 (+1) | 51 | 4 MCQ, 1 subjective |
| [[CN_Topic_Map#2.1 Application Architectures, HTTP and REST APIs\|2.1]] HTTP versions, REST, cookies, status codes | 11 (+2) | 27 | 10 MCQ, 1 fill-in (frequent but cheap) |
| [[CN_Topic_Map#5.2 Routing Protocols — RIP, OSPF, BGP and AWS Route Tables\|5.2]] RIP, OSPF, BGP, static routes | 1 (+2) | 20 | 1 OSPF lab |
| [[CN_Topic_Map#2.4 CDNs, Caching and Email Protocols\|2.4]] CDNs, caching, email | 6 | 16 | 5 MCQ, 1 match |
| [[CN_Topic_Map#1.1 Internet Architecture — Edge, Core and Access Networks\|1.1]] Internet architecture, access networks | 4 | 12 | 4 MCQ |
| [[CN_Topic_Map#2.3 DNS and Route 53\|2.3]] DNS and Route 53 | 3 (+4) | 10 | 3 MCQ; also half of an 80 XP subjective |
| [[CN_Topic_Map#1.4 Network Devices, Topologies and AWS Global Infrastructure\|1.4]] Devices, topologies, AWS Regions and AZs | 3 (+2) | 8 | 2 MCQ, 1 fill-in |
| [[CN_Topic_Map#4.1 IPv4 Addressing — Classful History and CIDR\|4.1]] IPv4, classful, CIDR | 2 (+2) | 8 | 1 MCQ, 1 match |
| [[CN_Topic_Map#6.1 Data Link Layer — MAC, ARP, Ethernet and Switching\|6.1]] Data link: MAC, ARP, Ethernet, switching | 0 (+6) | 0 | only as part of layer/device and VLAN questions |
| [[CN_Topic_Map#5.1 Routing Algorithms — Dijkstra and Bellman-Ford\|5.1]] Dijkstra, Bellman-Ford | 0 (+1) | 0 | none (OSPF lab uses it implicitly) |
| [[CN_Topic_Map#5.4 Attacks, VPNs and Cloud Defences\|5.4]] Attacks, VPNs, cloud defences | 0 (+1) | 0 | MITM inside the Contest 1 TLS subjective |
| [[CN_Topic_Map#4.4 ICMP Diagnostics and IPv6\|4.4]] ICMP, IPv6; [[CN_Topic_Map#6.2 WiFi, CSMA/CA, WPA2/WPA3 and Error Detection\|6.2]] WiFi, CRC; [[CN_Topic_Map#6.3 Physical Layer — Transmission Media, Encoding and the Shannon Limit\|6.3]] physical layer, Shannon; [[CN_Topic_Map#6.4 Cloud at Scale — Peering, Transit Gateway, Endpoints and Hybrid Connectivity\|6.4]] cloud at scale; [[CN_Topic_Map#6.5 The Semester in One Request — End-to-End Trace\|6.5]] request trace | 0 | 0 | none on the portal yet |

Each question is counted once, under its main sub-topic; "(+n)" is how many other questions also touch it. The classification is a hand-built mapping in `_raw/tools/freq.py`, so treat counts as ±1. XP is what the portal awards per question; revision-quiz XP is the quiz total split evenly. Lab_06 is a duplicate of Lab_05, and Lab_03 Q2 repeats CN_02.

### What this means
1. **Everything after the Mid Sem is untested in theory.** Post-mid-sem lectures (ICMP/IPv6, routing algorithms, security, data link, WiFi, physical layer, cloud at scale) have zero quiz or contest questions; only the labs touch them. Their priority comes from **End Sem weight** (the handbook's Weeks 7–12 emphasis), not frequency.
2. **The exam format is predictable.** Every major paper so far had the same parts, so expect them again:
   - **Quiz:** scenario MCQs ("which explanation best fits…"), match-the-column, fill-in, and short numericals (delays, CIDR, cwnd).
   - **Subjective:** long scenario answers worth 80–120 XP each, often with a **compulsory diagram** (subnet plan, DNS → load balancer → targets).
   - **Lab:** a Packet Tracer build (VLANs + router-on-a-stick + DHCP + DNS) or an AWS Learner Lab build (VPC, subnets, IGW, route tables, security groups).
3. **Marks concentrate on subjective answers and labs.** One subjective is worth 80–120 XP and one lab 20–40; one MCQ is worth 2–6. That's why [[CN_Topic_Map#4.2 Subnetting in Practice and AWS VPC Design|4.2]] (a 120 XP subnetting answer) and [[CN_Topic_Map#1.2 Packet vs Circuit Switching — Delay, Loss and Throughput|1.2]] (a 120 XP bottleneck answer) top the XP table.

---

## 2. Priority list

### 🔴 Priority 1: post-mid-sem core (study first, in this order)

New, End-Sem-weighted, and mostly numerical or diagram-friendly. The order follows dependencies.

| # | Sub-topic | Concepts to master | Likely question types |
|---|---|---|---|
| 1 | **[[CN_Topic_Map#4.1 IPv4 Addressing — Classful History and CIDR\|4.1]]–[[CN_Topic_Map#4.2 Subnetting in Practice and AWS VPC Design\|4.2]] CIDR, subnetting and VPC design** (refresh; Weeks 7–8 are End Sem emphasis) | Block size 2^(32−prefix); usable = 2^h − 2; prefix from host count; number of subnets; **network / host range / broadcast** per subnet; public vs private subnets; **AWS keeps 5 IPs per subnet** | Subnet a block for N networks of M hosts with a labelled diagram (120 XP in the Mid Sem); VPC address plan for dev/staging/prod; quick CIDR numericals |
| 2 | **[[CN_Topic_Map#4.3 NAT, PAT, DHCP and VPC Route Tables\|4.3]] NAT, PAT, DHCP, route tables** | NAT vs PAT translation table; what NAT breaks; static NAT; **DORA**; DHCP relay (`ip helper-address`); route table = prefix → next hop, longest match, 0.0.0.0/0; **IGW vs NAT Gateway**, public vs private route table | Fill in a PAT table for two hosts using the same source port; "private server needs updates but no inbound" (NAT GW); trace DORA; VPC route-table diagram |
| 3 | **[[CN_Topic_Map#4.5 Lab — Multi-Segment Campus Networks in Packet Tracer\|4.5]] Packet Tracer multi-segment lab** | VLANs, access vs trunk ports, router-on-a-stick `encapsulation dot1Q`, DHCP pools, `ip host`, static NAT, default routes | A full build in discovery mode (Mid Sem bonus and all of Contest 2 were exactly this). Practise until you can do it without hints. |
| 4 | **[[CN_Topic_Map#4.4 ICMP Diagnostics and IPv6\|4.4]] ICMP and IPv6** | Echo, unreachable, time exceeded; **traceroute's TTL trick** and reading `* * *`; IPv6 128 bits, **:: compression rules**, dual stack, tunnelling | Where does this traceroute break?; compress or expand an IPv6 address; why IPv6 removes the need for NAT |
| 5 | **[[CN_Topic_Map#5.1 Routing Algorithms — Dijkstra and Bellman-Ford\|5.1]] Dijkstra and Bellman-Ford** | Link state vs distance vector; **Dijkstra table from a source**; Bellman-Ford update; **count-to-infinity**; split horizon, poisoned reverse | Trace Dijkstra on a 5–6 node graph (very likely numerical); one round of distance-vector updates; explain count-to-infinity |
| 6 | **[[CN_Topic_Map#5.2 Routing Protocols — RIP, OSPF, BGP and AWS Route Tables\|5.2]] RIP, OSPF, BGP, AWS route tables** | Intra- vs inter-AS; RIP hop count (15 max) vs OSPF cost/areas; BGP path vector, policy over shortest path; AWS route tables are declarative | RIP vs OSPF comparison; pick the protocol for a scenario; OSPF lab (CN_05) |
| 7 | **[[CN_Topic_Map#5.3 Firewalls, Security Groups and NACLs\|5.3]] Security Groups vs NACLs** | Stateful vs stateless; SG = instance-level allow-only, NACL = subnet-level allow + deny in rule order; **ephemeral-port gotcha**; SG referencing SG; block one IP needs a NACL | Fill in the SG vs NACL table (CN_04's final reflection); why did the NACL break the connection?; design least-privilege rules for 3 tiers (already in Contest 1 lab and Re-contest Q3) |
| 8 | **[[CN_Topic_Map#5.4 Attacks, VPNs and Cloud Defences\|5.4]] Attacks, VPNs, cloud defences** | MITM, DNS spoofing, DDoS and the countermeasure for each; VPN tunnel; WireGuard vs IPSec vs OpenVPN; ACM, WAF, Shield, VPC Flow Logs | Map threats to controls; how TLS stops MITM (asked in Contest 1); compare VPN technologies |
| 9 | **[[CN_Topic_Map#6.1 Data Link Layer — MAC, ARP, Ethernet and Switching\|6.1]] Data link — MAC, ARP, Ethernet** | IP vs MAC; **ARP request/reply and cache**; Ethernet frame fields; CSMA/CD; switch MAC learning; **MAC rewritten every hop, IP never** | How many times is the MAC rewritten across 3 hops?; why ARP doesn't cross a router; switch vs router (asked twice already) |
| 10 | **[[CN_Topic_Map#6.2 WiFi, CSMA/CA, WPA2/WPA3 and Error Detection\|6.2]] WiFi, CSMA/CA, error detection** | Why WiFi can't detect collisions; CSMA/CA with ACKs; WPA2 vs WPA3; parity, checksum, **CRC by hand** | **CRC remainder computation** (likely numerical); CSMA/CD vs CSMA/CA; WPA2 vs WPA3 |
| 11 | **[[CN_Topic_Map#6.3 Physical Layer — Transmission Media, Encoding and the Shannon Limit\|6.3]] Physical layer and Shannon** | Media compared (fibre immune to EMI); encoding; attenuation and noise; **C = B·log₂(1 + S/N)** | Shannon capacity numerical (watch dB → ratio); pick a medium for a scenario |
| 12 | **[[CN_Topic_Map#6.4 Cloud at Scale — Peering, Transit Gateway, Endpoints and Hybrid Connectivity\|6.4]] Cloud at scale** | VPC peering (non-transitive, **n(n−1)/2** links) vs Transit Gateway; VPC endpoints; Site-to-Site VPN vs Direct Connect; CloudFront | "8 VPCs all need to talk" → TGW; VPN vs Direct Connect; draw a hybrid architecture |
| 13 | **[[CN_Topic_Map#6.5 The Semester in One Request — End-to-End Trace\|6.5]] End-to-end request trace** | One HTTPS request through DNS, TCP, TLS, HTTP, routing/NAT, ARP and bits, with the AWS service at each step | The handbook's "scenario-based VPC diagram" question; good final revision of the whole course |

### 🟠 Priority 2: pre-mid-sem, high-marks revision (do after Priority 1)

These carried the big subjective marks in the Mid Sem. Aim to write each answer fluently with the right terms.

| # | Sub-topic | Revise these recurring patterns |
|---|---|---|
| 14 | **[[CN_Topic_Map#3.3 TCP Congestion Control\|3.3]] TCP congestion control** | **cwnd/ssthresh trace** (3 dup ACKs → halve both; timeout → ssthresh = cwnd/2, cwnd = 1); slow start vs congestion avoidance vs AIMD (match, asked twice); flow vs congestion control (80 XP subjective) |
| 15 | **[[CN_Topic_Map#3.2 Reliable Data Transfer and TCP Flow Control\|3.2]] RDT and flow control** | **Go-Back-N vs Selective Repeat** retransmissions; handling out-of-order, corrupted, lost segments and lost ACKs; rwnd and zero window; receiver-limited vs network-limited |
| 16 | **[[CN_Topic_Map#3.1 Multiplexing, Ports, UDP and the TCP Connection\|3.1]] Ports, UDP, TCP connection** | Multiplexing/demultiplexing with ports and sockets (80 XP subjective + Contest 1 MCQ + Contest 1 bonus); SYN, SYN-ACK, ACK; FIN teardown and half-close; UDP for games |
| 17 | **[[CN_Topic_Map#3.4 Cloud Load Balancing — ALB vs NLB, ELB and High Availability\|3.4]] ALB vs NLB, multi-AZ** | **ALB = L7 path/host routing + TLS termination; NLB = L4, speed, source IP** (asked 4 times); health checks remove bad targets; multi-AZ for a data-centre failure (asked 5 times) |
| 18 | **[[CN_Topic_Map#1.2 Packet vs Circuit Switching — Delay, Loss and Throughput\|1.2]] Delay and throughput** | **Throughput = bottleneck link**; transmission delay L/R per link; propagation = d/s, independent of rate; queuing delay at peak; statistical multiplexing (120 XP subjective in the Re-contest) |
| 19 | **[[CN_Topic_Map#2.2 Cryptography, TLS/SSL and HTTPS\|2.2]] TLS and HTTPS** | Key-distribution problem; certificate = identity via CA chain; **validate, then derive session keys**; how TLS stops a MITM |
| 20 | **[[CN_Topic_Map#2.3 DNS and Route 53\|2.3]] DNS and Route 53** | DNS before TCP; root → TLD → authoritative; recursive vs iterative; record types; port 53; Route 53 routing policies (part of an 80 XP diagram answer) |
| 21 | **[[CN_Topic_Map#1.3 Protocol Layers — OSI vs TCP/IP and Encapsulation\|1.3]] Layers and encapsulation** | Map a symptom to the failing layer or device (asked in almost every paper); encapsulation/decapsulation; why layering lets WiFi → Ethernet work unchanged |

### 🟢 Priority 3: low-effort or low-yield (skim last)

| # | Sub-topic | Why it's low priority |
|---|---|---|
| 22 | **[[CN_Topic_Map#2.1 Application Architectures, HTTP and REST APIs\|2.1]] HTTP versions, cookies, status codes** | Asked 11 times but worth 27 XP in total. Know HTTP/1.0 → 1.1 → 2 → 3 (head-of-line blocking at each step), cookies, Content-Type vs Accept, 301 vs 403. |
| 23 | **[[CN_Topic_Map#2.4 CDNs, Caching and Email Protocols\|2.4]] CDNs, caching, email** | Cheap MCQs. Memorise SMTP/POP3/IMAP roles and ports (993, 995, 587) and cache hit vs miss. |
| 24 | **[[CN_Topic_Map#1.4 Network Devices, Topologies and AWS Global Infrastructure\|1.4]] Devices and AWS Regions/AZs** | Hub vs switch vs router, and "an AZ is one or more isolated data centres in a Region". |
| 25 | **[[CN_Topic_Map#1.1 Internet Architecture — Edge, Core and Access Networks\|1.1]] Internet architecture** | Edge vs core vs access network; trivial at this point. |

---

## 3. The "general questions": patterns that keep repeating

Know these cold. Each has come up at least twice.

| Pattern | Formula / key idea | Seen in |
|---|---|---|
| Which link limits throughput? | throughput = min(link rates) | Quiz 2 Q3, Contest 1 Q3, Re-contest Q1, Re-contest subjective Q1 |
| Transmission vs propagation delay | L/R per link; d/s, independent of rate | Quiz 2 Q3/Q4, Mid Sem Q14/Q19, Re-contest Q1 |
| Map a symptom to a layer or device | wrong process → transport; other network → router; local delivery → switch; format → presentation | Contest 1 Q9 + bonus, Sample Q7, Mid Sem Q10, Re-contest subjective Q2, Contest 1 subjective 2 |
| HTTP versions and head-of-line blocking | 1.1 persistent; 2 multiplexes on one TCP; 3 = QUIC over UDP | Contest 1 Q7/Q8, Sample Q5, Mid Sem Q18, Re-contest Q2 |
| Stateless HTTP | cookies / session tokens | Contest 1 Q5, Mid Sem Q8 |
| TLS | certificate proves identity, then shared session keys | Contest 1 Q1/Q2 + subjective, Re-contest Q5 |
| ALB vs NLB | L7 path routing + TLS termination vs L4 speed | Mid Sem Q5/Q6/Q16 + subjective Q2 |
| Multi-AZ | one AZ = one fault domain | Contest 1 Q10 + bonus, Mid Sem Q7/Q23, Re-contest Q4 + subjective Q1 |
| GBN vs SR, flow vs congestion, cwnd trace | GBN resends window, SR resends one; rwnd vs cwnd | Mid Sem Q12/Q20/Q22/Q25 + subjective Q1/Q4 |
| CIDR and subnet numericals | 2^(32−p); −2 for hosts; −5 on AWS | Mid Sem Q2/Q17/Q24 + subjective Q3, Lab_02 concept tag |
| Packet Tracer multi-segment build | VLANs + trunk + dot1Q subinterfaces + DHCP pools + `ip host` | Mid Sem bonus, Contest 2, CN_02, Lab_03, Lab_04, Lab_05/06 |
| AWS two-tier VPC | public/private subnets, IGW, two route tables, SG-to-SG rules | Contest 1 AWS lab, Lab_02, CN_03, CN_04, Lab_01 |

## 4. Most important questions to prepare (by expected marks)

1. **A subnetting / VPC design answer with a labelled diagram:** split a block, list network, host range and broadcast for each subnet, place them in public/private subnets across AZs with IGW, NAT Gateway and route tables. (120 XP in the Mid Sem; the End Sem promises VPC diagram questions.)
2. **The end-to-end request trace:** DNS → TCP → TLS → HTTP → load balancer → routing/NAT → ARP/frames, with a diagram.
3. **Routing numericals:** a Dijkstra table and a Bellman-Ford round; explain count-to-infinity.
4. **Security design:** SG vs NACL table, ephemeral ports, least-privilege rules for 3 tiers; threats → controls; VPN comparison.
5. **Link and physical numericals:** CRC remainder, Shannon capacity, MAC rewrites per hop, peering links n(n−1)/2.
6. **A Packet Tracer or AWS lab build** (20–40 XP each in contests).
7. **Pre-mid-sem subjective one-pagers** (rehearse these short answers):
   - flow control vs congestion control through dup ACKs and a timeout
   - TCP reliability from handshake to teardown
   - multiplexing, ports, sockets and demultiplexing
   - DNS hierarchy + ALB vs NLB with target groups
   - bottleneck, queuing delay and multi-AZ
   - how TLS defeats a MITM

## 5. Suggested study sequence

1. **Addressing refresh → NAT/DHCP/route tables → ICMP/IPv6** ([[CN_Topic_Map#4.1 IPv4 Addressing — Classful History and CIDR|4.1]]–[[CN_Topic_Map#4.4 ICMP Diagnostics and IPv6|4.4]]). Redo the Mid Sem subnetting subjective and Q24 by hand.
2. **Packet Tracer practice** ([[CN_Topic_Map#4.5 Lab — Multi-Segment Campus Networks in Packet Tracer|4.5]]): rebuild Contest 2 from scratch without hints.
3. **Routing algorithms → routing protocols** ([[CN_Topic_Map#5.1 Routing Algorithms — Dijkstra and Bellman-Ford|5.1]]–[[CN_Topic_Map#5.2 Routing Protocols — RIP, OSPF, BGP and AWS Route Tables|5.2]]). Finish with two Dijkstra traces and one distance-vector table.
4. **Security** ([[CN_Topic_Map#5.3 Firewalls, Security Groups and NACLs|5.3]]–[[CN_Topic_Map#5.4 Attacks, VPNs and Cloud Defences|5.4]]). Fill in the CN_04 SG vs NACL table.
5. **Data link → WiFi and CRC → physical layer → cloud at scale** ([[CN_Topic_Map#6.1 Data Link Layer — MAC, ARP, Ethernet and Switching|6.1]]–[[CN_Topic_Map#6.4 Cloud at Scale — Peering, Transit Gateway, Endpoints and Hybrid Connectivity|6.4]]). Do one CRC and one Shannon numerical.
6. **Whole-course trace** ([[CN_Topic_Map#6.5 The Semester in One Request — End-to-End Trace|6.5]]): draw the one-request diagram from memory.
7. **Revision sprint:** re-solve the Mid Sem Quiz, Contest 1 MCQ and Re-contest from `../contests/` (answers are in the collapsible blocks), and rewrite the five Mid Sem subjective answers ([[CN_Topic_Map#3.1 Multiplexing, Ports, UDP and the TCP Connection|3.1]]–[[CN_Topic_Map#3.4 Cloud Load Balancing — ALB vs NLB, ELB and High Availability|3.4]]).
8. **Skim** Priority 3.
