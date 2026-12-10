# CN End-Sem Question Bank (ranked by likelihood)

Questions only. Final answers for the numericals are in a collapsed block at the bottom so you can self-check; there is no theory here.

Related: [[CN_Study_Priority]] · [[CN_Topic_Map]]

## How the ranking was built

| Signal | Weight | What it says |
|---|---|---|
| End-sem sample practice paper (Dec 1) | Highest | Section C is always 3 parts (draw, compute/show, explain), 12 marks, **diagram compulsory**. Topics: switch MAC learning, subnet mismatch, TCP flow control, ETag caching, multi-link delay, HTTP vs HTTPS capture. Section B: same subnet, ARP, default gateway. |
| Syllabus "Numericals to Practise" | Very high | Delay and bottleneck throughput; CIDR and subnetting; Dijkstra and distance-vector tables; GBN/SR traces; cwnd evolution; CRC; Shannon. The sample paper skipped five of these, so they are still "unspent". |
| Lecture 24 closing slide | Very high | "End-Sem: Scenario-based · Weeks 7–12 focus" and, on the one-request trace, "this is what the end-sem will ask you to reason about end-to-end". |
| Mid-sem and contests (actually asked) | High | Subnetting (120 XP), flow vs congestion control, DNS + ALB/NLB diagram, TCP reliability, multiplexing, bottleneck + multi-AZ, layer failures, TLS vs MITM. |
| Time and material per topic | Medium | Security had 2 lectures + 2 labs; subnetting/VPC had 2 lectures + the last 5 lab sessions; NAT/DHCP had 1 lecture + 4 labs. |
| Mid-sem sample paper and sample numericals (Oct) | Medium | VLSM, longest-prefix match, cwnd trace, GBN vs SR, seq/ack numbers. Known from a summary, not read line by line. |

Tags used below: **[SP]** end-sem sample paper, **[NUM]** syllabus numericals list, **[MS]** mid-sem, **[C]** contest/re-contest, **[L]** lecture checkpoint or worked example, **[LAB]** lab/assignment.

**Order to work in:** Tier 1 top to bottom, then Tier 2, then use Tier 3 as a final-day check. Every Tier 1 and Tier 2 question is 12 marks: draw the diagram each time, because the paper demands one per answer.

---

## Tier 1: most likely (do all of these)

### Q1. Subnet design, equal subnets — [MS 120 XP] [NUM] [SP] [LAB ×5]
A college is given 192.168.80.0/24 and needs six lab networks, each with up to 25 devices.
- (a) Choose the prefix for the labs and justify it against the host requirement. (3)
- (b) For each of the six subnets list the network address, usable host range and broadcast address. (5)
- (c) Draw the network with switches and the device needed for labs to reach each other, with each subnet's range labelled. How many subnets are left spare? (4)

### Q2. Subnet design, unequal subnets (VLSM) — [NUM] [mid-sem sample]
You are given 172.16.8.0/24. Four departments need 100, 50, 25 and 10 hosts.
- (a) Allocate a subnet to each department, largest first, with prefix, network address, host range and broadcast. (7)
- (b) Which address range is left unallocated? (2)
- (c) Why would four equal subnets not work here? (3)

### Q3. Subnet mismatch troubleshooting — [SP Q2]
The lab network is 10.5.6.0/24. Host A is correctly set to 10.5.6.200/24. Host B is set to 10.5.6.20/27 by mistake. Both are on the same switch.
- (a) Draw the topology and compute the network address each host calculates for itself. (5)
- (b) From each host's point of view, is the other host local or remote? Show the working. What does B actually do with a packet for A? (4)
- (c) Give the fix and explain why it works. (3)

### Q4. Same subnet, ARP and default gateway (comprehension style) — [SP Section B] [L]
A laptop is 172.16.5.40/24 with default gateway 172.16.5.1. It sends data to a printer at 172.16.5.99 and then to a server at 172.16.9.10. No NAT, empty ARP cache.
- (a) For each destination, state whether it is on the same subnet and whose MAC address the laptop needs. (4)
- (b) Draw the ARP exchange for the server case: who is asked, how the request and reply are addressed (broadcast or unicast). (4)
- (c) In the frame leaving the laptop for the server, what are the destination MAC and the destination IP? Why won't an ARP request reach the server directly? (4)

### Q5. Switch MAC learning — [SP Q1] [L]
Hosts A, B, C, D are on ports 1, 2, 3, 4 of one switch. The MAC table is empty. Frames are sent in this order: A→C, C→A, B→A, D→broadcast.
- (a) Draw the topology. For each frame, list the ports it is sent out of. (5)
- (b) Show the MAC table after each frame. (4)
- (c) A now sends to D. What happens, and how would this differ on a hub? (3)

### Q6. One packet, many frames — [L checkpoint] [SP Section B]
A laptop (172.16.0.5) sends a packet to a server (203.0.113.9) through routers R1 and R2. No NAT.
- (a) Draw the path and write the source/destination IP and source/destination MAC on each of the three links. (6)
- (b) How many times does the destination MAC change, and how many times the destination IP? (2)
- (c) With all ARP caches empty, how many ARP requests happen and who sends each? (4)

### Q7. Dijkstra table — [NUM] [L worked example]
Routers A–F with link costs: A–B 2, A–C 5, B–C 1, B–D 6, C–D 2, C–E 7, D–E 3, D–F 8, E–F 2.
- (a) Draw the graph and run Dijkstra from A, showing the table step by step (visited set and tentative distances). (6)
- (b) Write A's forwarding table: destination, cost, next hop. (3)
- (c) Link B–C fails. What are A's new cost and next hop to D? Which protocol family floods this change to everyone? (3)

### Q8. Distance vector and count-to-infinity — [NUM] [L]
- (a) Routers X, Y, Z have costs X–Y 3, Y–Z 2, X–Z 9. Write each router's initial distance vector, then X's vector after one exchange. Show the Bellman-Ford calculation for D_X(Z). (5)
- (b) Line topology A–B–C, each link cost 1. Link A–B fails. Without split horizon, show B's and C's cost to A for the next three updates and name the problem. (4)
- (c) Explain split horizon and poisoned reverse using this topology. Draw what C advertises to B. (3)

### Q9. CRC by hand — [NUM] [L worked example]
Message 110101, generator 1011.
- (a) How many zero bits are appended, and why that many? Compute the CRC with XOR long division, showing every step. (6)
- (b) Write the transmitted frame. The receiver gets it with the 4th bit from the left flipped: show the receiver's division and its conclusion. (4)
- (c) Can the receiver correct the error? How is the frame recovered? Where does this check sit in an Ethernet frame? (2)

### Q10. Shannon capacity — [NUM] [L worked example]
A channel has bandwidth 5 MHz and S/N = 63.
- (a) State the formula with units for each term and compute the capacity. (4)
- (b) Compute the capacity if S/N improves to 255, and separately if the bandwidth is doubled at S/N = 63. Which helps more? (5)
- (c) Two channels have the same bandwidth but one is noisier. Which has higher capacity and why? Why is "bandwidth" not the same as "speed"? (3)

### Q11. Security Groups vs NACLs, three-tier design — [2 lectures] [LAB ×2] [C lab]
A VPC hosts a web tier (HTTPS from anyone), an app tier (port 8080) and a database tier (port 3306).
- (a) Draw the three-tier VPC with public, private and isolated subnets, showing where the SGs and NACLs sit. (4)
- (b) Write least-privilege Security Group rules for each tier. How do you avoid hardcoding IP addresses? (4)
- (c) Compare SG and NACL on: level, statefulness, rule types, evaluation order, return traffic. Which one blocks a single malicious IP range, and why can't the other? (4)

### Q12. The ephemeral-port failure — [L "#1 NACL mistake"] [LAB] [C re-contest Q3]
A NACL allows inbound TCP 8080 to an app subnet. Clients can send requests but never get replies. The Security Group is correct.
- (a) Draw the request and the reply with their port numbers and mark where the reply is dropped. (5)
- (b) Give the missing rule (direction, protocol, port range). (3)
- (c) Why did the Security Group not need the same extra rule? Explain stateful vs stateless using this case. (4)

### Q13. NAT, PAT and VPC route tables — [L] [LAB ×4]
Hosts 192.168.1.10 and 192.168.1.11 both use source port 51000 to reach 93.184.216.34:443 through a router whose public IP is 203.0.113.5.
- (a) Draw the path and fill in the PAT translation table for both flows. Which field lets the router send each reply to the right host? (5)
- (b) Name one thing NAT gains and one thing it breaks. (2)
- (c) A VPC has a public and a private subnet. Write both route tables. A private server needs OS updates but must accept no inbound connections: which gateway, where does it live, and what route? (5)

### Q14. TCP flow control and zero window — [SP Q3] [MS 80 XP] [LAB]
The receiver advertises a window of 8,000 bytes; the sender has 5,500 unacknowledged bytes in flight. cwnd is larger than rwnd.
- (a) How many more bytes may the sender send now? Show the working. (3)
- (b) Draw a sequence diagram of a zero-window advertisement, the sender's probing, and the window update after the application reads data. (5)
- (c) Later the receiver has plenty of buffer but the sender sees three duplicate ACKs, and after that a timeout. How does the sender react to each, and why is this a different problem from (b)? (4)

### Q15. TCP cwnd evolution — [NUM] [MS Q25] [sample numericals]
cwnd = 1 MSS, ssthresh = 8 MSS. Slow start doubles cwnd each RTT; congestion avoidance adds 1 MSS per RTT; on 3 duplicate ACKs cwnd and ssthresh both become half of cwnd; on timeout ssthresh = cwnd/2 and cwnd = 1.
- (a) List cwnd for RTT 1 to 8 and mark where slow start ends. (4)
- (b) Three duplicate ACKs arrive when cwnd = 12. Give cwnd and ssthresh, then cwnd for the next two RTTs. (4)
- (c) A timeout occurs when cwnd = 8. Give ssthresh and cwnd for the next four RTTs. Draw the cwnd-vs-RTT graph for the whole trace. (4)

### Q16. Go-Back-N vs Selective Repeat trace — [NUM] [MS Q12]
Packets 0–7 are sent with window size 4. Packet 2 is lost on its first transmission; nothing else is lost. The sender keeps its window full and the timer for packet 2 expires after packets 3, 4 and 5 have been sent.
- (a) Draw the sender/receiver timeline for Go-Back-N. What does the receiver do with 3, 4, 5? Count the total transmissions. (5)
- (b) Repeat for Selective Repeat. Count the total transmissions. (4)
- (c) Compare the ACK type and receiver buffering in the two schemes. (3)

### Q17. Delay and throughput — [SP Q5] [NUM] [MS ×2] [C ×3]
An 8,000-bit packet crosses three links via two routers. Rates: 2 Mbps, 1 Mbps, 4 Mbps. Lengths: 400 km, 1,000 km, 200 km. Signal speed 2 × 10⁸ m/s. Ignore processing.
- (a) Draw the path and compute transmission and propagation delay on each link. (5)
- (b) Compute the end-to-end delay with no queuing, and with 10 ms of queuing at the first router. (3)
- (c) What is the end-to-end throughput? If link 1 is upgraded to 10 Mbps, what changes in delay and in throughput? (4)

### Q18. HTTP cache revalidation — [SP Q4]
A browser holds a stale copy of `/results.html` that was served with `ETag: "a3"`.
- (a) Draw the request it sends to revalidate, with the exact header and value. (4)
- (b) Give the response status and body if the page is unchanged. What does the browser show? (4)
- (c) Give the response if the ETag is now `"a4"`. What does the browser store? How does a CDN edge use the same idea? (4)

### Q19. HTTP vs HTTPS on the wire, and TLS vs MITM — [SP Q6] [C Contest 1 subjective] [C MCQ ×3]
A user on café WiFi opens a banking site. An attacker on the same network intercepts traffic and offers a fake certificate.
- (a) Draw the HTTPS exchange: TCP handshake, TLS handshake, then HTTP. Mark where encryption starts. (5)
- (b) Explain exactly why the attacker's certificate fails and what the browser checks. After the certificate is validated, what must still happen before data is encrypted? (4)
- (c) In a Wireshark capture without keys, what can you still see for the HTTPS session, and which header carries the server name? What would you see if the site used plain HTTP? (3)

### Q20. The whole course in one request — [L "end-sem will ask you to reason about end-to-end"]
A user types `https://shop.example.com/cart`. The site uses Route 53, CloudFront, an ALB, and EC2 instances in two AZs inside private subnets.
- (a) Draw the end-to-end path from the browser to an EC2 instance, naming every service the request passes through. (5)
- (b) List the steps in order (DNS, TCP, TLS, HTTP, load balancing, firewall checks, IP routing, ARP/Ethernet) with one line on what each does for this request. (5)
- (c) One AZ fails. Trace what happens to the next request. (2)

---

## Tier 2: likely (do after Tier 1)

### Q21. Traceroute and TTL — [L] [SP MCQ 15]
- (a) Draw how traceroute finds a server three routers away: the TTL of each probe and the ICMP message that comes back. (5)
- (b) A traceroute shows replies for hops 1–6 and `* * *` for hops 7–9. Where do you start investigating, and what are two possible meanings of `* * *`? (4)
- (c) What does a router do with a packet that arrives with TTL = 1 and is not addressed to it? Name the four ICMP message types from class. (3)

### Q22. IPv6 — [L "your turn"]
- (a) Compress `2001:0db8:0000:0000:0042:0000:0000:0001`. Expand `fe80::1ff:fe23:4567:890a`. (4)
- (b) Why may `::` appear only once in an address? (2)
- (c) Give four things IPv6 changes compared with IPv4, and explain why NAT is no longer needed. How do IPv4 and IPv6 coexist today? (6)

### Q23. RIP vs OSPF vs BGP — [L] [LAB OSPF] [instructor's handwritten notes]
Two paths exist between two offices: 1 hop over a 600 ms satellite link, or 2 hops over 8 ms fibre.
- (a) Which path does RIP choose and which does OSPF choose? Why? Draw both. (4)
- (b) Compare RIP and OSPF on type, metric, convergence and suitable network size. What is RIP's hop limit? (4)
- (c) What is an autonomous system? Why does BGP choose by policy rather than shortest path? Pick the protocol for: a tiny LAN, a multi-building campus, two ISPs, traffic inside a VPC. (4)

### Q24. Route tables and longest-prefix match — [L] [SP MCQ 5] [mid-sem sample]
A route table has: 10.0.0.0/16 → local, 10.0.1.0/24 → firewall appliance, 0.0.0.0/0 → IGW.
- (a) Where do packets to 10.0.1.55, 10.0.9.9 and 8.8.8.8 go? Show the matching. (5)
- (b) What is the default route and when is it used? (2)
- (c) Static routes work until a link fails. Contrast what happens with static routes, with OSPF, and with an AWS route table. Where does BGP still appear in an AWS network? (5)

### Q25. Attacks and their defences — [L] [C Contest 1]
- (a) For MITM, DNS spoofing and DDoS: what trust does each exploit and what is the countermeasure? Draw the MITM flow. (6)
- (b) Match each threat to an AWS control: eavesdropping on HTTP, SQL injection in a login form, volumetric DDoS, unauthorised SSH from the Internet, a database sending data to an unknown IP, DNS redirect to a fake login. (6)

### Q26. VPNs and hybrid connectivity — [L ×2]
A company must connect its office data centre to an AWS VPC.
- (a) Draw both options: Site-to-Site VPN and Direct Connect. (4)
- (b) Compare them on setup time, cost, path, latency and encryption. Which fits a quick start, and which fits a steady 5 Gbps workload? (5)
- (c) Compare IPSec, WireGuard and OpenVPN with one use case each. (3)

### Q27. CSMA/CD vs CSMA/CA — [syllabus] [L checkpoint]
- (a) Draw the CSMA/CA timeline for two stations that both sense the channel idle, including backoff, the frozen countdown, DATA and ACK. (5)
- (b) Why can't WiFi detect collisions the way Ethernet does? How does a WiFi station learn that its frame was lost? (4)
- (c) Why did switches make collisions disappear on wired LANs? (3)

### Q28. WiFi security and error detection — [syllabus] [L]
- (a) Compare WPA2 and WPA3: handshake, offline password guessing, forward secrecy. (4)
- (b) "My WiFi is WPA3, so I don't need HTTPS." Correct this statement. (3)
- (c) Compare parity, Internet checksum and CRC by strength and where each is used. (5)

### Q29. Transmission media and signal degradation — [syllabus] [L] [instructor's fibre video]
- (a) Compare twisted pair, coaxial, optical fibre and wireless on bandwidth, distance, interference and typical use. (6)
- (b) Choose a medium for: a desk LAN, an undersea backbone, cable Internet to homes, campus mobility. Justify each. (4)
- (c) Define attenuation, noise and distortion. (2)

### Q30. Connecting many VPCs — [L checkpoint]
- (a) Six VPCs must all talk to each other. How many peering connections are needed? How many Transit Gateway attachments? Repeat for ten VPCs. Draw both designs for four VPCs. (6)
- (b) VPC A is peered with B, and B with C. Can A reach C? What property is this? (2)
- (c) An EC2 instance in a private subnet with no Internet path must read from S3. What do you add, and what are two benefits? (4)

### Q31. Reading VPC Flow Logs — [L activity]
A flow log shows a database host 10.0.3.80 sending to 198.51.100.7 on port 8443 every 30 seconds (ACCEPT), and many REJECT entries for port 22 across the web tier.
- (a) What is each pattern likely to be, and why is the first one alarming? (5)
- (b) Which controls would have prevented or detected each? (4)
- (c) Which fields does a flow log record? (3)

### Q32. DNS to the right backend — [MS 80 XP, diagram compulsory]
`learn.example.com` must send `/api/*` to API servers and `/images/*` to content servers across two AZs. One API server crashes.
- (a) Draw client → DNS hierarchy → load balancer → target groups → healthy servers. (5)
- (b) Explain the resolution path (root, TLD, authoritative) and what the root server returns. (3)
- (c) Why can an NLB not replace the ALB here? What happens to the crashed server's traffic? (4)

### Q33. Ports, sockets and demultiplexing — [MS 80 XP] [SP MCQ 6] [C]
- (a) A laptop runs a browser with two tabs to the same server, plus an email client. Draw the connections and show the 4-tuple of each. (5)
- (b) "The destination IP already identifies the laptop, so ports are unnecessary." Explain why this is wrong. (4)
- (c) Two different clients use the same source port to reach the same server port. How does the server tell them apart? (3)

### Q34. TCP from handshake to teardown — [MS 80 XP] [LAB list]
- (a) Draw the three-way handshake with sequence and acknowledgement numbers for client ISN 100 and server ISN 300. (4)
- (b) Explain how TCP handles: out-of-order segments, a corrupted segment, a lost ACK, and a timeout. What is fast retransmit? (5)
- (c) The client is done but the server still has data. Draw the close sequence. (3)

### Q35. Bottleneck, queuing and single-AZ risk — [C re-contest 10 marks] [C ×4]
A platform's path has links of 80, 25, 10 and 40 Mbps. All backend servers sit in one Availability Zone. Delay rises at peak hours.
- (a) Draw the path and identify the throughput. The 80 Mbps link is upgraded to 200 Mbps: what changes? (4)
- (b) Explain the peak-hour delay and what happens when a queue is full. (4)
- (c) What is the reliability risk and how do a load balancer and health checks fix it? Draw the improved design. (4)

### Q36. Which layer is failing? — [C re-contest 10 marks] [asked in almost every paper]
- (a) Two users on the same LAN can talk, but communication fails when one moves to another network. Which layer and device are involved? (4)
- (b) A file reaches the right computer but can't be interpreted because of different data formats. Which layer? Data reaches the right host but the wrong application: which layer? (4)
- (c) Draw encapsulation for an HTTP request, naming the data unit at each layer. How does layering let a browser keep working when the laptop moves from WiFi to Ethernet? (4)

### Q37. HTTP/1.1, HTTP/2, HTTP/3 — [C ×4] [SP MCQ 9]
- (a) Draw how three objects are fetched under each version. (5)
- (b) What is head-of-line blocking in HTTP/1.1, what does HTTP/2 fix, and what problem remains? (4)
- (c) How does HTTP/3 remove the remaining problem? (3)

### Q38. Load balancing and high availability — [MS ×5] [SP MCQ 13]
- (a) Compare ALB and NLB on layer, routing decision, TLS termination and source IP. (5)
- (b) Three targets, one fails its health check. What happens to new requests? Draw it. (3)
- (c) What does Auto Scaling add, and why must instances be spread across AZs? (4)

### Q39. DHCP — [L] [SP MCQ 4] [LAB]
- (a) Draw the DORA exchange and mark which messages are broadcasts. (5)
- (b) What four settings does a lease deliver? Why do leases expire? (4)
- (c) The DHCP server is on a different subnet from the clients. What is needed and why? (3)

### Q40. ARP spoofing and VLANs — [L]
- (a) Draw how an attacker uses a fake ARP reply to sit between a victim and the router. Why does this work? (6)
- (b) What does a VLAN do to a switch's broadcast domains, and what device lets two VLANs talk? (6)

---

## Tier 3: rapid fire (Section A and B style, 2 marks each)

Answer each in one line. Post-mid-sem items come first.

**Addressing and Unit 4**
1. Smallest prefix for 2,000 usable hosts?
2. Usable hosts with mask 255.255.255.224?
3. How many /24s fit in a /20?
4. Prefix of a block with 4,096 addresses?
5. Usable addresses in a /26 subnet on AWS? Why not 62?
6. Network and broadcast address of 172.16.37.200/20?
7. Are 10.1.2.130/25 and 10.1.2.120/25 on the same subnet?
8. The three private IPv4 ranges?
9. What makes a subnet "public" in AWS?
10. Which protocol gives a new laptop its IP, mask and gateway?
11. Which ICMP message powers ping? Which powers traceroute?
12. How many bits in an IPv6 address? In a MAC address?
13. A router gets a packet with TTL = 1 that is not for it. What happens?
14. When is the default route used?

**Routing and security (Unit 5)**
15. Which protocol runs between autonomous systems?
16. RIP's metric and maximum hop count? What does 16 mean?
17. Which algorithm does OSPF run? Which does RIP run?
18. True or false: you run OSPF inside an AWS VPC.
19. Name the fields of the 5-tuple.
20. SG or NACL: which is stateful? Which supports deny rules?
21. NACL rules are evaluated in what order?
22. Ephemeral port range used in class?
23. Which attack does DNSSEC stop? Which does TLS certificate validation stop?
24. WAF works at which layer? Name two things it blocks.
25. Which AWS service issues free auto-renewing TLS certificates?
26. Shield Standard protects against attacks at which layers?

**Link, physical, cloud (Unit 6)**
27. ARP maps what to what? Is the request broadcast or unicast? The reply?
28. Which address does a switch learn from: source or destination?
29. What does a switch do with a frame for an unknown destination MAC?
30. Name the fields of an Ethernet frame. What is the FCS?
31. A hub receives a signal on one port. Where does it repeat it?
32. Which topology connects every workstation to a central switch?
33. CSMA/CD is used on which medium? CSMA/CA on which?
34. Which WPA version uses SAE?
35. Does CRC correct errors?
36. Which medium is immune to electromagnetic interference?
37. In C = B · log₂(1 + S/N), what are the units of C and B?
38. Peering connections needed for 8 VPCs? Transit Gateway attachments?
39. Is VPC peering transitive?
40. VPN or Direct Connect: which is ready in minutes? Which never touches the Internet?
41. Which routing protocol does Site-to-Site VPN use to exchange routes?

**Pre-mid-sem (cheap marks)**
42. A router queue is full. What happens to the next packet?
43. One-way propagation is 8 ms. RTT, ignoring everything else?
44. Transmission delay of a 12,000-bit packet on a 10 Mbps link?
45. Does upgrading a link's rate change its propagation delay?
46. HTTP is stateless. How is a logged-in user tracked?
47. Which HTTP/2 feature carries several requests on one connection?
48. Which transport does HTTP/3 use?
49. Status code for "not modified"? Which request header triggers it?
50. DNS port? What does a root server return in iterative resolution?
51. Which tool captures HTTP request and response headers on the client?
52. SMTP, POP3, IMAP: which pushes mail, which syncs across devices?
53. The three messages of the TCP handshake?
54. Go-Back-N or Selective Repeat: which resends only the lost packet?
55. Which window protects the receiver? Which protects the network?
56. ALB or NLB for path-based routing with TLS termination?
57. What is an Availability Zone?
58. Which AWS service gives you a virtual machine? Which gives DNS? Which is the CDN?
59. Name the data unit at the transport, network and link layers.
60. Why is packet switching better than circuit switching for bursty traffic?

---

## Answer key (numericals only)

<details><summary>Show final answers</summary>

- **Q1:** /27 (30 usable ≥ 25). Subnets .0, .32, .64, .96, .128, .160; e.g. .32/27 has hosts .33–.62, broadcast .63. Two spare (.192, .224).
- **Q2:** 100 → 172.16.8.0/25 (hosts .1–.126, bc .127); 50 → .128/26 (.129–.190, bc .191); 25 → .192/27 (.193–.222, bc .223); 10 → .224/28 (.225–.238, bc .239). Unallocated .240–.255.
- **Q3:** A computes 10.5.6.0/24, B computes 10.5.6.0/27 (range .0–.31). A sees B as local; B sees A (.200) as remote and sends to its gateway. Fix: B to /24.
- **Q4:** Printer same subnet (needs printer's MAC); server different subnet (needs gateway's MAC). Frame: dest MAC = gateway's, dest IP = 172.16.9.10.
- **Q5:** A→C: learn A:1, flood 2,3,4. C→A: learn C:3, out port 1. B→A: learn B:2, out port 1. D broadcast: learn D:4, flood 1,2,3. A→D: out port 4 only.
- **Q6:** Destination MAC differs on each of the three links; destination IP never changes. Three ARP requests (laptop for R1, R1 for R2, R2 for server).
- **Q7:** Visit order A, B, C, D, E, F. Costs B=2, C=3, D=5, E=8, F=10, all with next hop B. After B–C fails: D costs 7 via C.
- **Q8:** D_X(Z) = min(9, 3 + 2) = 5 via Y. Count-to-infinity: B → 3, C → 4, B → 5.
- **Q9:** Append 3 zeros. Remainder 111. Sent 110101111. Flipped frame 110001111 gives remainder 111 (non-zero), so the frame is discarded.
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
- **Rapid fire:** 1) /21. 2) 30. 3) 16. 4) /20. 5) 59 (AWS reserves 5). 6) 172.16.32.0 and 172.16.47.255. 7) No (.128 vs .0). 38) 28 and 8. 43) 16 ms. 44) 1.2 ms.

</details>
