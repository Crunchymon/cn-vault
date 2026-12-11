# CN — End Sem Question Bank

One queue of questions, most important first. We go through it **one question at a time**. Every answer is logged in [[Answer_Log]], and gaps are checked against [[Lecture_Log]].

**Where the questions come from**
- **Sample paper** = asked in the End Sem sample paper of 1 Dec 2026 (the closest thing to the real paper)
- **Mid Sem** / **Contest** = actually asked in the Mid Sem, Contest 1 or the Re-contest
- **Lecture** = a Checkpoint, "Your turn" or Activity slide in that lecture's deck
- **Pattern** = written to match a sample-paper question type (12 marks, three parts, diagram compulsory) on a topic the syllabus lists
- **Gap** = written to close a gap seen in my answers
- **Mine** = a question I asked while studying
- **Extra** = added by Claude to cover something the slides and papers don't ask

**Order:** Tier 0 first (the papers that were really set), then Tier 1 (Weeks 7–12, which the last lecture says the End Sem focuses on), Tier 2 (high-frequency Weeks 1–6 revision) and Tier 3 (quick skim), following [[CN_Study_Priority]]. The End Sem covers **all 24 lectures**, so Tiers 2 and 3 are in the exam too.

Tick a box when the answer is logged and correct. `[~]` means answered but needs another try.

---

# 📋 End Sem 2026 — pattern and what to practise

*Sources: [[syllabus/CN_End_Sem_2026_Syllabus.pdf|End Sem 2026 Syllabus]] · [[End_Sem_Sample_Paper_2026]] · [[syllabus/CN_End_Sem_Sample_Paper_Solutions.pdf|faculty solutions]] · 100 marks · 3 hours · pen and paper · syllabus = Lectures 1–24 (Weeks 1–12)*

| Section | Question type | Count | Marks | What to practise | Where in this bank |
|---|---|---|---|---|---|
| A | MCQs | 15 × 2 | 30 | One-line recall and one-step numericals from all six units | U and W, then the short questions in every section |
| B | Comprehension: one scenario, five fill-in-the-blanks | 5 × 2 | 10 | Same subnet or not, whose MAC, default gateway, ARP, which address changes | T, then Q4, Q6 |
| C | Subjective, three parts each | any 5 of 6, 12 each | 60 | Draw, compute, explain. **A labelled diagram in every answer.** | S and V, then every numbered question with parts (a)(b)(c) |

**What the papers tell us**
- Section C topics in the sample paper: switch MAC learning, subnet mismatch, TCP flow control, ETag caching, multi-link delay, HTTP vs HTTPS captures. Section B: same subnet, ARP, default gateway.
- The syllabus lists **numericals to practise**: transmission and propagation delay, bottleneck throughput; CIDR host counts and subnetting; Dijkstra and distance-vector tables; Go-Back-N / Selective Repeat traces; TCP cwnd evolution; CRC remainder; Shannon capacity. The sample paper used only two of these, so the rest are still unspent.
- The last lecture's closing slide says: "End-Sem: Scenario-based · Weeks 7–12 focus".
- **No scientific calculator.** Practise the arithmetic by hand.
- The Mid Sem asked subnetting for the highest marks of any question (120 XP), with a compulsory diagram.

**How the faculty writes a 12-mark answer.** Every part in the solutions has the same five steps. Copy the shape:
1. **Introduction**: one or two lines defining the idea.
2. **Key points / Working**: bullets, or the calculation line by line.
3. **Diagram**: labelled, one per part.
4. **Explanation of diagram**: two or three lines on what the arrows show.
5. **Conclusion**: usually a small summary table.

---

# ⭐ Tier 0 — The papers that were really set

## S. Sample paper, Section C (12 marks each, any 5 of 6)
*Paper and answers: [[End_Sem_Sample_Paper_2026]] · Faculty solutions for C1–C3: [[syllabus/CN_End_Sem_Sample_Paper_Solutions.pdf|Solutions PDF]]*

- [ ] **SP-C1** (Sample paper) Ethernet forwarding on a LAN. A printer, a desktop and a laptop are on separate ports of one switch. The MAC table is empty, but the desktop already knows the printer's MAC. The desktop sends a unicast frame to the printer, and the printer replies.
  - (a) Draw the topology and label each switch port. Trace the ports used by the first frame and the reply. (5)
  - (b) Show the MAC address table after each frame reaches the switch. (4)
  - (c) Explain how forwarding changes when the desktop sends another frame to the printer. (3)
- [ ] **SP-C2** (Sample paper) IPv4 subnet troubleshooting. A lab network uses 172.20.4.0/24. Host A is correctly configured as 172.20.4.18/24. Host B is configured as 172.20.4.34/28 by mistake. Both connect to the same switch.
  - (a) Draw the topology and label each host with its address and prefix. Use each host's configured prefix to find the network address that host calculates for itself. (5)
  - (b) From each host's point of view, determine whether the other host is on the same subnet. Show your working. (4)
  - (c) Give the corrected prefix for Host B and explain how the correction lets both hosts treat each other as local. (3)
- [ ] **SP-C3** (Sample paper) TCP flow control during a file upload. The receiver advertises a window of 6,000 bytes and the sender has 4,000 unacknowledged bytes in flight. The congestion window is larger than the receive window throughout. Later the receiver advertises a window of zero.
  - (a) Calculate how many additional bytes the sender can send before the next acknowledgement or window update. Show your working. (3)
  - (b) Draw a labelled sequence diagram showing a zero-window advertisement and a later window update after the receiving application reads data. Explain when normal transmission can resume. (5)
  - (c) Explain how receiver flow control and network congestion control address different conditions. (4)
- [ ] **SP-C4** (Sample paper) HTTP cache revalidation. A browser has a stale cached copy of a course timetable, previously served with `ETag: "v7"`. On the next visit it checks whether the copy is still current.
  - (a) Draw a request-and-response diagram showing the conditional request header and value the browser should send. (4)
  - (b) Show the response status and what the browser displays if the resource is unchanged. Does the response include the timetable body? (4)
  - (c) Show what the server returns if the ETag has changed to `"v8"`. What does the browser do with the new response? (4)
- [ ] **SP-C5** (Sample paper) Latency along a multi-link path. A packet crosses three links from a sensor through two routers to a collector. Propagation delays are 4 ms, 7 ms and 3 ms. Each router adds 1 ms of processing. At busy times the first router also adds 12 ms of queuing. Ignore transmission delay.
  - (a) Draw and label the path with the delay values at the right links or routers. (4)
  - (b) Calculate the one-way delay at quiet and busy times. (4)
  - (c) The team can halve the second link's propagation delay or remove the busy-time queue. Which lowers the busy-time delay more? Show both results. (4)
- [ ] **SP-C6** (Sample paper) Comparing HTTP and HTTPS captures. Two browsers fetch the same page from the same server, one over HTTP and one over HTTPS. The capture is taken at the client, and Wireshark has no TLS keys.
  - (a) Draw two labelled exchanges showing where the HTTP request and response occur in each case, and where the TLS handshake takes place. (5)
  - (b) For each capture, can you read the HTTP method, request path and response headers? Give a reason. (4)
  - (c) Name one endpoint detail still visible in the HTTPS capture and the header that carries it. (3)

## T. Sample paper, Section B (comprehension, 2 marks each)
*Scenario: a workstation is 10.14.8.22/24 with default gateway 10.14.8.1. It sends data first to a lab server at 10.14.8.60/24, then to a server at 10.14.9.20 on another subnet. No NAT, no other routes, and it has yet to learn any Ethernet addresses.*

- [ ] **SP-B1** (Sample paper) The workstation and the lab server are on the ________ IPv4 subnet (same or different).
- [ ] **SP-B2** (Sample paper) To send an Ethernet frame directly to the lab server, the workstation needs the server's ________ address.
- [ ] **SP-B3** (Sample paper) To forward traffic to the server at 10.14.9.20, the workstation first sends it to its default gateway at ________.
- [ ] **SP-B4** (Sample paper) The workstation learns the Ethernet address for that gateway using ________.
- [ ] **SP-B5** (Sample paper) The final IPv4 destination address in the packet sent toward the remote server is ________.

## U. Sample paper, Section A (MCQs, 2 marks each)
*Options are in [[End_Sem_Sample_Paper_2026]]. In the drill, answer without looking at the options first.*

- [ ] **SP-A1** (Sample paper) Packets reach an output interface faster than it can send them, and its queue is full. What can happen to the next packet arriving at that queue?
- [ ] **SP-A2** (Sample paper) Which physical layout connects every workstation to the same central switch using a separate cable for each?
- [ ] **SP-A3** (Sample paper) An Ethernet hub receives a signal on one port. Where does it repeat the signal?
- [ ] **SP-A4** (Sample paper) A laptop has joined a LAN and needs an IPv4 address, subnet mask and default gateway automatically. Which protocol provides these?
- [~] **SP-A5** (Sample paper) A router has a default route. When does it use that route to forward a packet?
- [ ] **SP-A6** (Sample paper) Two clients use the same TCP source port to contact the same server IP and port, from different source IPs. Which field distinguishes their connections at the server?
- [ ] **SP-A7** (Sample paper) Which tool can capture the HTTP request method and response headers of a plain-HTTP page on the client machine?
- [ ] **SP-A8** (Sample paper) A server's IPv4 address changes, but users still type the same domain name. Which service lets the administrator update the mapping?
- [ ] **SP-A9** (Sample paper) A single HTTP/2 connection carries several requests and responses at the same time. Which feature makes that possible?
- [ ] **SP-A10** (Sample paper) Why does HTTPS use TLS when a browser loads a page?
- [ ] **SP-A11** (Sample paper) A static site serves the same large images to viewers in several countries. Which change brings copies closer to viewers?
- [ ] **SP-A12** (Sample paper) Which AWS service provides a virtual machine on which a team can install its own web server?
- [ ] **SP-A13** (Sample paper) A health check marks one of three backends unhealthy. What should the load balancer do with new requests?
- [ ] **SP-A14** (Sample paper) On a single link, propagation takes 8 ms each way and the destination replies immediately. Ignoring everything else, what is the round-trip time?
- [ ] **SP-A15** (Sample paper) An IPv4 router receives a packet with TTL = 1 that is not addressed to it. What does it do when it tries to forward it?

## V. Mid Sem and contest subjective questions (really asked)
*Papers: [[CN_Mid_Sem_Subjective_2024]] · [[CN_Subjective_Contest_1_Batch_E]] · [[CN_Subjective_Contest_1_Batch_E_part2]] · [[Re_contest_Subjective_Batch_E]] · [[CN_AWS_lab_Contest_1_Batch_E]]. Shortened here; the full wording is in each paper.*

- [ ] **MS-3** (Mid Sem, 120 XP, diagram compulsory) A college receives 192.168.50.0/24 and wants four separate networks, each supporting up to 50 devices. Choose the prefix and justify it; give the network address, usable host range and broadcast address of every subnet; draw the four subnets with switches and the device needed for them to communicate, with IP ranges on the diagram.
- [ ] **MS-1** (Mid Sem, 80 XP) A server sends a large file over TCP. ACKs arrive normally at first; then the client gets busy and advertises that it can accept less; later the client has buffer space but the network is crowded: the sender sees three duplicate ACKs and, at another point, a timeout. Explain how TCP reacts throughout, separating flow control from congestion control, and why treating receiver overload and network congestion as the same problem gives the wrong fix.
- [ ] **MS-2** (Mid Sem, 80 XP, diagram compulsory) `learn.example.com` must send `/api/*` to API servers and `/images/*` to content servers across several AZs. One API server crashes. A team wants to swap the ALB for an NLB. Draw client → DNS resolution → load balancer → target groups → healthy servers across AZs, and explain the DNS path, why ALB and NLB are not equivalent here, and how the two paths are handled differently.
- [ ] **MS-4** (Mid Sem, 80 XP) A client opens a TCP connection and transfers a large document. Some segments arrive out of order, one is corrupted, an ACK is lost, the sender times out, and at the end the client wants to close while the server still has data. Justify how TCP handles each event from establishment to termination.
- [ ] **MS-5** (Mid Sem, 80 XP) A laptop runs a browser, an email client and another application; the browser has several conversations with the same server. A student says the destination IP already identifies the laptop, so ports and sockets are unnecessary. Explain why this is wrong, covering multiplexing, ports, sockets and demultiplexing, and why routers do not solve delivery to the right process.
- [ ] **C1-S1** (Contest 1, 10 marks) A user on unsecured public WiFi opens an online banking portal. An attacker intercepts the traffic and presents a fraudulent certificate. How does TLS protect the user?
- [ ] **C1-S2** (Contest 1) A laptop switches from WiFi to Ethernet while sending an HTTP request. Explain how network layering (abstraction and encapsulation) lets the browser keep working without modification.
- [ ] **RC-S1** (Re-contest, 10 marks) A learning platform is reached through several links. Upgrading one fast link barely improves download speed, delay rises at peak hours, the platform uses HTTP/2, and all backend servers are in one Availability Zone. Explain the limited throughput, the delay and the reliability risk, and suggest improvements using bottleneck link, queuing delay, HTTP/2, load balancing and multi-AZ.
- [ ] **RC-S2** (Re-contest, 10 marks) Two users on the same LAN communicate, but it fails when one moves to another network. In another test, packets reach the right computer but the file cannot be interpreted because of different data formats. Explain both failures using the Data Link, Network and Presentation layers, and how a switch and a router contribute differently.
- [ ] **C1-L1** (Contest 1 AWS lab, Part B, asked here as a written question) A VPC has `sn-public` (172.31.128.0/24), `sn-private` (172.31.160.0/24) and an internet gateway `igw-tier`. Only `sn-public` may be reachable from the internet.
  - (a) Write the route table for each subnet as destination → target rows.
  - (b) Which route do you never create yourself?
  - (c) What exactly makes the private subnet private?

## W. Mid Sem quiz and Contest 1 MCQs (really asked)
*Options and answers: [[CN_Mid_Sem_Quiz_2024]] · [[CN_MCQ_Contest_1_Batch_E]] · [[Re_Contest_Comprehension_Batch_E]]. Scenario-based and match-the-column questions are left in the papers.*

- [ ] **MSQ-17** (Mid Sem) A subnet must support 500 usable host addresses. What is the smallest prefix that fits?
- [ ] **MSQ-2** (Mid Sem) How many /24 subnets can a /16 VPC hold, and how many usable addresses does AWS leave in each?
- [ ] **MSQ-12** (Mid Sem) Packets 5, 6, 7 and 8 are in flight and packet 5 is lost. On timeout, what does Go-Back-N resend, and what does Selective Repeat resend?
- [ ] **MSQ-14** (Mid Sem) A 12,000-bit packet crosses a three-link store-and-forward path with rates 10 Mbps, 2 Mbps and 5 Mbps. Give the transmission delay on each link.
- [ ] **MSQ-19** (Mid Sem) A 3,000 km link is upgraded from 100 Mbps to 1 Gbps, but its propagation delay is unchanged. Why?
- [ ] **MSQ-25** (Mid Sem) A TCP connection has MSS = 1000 bytes, cwnd = 1 MSS and ssthresh = 16 MSS. Trace cwnd and ssthresh through 3 duplicate ACKs, a timeout, and 3 duplicate ACKs again. *(Full numbers in the paper.)*
- [ ] **MSQ-9** (Mid Sem) A multiplayer game sends 60 position updates per second and tolerates occasional loss. What would switching it from UDP to TCP most likely do?
- [ ] **MSQ-10** (Mid Sem) Why does a router forwarding your packet not read the HTTP request body?
- [ ] **MSQ-11** (Mid Sem) A TCP connection is established by a three-way handshake of SYN, ________ and ACK.
- [ ] **MSQ-13** (Mid Sem) During iterative resolution of a `.com` name, what does a root server return to the resolver?
- [ ] **MSQ-15** (Mid Sem) Which well-known port does DNS use?
- [ ] **MSQ-18** (Mid Sem) HTTP/2 removed application-level head-of-line blocking, yet one lost TCP segment still stalls every stream. How does HTTP/3 escape this?
- [ ] **MSQ-6** (Mid Sem) A service must terminate HTTPS and send `/api/*` and `/web/*` to different backend fleets. Which load balancer?
- [ ] **MSQ-5** (Mid Sem) A team proposes swapping the ALB for an NLB to shave latency. What would they mainly lose?
- [ ] **MSQ-23** (Mid Sem) A startup runs one EC2 instance in one Availability Zone. Which change best protects it against a single data-centre failure?
- [ ] **MSQ-7** (Mid Sem) An isolated cluster of data centres within an AWS Region is called an ________.
- [ ] **MSQ-8** (Mid Sem) Because HTTP is stateless, servers track a logged-in user by sending a ________ in a response header.
- [ ] **C1-1** (Contest 1) Two systems want to encrypt with the same secret key but have never communicated and are on an untrusted network. What is the unresolved problem with using only symmetric encryption from the start?
- [ ] **C1-2** (Contest 1) During a TLS handshake, what is the primary purpose of the server certificate?
- [ ] **C1-3** (Contest 1) A download crosses links of 80, 25, 10 and 40 Mbps. The first link is upgraded to 200 Mbps but the speed barely changes. Why?
- [ ] **C1-4** (Contest 1) A messaging app sends data only when users type, upload or call. Why is packet switching a better fit than a dedicated circuit per user?
- [ ] **C1-5** (Contest 1) A student says that because HTTP is stateless, a server can never support a shopping cart across requests. What is the best correction?
- [ ] **C1-7** (Contest 1) Which HTTP feature most directly reduces repeated connection setup compared with HTTP/1.0?
- [ ] **C1-8** (Contest 1) A slow response blocks later ready responses because responses must leave in order. Which change most directly improves this at the application-protocol level?
- [ ] **C1-9** (Contest 1) Data for a video-call app is repeatedly delivered to the wrong application on the same laptop, although routing to the laptop is correct. Which part of the communication is failing?
- [ ] **RC-5** (Re-contest) After the browser validates the server's certificate, a developer claims encrypted application data can begin immediately. Evaluate the claim.

---

# 🔴 Tier 1 — Weeks 7–12 (the End Sem focus)

## A. IPv4 addressing, CIDR and subnetting (4.1–4.2) — highest marks of any topic
*Notes: [[notes/Lecture_12_Addressing_the_World_IPv4_Classful_History_and_CIDR.pdf|IPv4, Classful History & CIDR]] · [[notes/Lecture_13_Subnetting_in_Practice_and_Designing_an_AWS_VPC.pdf|Subnetting & AWS VPC]] · Practice: [[CN_Mid_Sem_Subjective_2024]] (Q3)*

- [~] **Q1** (Pattern) A college is given 192.168.80.0/24 and needs six lab networks, each with up to 25 devices. *(Same type as MS-3.)*
  - (a) Choose the prefix for the labs and justify it against the host requirement. (3)
  - (b) For each of the six subnets list the network address, usable host range and broadcast address. (5)
  - (c) Draw the network with switches and the device needed for labs to reach each other, with each subnet's range labelled. How many subnets are left spare? (4)
- [ ] **Q1a** (Mine) What is the network address of a subnet used for, and why is it not given to a host or to the router?
- [ ] **Q1b** (Mine) What do the leading numbers of an address such as 192.168 mean? Name the three private IPv4 ranges.
- [ ] **Q1c** (Mine) What does "one router interface per lab" mean? Which IP does a router have, and can it have several?
- [ ] **Q1d** (Mine) What is the "first usable host" of a subnet, and which address is usually given to the default gateway?
- [~] **Q2** (Pattern) You are given 172.16.8.0/24. Four departments need 100, 50, 25 and 10 hosts.
  - (a) Allocate a subnet to each department, largest first, with prefix, network address, host range and broadcast. (7)
  - (b) Which address range is left unallocated? (2)
  - (c) Why would four equal subnets not work here? (3)
- [ ] **Q2a** (Mine) What is VLSM? Which bank question already used it?
- [~] **Q3** (Pattern) The lab network is 10.5.6.0/24. Host A is correctly set to 10.5.6.200/24. Host B is set to 10.5.6.20/27 by mistake. Both are on the same switch. *(Same type as SP-C2.)*
  - (a) Draw the topology and compute the network address each host calculates for itself. (5)
  - (b) From each host's point of view, is the other host local or remote? Show the working. What does B actually do with a packet for A? (4)
  - (c) Give the fix and explain why it works. (3)
- [ ] **Q3a** (Mine) How does a host configured as 10.5.6.20/27 work out that its network is 10.5.6.0/27? Do the same for 172.16.37.200/20.
- [ ] **Q3b** (Mine) If a /24 already contains all 256 addresses, how can a /27 exist inside it? What is a prefix, really?
- [ ] **Q3c** (Mine) Is a subnet made by switches? Can there be several switches below one switch, and does that create new subnets?
- [ ] **Q3d** (Mine) What does it mean that a host "has no gateway set"? Where is the default gateway configured?
- [ ] **Q3e** (Gap) Same question as Q3 with new numbers: the LAN is 192.168.10.0/24, Host A is 192.168.10.70/24 and Host B is 192.168.10.130/26. Find each host's network, each host's view of the other, and the fix.
- [ ] **Q41** (Extra) Smallest prefix for 2,000 usable hosts?
- [ ] **Q42** (Extra) Usable hosts with mask 255.255.255.224?
- [ ] **Q43** (Extra) How many /24s fit in a /20?
- [ ] **Q44** (Extra) Prefix of a block with 4,096 addresses?
- [ ] **Q45** (Extra) Usable addresses in a /26 subnet on AWS? Why not 62?
- [ ] **Q46** (Extra) Network and broadcast address of 172.16.37.200/20?
- [ ] **Q47** (Extra) Are 10.1.2.130/25 and 10.1.2.120/25 on the same subnet?
- [ ] **Q48** (Extra) The three private IPv4 ranges?
- [ ] **Q49** (Extra) What makes a subnet "public" in AWS?
- [ ] **Q115** (Lecture) How many devices could a flat Class A network hold, and why is that too many for one router to manage?

## B. Local or remote: ARP and the default gateway (6.1, with 4.2)
*Notes: [[notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf|Lecture 21 — The Data Link Layer]] · Practice: [[End_Sem_Sample_Paper_2026]] (Section B)*

- [ ] **Q4** (Pattern) A laptop is 172.16.5.40/24 with default gateway 172.16.5.1. It sends data to a printer at 172.16.5.99 and then to a server at 172.16.9.10. No NAT, empty ARP cache. *(Same type as Section B of the sample paper.)*
  - (a) For each destination, state whether it is on the same subnet and whose MAC address the laptop needs. (4)
  - (b) Draw the ARP exchange for the server case: who is asked, and how the request and reply are addressed (broadcast or unicast). (4)
  - (c) In the frame leaving the laptop for the server, what are the destination MAC and the destination IP? Why won't an ARP request reach the server directly? (4)
- [ ] **Q4a** (Mine) What is ARP, and what does it map to what?
- [ ] **Q4b** (Mine) Is an ARP request local, or does it go over the router? How is a request made and addressed?
- [ ] **Q4c** (Mine) If Host B already knows Host A's MAC address, does the frame still pass through the switch?
- [ ] **Q4d** (Mine) Trace step by step: a host sends to another host on its own LAN, and then to a host on another network. When does the router get involved?
- [ ] **Q4e** (Mine) How are "a network" and "a switch" related? Is the switch the network?
- [ ] **Q6** (Pattern) A laptop (172.16.0.5) sends a packet to a server (203.0.113.9) through routers R1 and R2. No NAT.
  - (a) Draw the path and write the source/destination IP and source/destination MAC on each of the three links. (6)
  - (b) How many times does the destination MAC change, and how many times the destination IP? *(Lecture checkpoint.)* (2)
  - (c) With all ARP caches empty, how many ARP requests happen and who sends each? (4)
- [ ] **Q104** (Lecture) True or false: a packet's source IP changes at every router hop.
- [ ] **Q67** (Lecture) ARP maps what to what? Is the request broadcast or unicast? The reply?
- [ ] **Q40** (Extra) ARP spoofing and VLANs.
  - (a) Draw how an attacker uses a fake ARP reply to sit between a victim and the router. Why does this work? (6)
  - (b) What does a VLAN do to a switch's broadcast domains, and what device lets two VLANs talk? (6)

## C. Ethernet, switching and CSMA/CD (6.1)
*Notes: [[notes/Lecture_23_Lecture_21_The_Data_Link_Layer.pdf|Lecture 21 — The Data Link Layer]] · Practice: [[End_Sem_Sample_Paper_2026]] (C1)*

- [ ] **Q5** (Pattern) Hosts A, B, C, D are on ports 1, 2, 3, 4 of one switch. The MAC table is empty. Frames are sent in this order: A→C, C→A, B→A, D→broadcast. *(Same type as SP-C1.)*
  - (a) Draw the topology. For each frame, list the ports it is sent out of. (5)
  - (b) Show the MAC table after each frame. (4)
  - (c) A now sends to D. What happens, and how would this differ on a hub? (3)
- [ ] **Q68** (Extra) Which address does a switch learn from: source or destination?
- [ ] **Q69** (Extra) What does a switch do with a frame for an unknown destination MAC?
- [ ] **Q70** (Extra) Name the fields of an Ethernet frame. What is the FCS?
- [ ] **Q71** (Extra) A hub receives a signal on one port. Where does it repeat it?
- [ ] **Q72** (Extra) Which topology connects every workstation to a central switch?
- [ ] **Q73** (Extra) CSMA/CD is used on which medium? CSMA/CA on which?

## D. NAT, PAT, DHCP and VPC route tables (4.3)
*Notes: [[notes/Lecture_14_Lecture_15_NAT_PAT_DHCP_VPC_Routing.pdf|Lecture 15 — NAT, PAT, DHCP, VPC Routing]] · Practice: [[CN_AWS_lab_Contest_1_Batch_E]]*

- [ ] **Q13** (Pattern) Hosts 192.168.1.10 and 192.168.1.11 both use source port 51000 to reach 93.184.216.34:443 through a router whose public IP is 203.0.113.5.
  - (a) Draw the path and fill in the PAT translation table for both flows. Which field lets the router send each reply to the right host? (5)
  - (b) Name one thing NAT gains and one thing it breaks. (2)
  - (c) A VPC has a public and a private subnet. Write both route tables. A private server needs OS updates but must accept no inbound connections: which gateway, where does it live, and what route? (5)
- [ ] **Q13a** (Mine) Can several devices share a single IP address? How is that related to running many instances of an application for scaling?
- [ ] **Q110** (Lecture) In PAT, two inside hosts are mapped to the same public port by mistake. What goes wrong, and why must every mapping be unique?
- [ ] **Q39** (Pattern) DHCP.
  - (a) Draw the DORA exchange and mark which messages are broadcasts. (5)
  - (b) What four settings does a lease deliver? Why do leases expire? (4)
  - (c) The DHCP server is on a different subnet from the clients. What is needed and why? (3)
- [ ] **Q39a** (Mine) What is DHCP, and how does it hand out an address to a device that has no address yet?
- [ ] **Q50** (Extra) Which protocol gives a new laptop its IP, mask and gateway?

## E. ICMP diagnostics and IPv6 (4.4)
*Notes: [[notes/Lecture_15_Lecture_16_Diagnostics_with_ICMP_and_the_Move_to_IPv6.pdf|Lecture 16 — ICMP & IPv6]]*

- [ ] **Q21** (Pattern) Traceroute and TTL.
  - (a) Draw how traceroute finds a server three routers away: the TTL of each probe and the ICMP message that comes back. (5)
  - (b) A traceroute shows replies for hops 1–6 and `* * *` for hops 7–9. Where do you start investigating, and what are two possible meanings of `* * *`? (4)
  - (c) What does a router do with a packet that arrives with TTL = 1 and is not addressed to it? Name the four ICMP message types from class. (3)
- [ ] **Q22** (Pattern) IPv6.
  - (a) Compress `2001:0db8:0000:0000:0042:0000:0000:0001`. Expand `fe80::1ff:fe23:4567:890a`. (4)
  - (b) Why may `::` appear only once in an address? (2)
  - (c) Give four things IPv6 changes compared with IPv4, and explain why NAT is no longer needed. How do IPv4 and IPv6 coexist today? (6)
- [ ] **Q109** (Lecture) Compress `2001:0db8:0000:0000:0000:0000:0000:0001`.
- [ ] **Q51** (Extra) Which ICMP message powers ping? Which powers traceroute?
- [ ] **Q52** (Extra) How many bits in an IPv6 address? In a MAC address?
- [ ] **Q53** (Extra) A router gets a packet with TTL = 1 that is not for it. What happens?

## F. Routing algorithms: Dijkstra and Bellman-Ford (5.1) — syllabus numerical
*Notes: [[notes/Lecture_16_Routing_with_Dijkstra_and_Bellman_Ford_Lecture_17.pdf|Lecture 17 — Dijkstra & Bellman-Ford]]*

- [ ] **Q7** (Pattern) Routers A–F with link costs: A–B 2, A–C 5, B–C 1, B–D 6, C–D 2, C–E 7, D–E 3, D–F 8, E–F 2.
  - (a) Draw the graph and run Dijkstra from A, showing the table step by step (visited set and tentative distances). (6)
  - (b) Write A's forwarding table: destination, cost, next hop. (3)
  - (c) Link B–C fails. What are A's new cost and next hop to D? Which protocol family floods this change to everyone? (3)
- [ ] **Q8** (Pattern) Distance vector and count-to-infinity.
  - (a) Routers X, Y, Z have costs X–Y 3, Y–Z 2, X–Z 9. Write each router's initial distance vector, then X's vector after one exchange. Show the Bellman-Ford calculation for D_X(Z). (5)
  - (b) Line topology A–B–C, each link cost 1. Link A–B fails. Without split horizon, show B's and C's cost to A for the next three updates and name the problem. (4)
  - (c) Explain split horizon and poisoned reverse using this topology. Draw what C advertises to B. (3)
- [ ] **Q57** (Extra) Which algorithm does OSPF run? Which does RIP run?

## G. Routing protocols: RIP, OSPF, BGP and AWS route tables (5.2)
*Notes: [[notes/Lecture_19_Routing_Protocols_in_the_Wild_Lecture_18.pdf|Lecture 18 — Routing Protocols in the Wild]] · Practice: [[CN_AWS_lab_Contest_1_Batch_E]] · [[CN_05_OSPF_NPT_E]]*

- [ ] **Q23** (Pattern) Two paths exist between two offices: 1 hop over a 600 ms satellite link, or 2 hops over 8 ms fibre.
  - (a) Which path does RIP choose and which does OSPF choose? Why? Draw both. (4)
  - (b) Compare RIP and OSPF on type, metric, convergence and suitable network size. What is RIP's hop limit? (4)
  - (c) What is an autonomous system? Why does BGP choose by policy rather than shortest path? Pick the protocol for: a tiny LAN, a multi-building campus, two ISPs, traffic inside a VPC. (4)
- [ ] **Q23a** (Mine) What is a classful routing protocol? Give the implied prefix of class A, B and C addresses.
- [ ] **Q23b** (Mine) What does it mean that a routing protocol "supports VLSM" or does not? Which version of RIP does?
- [ ] **Q23c** (Mine) Why is RIP's hop count limited to 15?
- [ ] **Q23d** (Mine) Why do RIP routers need to broadcast updates, and why every 30 seconds?
- [ ] **Q24** (Pattern) A route table has: 10.0.0.0/16 → local, 10.0.1.0/24 → firewall appliance, 0.0.0.0/0 → IGW.
  - (a) Where do packets to 10.0.1.55, 10.0.9.9 and 8.8.8.8 go? Show the matching. (5)
  - (b) What is the default route and when is it used? (2)
  - (c) Static routes work until a link fails. Contrast what happens with static routes, with OSPF, and with an AWS route table. Where does BGP still appear in an AWS network? (5)
- [ ] **Q111** (Lecture) Why does OSPF choose better paths than RIP?
- [ ] **Q112** (Lecture) Where does BGP show up in a console-managed AWS network?
- [ ] **Q55** (Lecture) Which protocol runs between autonomous systems?
- [ ] **Q58** (Lecture) True or false: you run OSPF inside an AWS VPC.
- [ ] **Q56** (Extra) RIP's metric and maximum hop count? What does 16 mean?
- [ ] **Q54** (Extra) When is the default route used? *(Retry of SP-A5.)*

## H. Firewalls, Security Groups and NACLs (5.3)
*Notes: [[notes/Lecture_20_Detailed_network_Security_Lecture_19.pdf|Lecture 19 — Network Security]] · Practice: [[CN_03_CN_LAB_SG_E]] · [[CN_04_CN_LAB_NACL_E]]*

- [ ] **Q11** (Pattern) A VPC hosts a web tier (HTTPS from anyone), an app tier (port 8080) and a database tier (port 3306).
  - (a) Draw the three-tier VPC with public, private and isolated subnets, showing where the SGs and NACLs sit. (4)
  - (b) Write least-privilege Security Group rules for each tier. How do you avoid hardcoding IP addresses? (4)
  - (c) Compare SG and NACL on: level, statefulness, rule types, evaluation order, return traffic. Which one blocks a single malicious IP range, and why can't the other? *(Lecture checkpoint.)* (4)
- [ ] **Q12** (Pattern) A NACL allows inbound TCP 8080 to an app subnet. Clients can send requests but never get replies. The Security Group is correct.
  - (a) Draw the request and the reply with their port numbers and mark where the reply is dropped. (5)
  - (b) Give the missing rule (direction, protocol, port range). (3)
  - (c) Why did the Security Group not need the same extra rule? Explain stateful vs stateless using this case. (4)
- [ ] **Q101** (Lecture) You allow an outbound HTTPS request through a stateless firewall. Will the reply get back in automatically?
- [ ] **Q59** (Extra) Name the fields of the 5-tuple.
- [ ] **Q60** (Extra) SG or NACL: which is stateful? Which supports deny rules?
- [ ] **Q61** (Extra) NACL rules are evaluated in what order?
- [ ] **Q62** (Extra) Ephemeral port range used in class?

## I. Attacks, VPNs and cloud defences (5.4)
*Notes: [[notes/Lecture_21_Lecture_20_Network_Security_II.pdf|Lecture 20 — Network Security II]] · Practice: [[CN_Subjective_Contest_1_Batch_E]]*

- [ ] **Q25** (Pattern) Attacks and their defences.
  - (a) For MITM, DNS spoofing and DDoS: what trust does each exploit and what is the countermeasure? Draw the MITM flow. (6)
  - (b) Match each threat to an AWS control: eavesdropping on HTTP, SQL injection in a login form, volumetric DDoS, unauthorised SSH from the Internet, a database sending data to an unknown IP, DNS redirect to a fake login. *(Lecture activity.)* (6)
- [ ] **Q102** (Lecture) You are at a café on open WiFi and visit a site over plain HTTP. Name three things a malicious person on the same network can do to your traffic.
- [ ] **Q103** (Lecture) Which property of TLS actually stops a man-in-the-middle, and why can't the attacker fake it?
- [ ] **Q26** (Pattern) A company must connect its office data centre to an AWS VPC.
  - (a) Draw both options: Site-to-Site VPN and Direct Connect. (4)
  - (b) Compare them on setup time, cost, path, latency and encryption. Which fits a quick start, and which fits a steady 5 Gbps workload? (5)
  - (c) Compare IPSec, WireGuard and OpenVPN with one use case each. (3)
- [ ] **Q31** (Lecture) A flow log shows a database host 10.0.3.80 sending to 198.51.100.7 on port 8443 every 30 seconds (ACCEPT), and many REJECT entries for port 22 across the web tier.
  - (a) What is each pattern likely to be, and why is the first one alarming? (5)
  - (b) Which controls would have prevented or detected each? (4)
  - (c) Which fields does a flow log record? (3)
- [ ] **Q63** (Extra) Which attack does DNSSEC stop? Which does TLS certificate validation stop?
- [ ] **Q64** (Extra) WAF works at which layer? Name two things it blocks.
- [ ] **Q65** (Extra) Which AWS service issues free auto-renewing TLS certificates?
- [ ] **Q66** (Extra) Shield Standard protects against attacks at which layers?

## J. WiFi, CSMA/CA and error detection (6.2) — CRC is a syllabus numerical
*Notes: [[notes/Lecture_24_Lecture_22_WiFi_CSMACA_Detecting_Bit_Errors.pdf|Lecture 22 — WiFi, CSMA/CA, Bit Errors]]*

- [ ] **Q9** (Pattern) Message 110101, generator 1011.
  - (a) How many zero bits are appended, and why that many? Compute the CRC with XOR long division, showing every step. (6)
  - (b) Write the transmitted frame. The receiver gets it with the 4th bit from the left flipped: show the receiver's division and its conclusion. (4)
  - (c) Can the receiver correct the error? How is the frame recovered? Where does this check sit in an Ethernet frame? (2)
- [ ] **Q105** (Lecture) Compute the CRC for message 101110 with generator 1001, and write the frame that is sent.
- [ ] **Q106** (Lecture) The receiver's remainder is non-zero. What does the receiver do, and can it fix the frame?
- [ ] **Q27** (Pattern) CSMA/CD vs CSMA/CA.
  - (a) Draw the CSMA/CA timeline for two stations that both sense the channel idle, including backoff, the frozen countdown, DATA and ACK. (5)
  - (b) Why can't WiFi detect collisions the way Ethernet does? How does a WiFi station learn that its frame was lost? *(Lecture checkpoint.)* (4)
  - (c) Why did switches make collisions disappear on wired LANs? (3)
- [ ] **Q28** (Pattern) WiFi security and error detection.
  - (a) Compare WPA2 and WPA3: handshake, offline password guessing, forward secrecy. (4)
  - (b) "My WiFi is WPA3, so I don't need HTTPS." Correct this statement. (3)
  - (c) Compare parity, Internet checksum and CRC by strength and where each is used. (5)
- [ ] **Q74** (Extra) Which WPA version uses SAE?
- [ ] **Q75** (Extra) Does CRC correct errors?

## K. Physical layer and the Shannon limit (6.3) — syllabus numerical
*Notes: [[notes/Lecture_25_Lecture_23_The_Physical_Layer.pdf|Lecture 23 — The Physical Layer]]*

- [ ] **Q10** (Pattern) A channel has bandwidth 5 MHz and S/N = 63.
  - (a) State the formula with units for each term and compute the capacity. (4)
  - (b) Compute the capacity if S/N improves to 255, and separately if the bandwidth is doubled at S/N = 63. Which helps more? (5)
  - (c) Two channels have the same bandwidth but one is noisier. Which has higher capacity and why? Why is "bandwidth" not the same as "speed"? *(Lecture checkpoint.)* (3)
- [ ] **Q107** (Lecture) Compute the Shannon capacity by hand for B = 4 kHz and S/N = 255.
- [ ] **Q29** (Pattern) Transmission media and signal degradation.
  - (a) Compare twisted pair, coaxial, optical fibre and wireless on bandwidth, distance, interference and typical use. (6)
  - (b) Choose a medium for: a desk LAN, an undersea backbone, cable Internet to homes, campus mobility. Justify each. (4)
  - (c) Define attenuation, noise and distortion. (2)
- [ ] **Q76** (Lecture) Which medium is immune to electromagnetic interference and best for long backbone links?
- [ ] **Q77** (Extra) In C = B · log₂(1 + S/N), what are the units of C and B?

## L. Cloud at scale and the end-to-end trace (6.4–6.5)
*Notes: [[notes/Lecture_26_Lecture_24_Cloud_at_Scale.pdf|Lecture 24 — Cloud at Scale]]*

- [ ] **Q20** (Lecture) A user types `https://shop.example.com/cart`. The site uses Route 53, CloudFront, an ALB, and EC2 instances in two AZs inside private subnets. *(The lecture says: "this is what the end-sem will ask you to reason about end-to-end".)*
  - (a) Draw the end-to-end path from the browser to an EC2 instance, naming every service the request passes through. (5)
  - (b) List the steps in order (DNS, TCP, TLS, HTTP, load balancing, firewall checks, IP routing, ARP/Ethernet) with one line on what each does for this request. (5)
  - (c) One AZ fails. Trace what happens to the next request. (2)
- [ ] **Q108** (Lecture) Name three services a single HTTPS request to a CloudFront-fronted app passes through.
- [ ] **Q30** (Lecture) Connecting many VPCs.
  - (a) Six VPCs must all talk to each other. How many peering connections are needed? How many Transit Gateway attachments? Repeat for ten VPCs. Draw both designs for four VPCs. (6)
  - (b) VPC A is peered with B, and B with C. Can A reach C? What property is this? (2)
  - (c) An EC2 instance in a private subnet with no Internet path must read from S3. What do you add, and what are two benefits? (4)
- [ ] **Q78** (Lecture) Peering connections needed for 8 VPCs? Transit Gateway attachments?
- [ ] **Q79** (Extra) Is VPC peering transitive?
- [ ] **Q80** (Extra) VPN or Direct Connect: which is ready in minutes? Which never touches the Internet?
- [ ] **Q81** (Extra) Which routing protocol does Site-to-Site VPN use to exchange routes?

---

# 🟠 Tier 2 — High-frequency Weeks 1–6 revision

## M. TCP flow control and congestion control (3.2–3.3) — asked in the Mid Sem and the sample paper
*Notes: [[notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf|Reliable Data Transfer & Flow Control]] · [[notes/Lecture_10_TCP_Congestion_Control_Algorithms.pdf|TCP Congestion Control]] · Practice: [[CN_Mid_Sem_Subjective_2024]] (Q1) · [[CN_Mid_Sem_Quiz_2024]] (Q25)*

- [ ] **Q14** (Pattern) The receiver advertises a window of 8,000 bytes; the sender has 5,500 unacknowledged bytes in flight. cwnd is larger than rwnd. *(Same type as SP-C3.)*
  - (a) How many more bytes may the sender send now? Show the working. (3)
  - (b) Draw a sequence diagram of a zero-window advertisement, the sender's probing, and the window update after the application reads data. (5)
  - (c) Later the receiver has plenty of buffer but the sender sees three duplicate ACKs, and after that a timeout. How does the sender react to each, and why is this a different problem from (b)? (4)
- [ ] **Q15** (Pattern) cwnd = 1 MSS, ssthresh = 8 MSS. Slow start doubles cwnd each RTT; congestion avoidance adds 1 MSS per RTT; on 3 duplicate ACKs cwnd and ssthresh both become half of cwnd; on timeout ssthresh = cwnd/2 and cwnd = 1. *(Syllabus numerical.)*
  - (a) List cwnd for RTT 1 to 8 and mark where slow start ends. (4)
  - (b) Three duplicate ACKs arrive when cwnd = 12. Give cwnd and ssthresh, then cwnd for the next two RTTs. (4)
  - (c) A timeout occurs when cwnd = 8. Give ssthresh and cwnd for the next four RTTs. Draw the cwnd-vs-RTT graph for the whole trace. (4)
- [ ] **Q95** (Extra) Which window protects the receiver? Which protects the network?

## N. Reliable data transfer: Go-Back-N and Selective Repeat (3.2) — syllabus numerical
*Notes: [[notes/Lecture_09_Reliable_Data_Transfer_and_TCP_Flow_Control.pdf|Reliable Data Transfer & Flow Control]] · Practice: [[CN_Mid_Sem_Quiz_2024]] (Q12)*

- [ ] **Q16** (Pattern) Packets 0–7 are sent with window size 4. Packet 2 is lost on its first transmission; nothing else is lost. The sender keeps its window full and the timer for packet 2 expires after packets 3, 4 and 5 have been sent.
  - (a) Draw the sender/receiver timeline for Go-Back-N. What does the receiver do with 3, 4, 5? Count the total transmissions. (5)
  - (b) Repeat for Selective Repeat. Count the total transmissions. (4)
  - (c) Compare the ACK type and receiver buffering in the two schemes. (3)
- [ ] **Q94** (Extra) Go-Back-N or Selective Repeat: which resends only the lost packet?

## O. Ports, sockets and the TCP connection (3.1)
*Notes: [[notes/Lecture_08_The_Transport_Layer_Multiplexing_Ports_UDP_and_the_TCP_Conne.pdf|Transport Layer: Ports, UDP, TCP Connection]] · Practice: [[CN_Mid_Sem_Subjective_2024]] (Q4, Q5)*

- [ ] **Q33** (Pattern) Ports, sockets and demultiplexing. *(Same type as MS-5.)*
  - (a) A laptop runs a browser with two tabs to the same server, plus an email client. Draw the connections and show the 4-tuple of each. (5)
  - (b) "The destination IP already identifies the laptop, so ports are unnecessary." Explain why this is wrong. (4)
  - (c) Two different clients use the same source port to reach the same server port. How does the server tell them apart? (3)
- [ ] **Q34** (Pattern) TCP from handshake to teardown. *(Same type as MS-4.)*
  - (a) Draw the three-way handshake with sequence and acknowledgement numbers for client ISN 100 and server ISN 300. (4)
  - (b) Explain how TCP handles: out-of-order segments, a corrupted segment, a lost ACK, and a timeout. What is fast retransmit? (5)
  - (c) The client is done but the server still has data. Draw the close sequence. (3)
- [ ] **Q93** (Extra) The three messages of the TCP handshake?

## P. Load balancing and high availability (3.4)
*Notes: [[notes/Lecture_11_Cloud_Load_Balancing_ALB_vs_NLB_Elastic_Load_Balancing_and_H.pdf|Cloud Load Balancing]] · Practice: [[CN_Mid_Sem_Subjective_2024]] (Q2)*

- [ ] **Q32** (Pattern) `learn.example.com` must send `/api/*` to API servers and `/images/*` to content servers across two AZs. One API server crashes. *(Same type as MS-2.)*
  - (a) Draw client → DNS hierarchy → load balancer → target groups → healthy servers. (5)
  - (b) Explain the resolution path (root, TLD, authoritative) and what the root server returns. (3)
  - (c) Why can an NLB not replace the ALB here? What happens to the crashed server's traffic? (4)
- [ ] **Q38** (Pattern) Load balancing and high availability.
  - (a) Compare ALB and NLB on layer, routing decision, TLS termination and source IP. (5)
  - (b) Three targets, one fails its health check. What happens to new requests? Draw it. (3)
  - (c) What does Auto Scaling add, and why must instances be spread across AZs? (4)
- [ ] **Q113** (Lecture) Should we keep 100 servers running all day? What does an Auto Scaling Group do instead?
- [ ] **Q114** (Lecture) "No single point of failure": what if the load balancer itself fails?
- [ ] **Q96** (Extra) ALB or NLB for path-based routing with TLS termination?
- [ ] **Q97** (Extra) What is an Availability Zone?

## Q. Delay, loss and throughput (1.2) — syllabus numerical, asked in every paper
*Notes: [[notes/Lecture_02_Whiteboard.pdf|Lecture 2 whiteboard]] · Practice: [[End_Sem_Sample_Paper_2026]] (C5) · [[Re_contest_Subjective_Batch_E]] (Q1)*

- [ ] **Q17** (Pattern) An 8,000-bit packet crosses three links via two routers. Rates: 2 Mbps, 1 Mbps, 4 Mbps. Lengths: 400 km, 1,000 km, 200 km. Signal speed 2 × 10⁸ m/s. Ignore processing.
  - (a) Draw the path and compute transmission and propagation delay on each link. (5)
  - (b) Compute the end-to-end delay with no queuing, and with 10 ms of queuing at the first router. (3)
  - (c) What is the end-to-end throughput? If link 1 is upgraded to 10 Mbps, what changes in delay and in throughput? (4)
- [ ] **Q35** (Pattern) A platform's path has links of 80, 25, 10 and 40 Mbps. All backend servers sit in one Availability Zone. Delay rises at peak hours. *(Same type as RC-S1.)*
  - (a) Draw the path and identify the throughput. The 80 Mbps link is upgraded to 200 Mbps: what changes? (4)
  - (b) Explain the peak-hour delay and what happens when a queue is full. (4)
  - (c) What is the reliability risk and how do a load balancer and health checks fix it? Draw the improved design. (4)
- [ ] **Q82** (Extra) A router queue is full. What happens to the next packet?
- [ ] **Q83** (Extra) One-way propagation is 8 ms. RTT, ignoring everything else?
- [ ] **Q84** (Extra) Transmission delay of a 12,000-bit packet on a 10 Mbps link?
- [ ] **Q85** (Extra) Does upgrading a link's rate change its propagation delay?

## R. HTTP, caching, TLS and HTTPS (2.1–2.2, 2.4)
*Notes: [[notes/Lecture_05_Whiteboard.pdf|Lecture 5 whiteboard]] · [[notes/Lecture_06_Whiteboard.pdf|Lecture 6 whiteboard]] · [[notes/Lecture_07_Whiteboard.pdf|Lecture 7 whiteboard]] · Practice: [[End_Sem_Sample_Paper_2026]] (C4, C6) · [[CN_Subjective_Contest_1_Batch_E]]*

- [ ] **Q18** (Pattern) A browser holds a stale copy of `/results.html` that was served with `ETag: "a3"`. *(Same type as SP-C4.)*
  - (a) Draw the request it sends to revalidate, with the exact header and value. (4)
  - (b) Give the response status and body if the page is unchanged. What does the browser show? (4)
  - (c) Give the response if the ETag is now `"a4"`. What does the browser store? How does a CDN edge use the same idea? (4)
- [ ] **Q19** (Pattern) A user on café WiFi opens a banking site. An attacker on the same network intercepts traffic and offers a fake certificate. *(Same type as C1-S1 and SP-C6.)*
  - (a) Draw the HTTPS exchange: TCP handshake, TLS handshake, then HTTP. Mark where encryption starts. (5)
  - (b) Explain exactly why the attacker's certificate fails and what the browser checks. After the certificate is validated, what must still happen before data is encrypted? (4)
  - (c) In a Wireshark capture without keys, what can you still see for the HTTPS session, and which header carries the server name? What would you see if the site used plain HTTP? (3)
- [ ] **Q37** (Pattern) HTTP/1.1, HTTP/2, HTTP/3.
  - (a) Draw how three objects are fetched under each version. (5)
  - (b) What is head-of-line blocking in HTTP/1.1, what does HTTP/2 fix, and what problem remains? (4)
  - (c) How does HTTP/3 remove the remaining problem? (3)
- [ ] **Q86** (Extra) HTTP is stateless. How is a logged-in user tracked?
- [ ] **Q87** (Extra) Which HTTP/2 feature carries several requests on one connection?
- [ ] **Q88** (Extra) Which transport does HTTP/3 use?
- [ ] **Q89** (Extra) Status code for "not modified"? Which request header triggers it?
- [ ] **Q91** (Extra) Which tool captures HTTP request and response headers on the client?

---

# 🟢 Tier 3 — Quick skim

## X. DNS, CDNs and email (2.3–2.4)
*Notes: [[notes/Lecture_07_Whiteboard.pdf|Lecture 7 whiteboard]] · Practice: [[Quiz_04_DNS]]*

- [ ] **Q90** (Extra) DNS port? What does a root server return in iterative resolution?
- [ ] **Q92** (Extra) SMTP, POP3, IMAP: which pushes mail, which syncs across devices?
- [ ] **Q98** (Extra) Which AWS service gives you a virtual machine? Which gives DNS? Which is the CDN?

## Y. Protocol layers and network devices (1.3–1.4)
*Notes: [[notes/Lecture_03_Whiteboard.pdf|Lecture 3 whiteboard]] · [[notes/Lecture_04_Whiteboard.pdf|Lecture 4 whiteboard]] · Practice: [[Re_contest_Subjective_Batch_E]] (Q2) · [[CN_Contest_1_Bonus_Question_E]] · [[Quiz_03_OSI_Model]]*

- [ ] **Q36** (Pattern) Which layer is failing? *(Same type as RC-S2 and C1-S2.)*
  - (a) Two users on the same LAN can talk, but communication fails when one moves to another network. Which layer and device are involved? (4)
  - (b) A file reaches the right computer but can't be interpreted because of different data formats. Which layer? Data reaches the right host but the wrong application: which layer? (4)
  - (c) Draw encapsulation for an HTTP request, naming the data unit at each layer. How does layering let a browser keep working when the laptop moves from WiFi to Ethernet? (4)
- [ ] **Q99** (Extra) Name the data unit at the transport, network and link layers.

## Z. Internet structure and switching (1.1–1.2)
*Notes: [[notes/Lecture_01_Whiteboard.pdf|Lecture 1 whiteboard]] · [[notes/Lecture_02_Whiteboard.pdf|Lecture 2 whiteboard]] · Practice: [[Quiz_02_Circuit_Switching]] · [[Re_Contest_Bonus_Question_Batch_E]]*

- [ ] **Q100** (Extra) Why is packet switching better than circuit switching for bursty traffic?

---

## Answer key (final answers only)

Answers to the Tier 0 questions are in the papers themselves. For the rest:

<details><summary>Show final answers</summary>

- **Q1:** /27 (30 usable ≥ 25). Subnets .0, .32, .64, .96, .128, .160; e.g. .32/27 has hosts .33–.62, broadcast .63. Two spare (.192, .224).
- **Q2:** 100 → 172.16.8.0/25 (hosts .1–.126, bc .127); 50 → .128/26 (.129–.190, bc .191); 25 → .192/27 (.193–.222, bc .223); 10 → .224/28 (.225–.238, bc .239). Unallocated .240–.255.
- **Q3:** A computes 10.5.6.0/24, B computes 10.5.6.0/27 (range .0–.31). A sees B as local; B sees A (.200) as remote and sends to its gateway. Fix: B to /24.
- **Q3e:** A computes 192.168.10.0/24. B computes 192.168.10.128/26 (range .128–.191). A sees B as local; B sees A (.70) as remote. Fix: B to /24.
- **Q4:** Printer same subnet (needs printer's MAC); server different subnet (needs gateway's MAC). Frame: dest MAC = gateway's, dest IP = 172.16.9.10.
- **Q5:** A→C: learn A:1, flood 2,3,4. C→A: learn C:3, out port 1. B→A: learn B:2, out port 1. D broadcast: learn D:4, flood 1,2,3. A→D: out port 4 only.
- **Q6:** Destination MAC differs on each of the three links; destination IP never changes. Three ARP requests (laptop for R1, R1 for R2, R2 for server).
- **Q7:** Visit order A, B, C, D, E, F. Costs B=2, C=3, D=5, E=8, F=10, all with next hop B. After B–C fails: D costs 7 via C.
- **Q8:** D_X(Z) = min(9, 3 + 2) = 5 via Y. Count-to-infinity: B → 3, C → 4, B → 5.
- **Q9:** Append 3 zeros. Remainder 111. Sent 110101111. Flipped frame 110001111 gives a non-zero remainder, so the frame is discarded.
- **Q10:** 30 Mbps. S/N 255 → 40 Mbps. Double bandwidth → 60 Mbps.
- **Q13:** 192.168.1.10:51000 ↔ 203.0.113.5:51000; 192.168.1.11:51000 ↔ 203.0.113.5:(any other unique port, e.g. 51001).
- **Q14:** 8,000 − 5,500 = 2,500 bytes.
- **Q15:** RTT 1–8: 1, 2, 4, 8, 9, 10, 11, 12. After 3 dup ACKs: cwnd = ssthresh = 6, then 7, 8. After timeout: ssthresh 4; cwnd 1, 2, 4, 5.
- **Q16:** Go-Back-N 12 transmissions (0–5, then 2–5 again, then 6–7). Selective Repeat 9.
- **Q17:** Transmission 4, 8, 2 ms; propagation 2, 5, 1 ms. Total 22 ms; 32 ms with queuing. Throughput 1 Mbps. After upgrade: 18.8 ms, throughput still 1 Mbps.
- **Q22:** `2001:db8::42:0:0:1`; `fe80:0000:0000:0000:01ff:fe23:4567:890a`.
- **Q24:** 10.0.1.55 → firewall appliance (/24); 10.0.9.9 → local (/16); 8.8.8.8 → IGW.
- **Q30:** 6 VPCs: 15 peerings, 6 attachments. 10 VPCs: 45 peerings, 10 attachments.
- **Q34:** SYN seq=100; SYN-ACK seq=300, ack=101; ACK seq=101, ack=301.
- **Short questions:** Q41) /21. Q42) 30. Q43) 16. Q44) /20. Q45) 59 (AWS reserves 5). Q46) 172.16.32.0 and 172.16.47.255. Q47) No (.128 vs .0). Q78) 28 and 8. Q83) 16 ms. Q84) 1.2 ms. Q105) remainder 011, send 101110011. Q107) 32,000 bps. Q109) `2001:db8::1`. Q115) 2²⁴ − 2 = 16,777,214.

</details>
