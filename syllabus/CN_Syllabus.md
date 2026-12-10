# CN Syllabus (handbook outline)

Source: the course handbook pages, [[syllabus/CN_Syllabus_Computer_Networks.pdf|CN_Syllabus_Computer_Networks.pdf]]. There is no separate exam-wise syllabus doc for this subject; [[CN_Topic_Map]] works out exam coverage from the contest and mid-sem papers.

---

## 1. Course details

| | |
|---|---|
| Course title | Computer Networks |
| Course code | CSA223 (slides say CSAI321) |
| Programme | BTech CS & AI · BTech CS & DS (Batch 2024 — NST) |
| Credits | 4 |
| LTP | 2-1-2 |
| Mode | Regular classroom |
| Period | 12 weeks |
| Academic year / semester | 2026-27, Semester 5 |
| Category | Core |
| Portal courses | CN - E (lectures) and CN Lab - E |

## 2. Subject overview

- **Vision:** networking is the foundation every distributed AI system, microservice and real-time app depends on. The course teaches networking from first principles while building real cloud infrastructure on AWS.
- **Blended course:** every concept is taught traditionally (protocols, algorithms, packet captures) and through its AWS equivalent (VPC, Route 53, ALB, Security Groups).
- **Tools:** AWS Academy Learner Lab ($50 budget), Wireshark, Cisco Packet Tracer, Python.
- **Approach:** top-down, from the applications you use daily to the physical infrastructure.
- **Prerequisites:** Data Structures; basic Python.

**Guiding questions**
- What happens at each layer when you open Instagram or make a UPI payment?
- How does the same CIDR subnetting math apply to physical networks and AWS VPCs?
- Why does TCP ensure reliability while UDP sacrifices it for speed, and how do ALB/NLB use this?
- How do routing algorithms find paths across thousands of routers, and how do AWS Route Tables abstract this?
- What threats exist at each layer, and how do cloud tools (Security Groups, ACM, WAF) address them?

## 3. Educational objectives (summary)

1. **Understand** the OSI and TCP/IP layers; HTTP/HTTPS, DNS, TCP/UDP, IP, Ethernet and their AWS equivalents; cloud-native networking, P2P and wireless basics.
2. **Apply** IP addressing, CIDR subnetting and NAT (traditional and VPC); Wireshark, VPC Flow Logs, ping/traceroute/nslookup; firewalls, VPNs, Security Groups, NACLs, ACM.
3. **Analyze** delay, throughput and congestion; protocol behaviour in captures; attacks (MITM, DNS spoofing, DDoS) and countermeasures.
4. **Evaluate** multi-AZ designs for scalability, availability and security; TCP vs UDP, ALB vs NLB, Route 53 policies; on-prem vs cloud trade-offs.
5. **Create** multi-tier AWS architectures (VPC, public/private subnets, load balancers, DNS, TLS); subnetting, RIP/OSPF, SG/NACL configurations.

## 4. Programme outline (week plan)

| Weeks | Module | Traditional networking | Cloud networking (AWS) | Activities | Assessment |
|---|---|---|---|---|---|
| 1–2 | **How Does the Internet Actually Work?** | Internet architecture (edge vs core, access networks); packet vs circuit switching; OSI vs TCP/IP layers; delay, loss, throughput; devices (hubs, switches, routers, firewalls, load balancers); topologies (star, mesh, hybrid) | Regions, Availability Zones, Edge Locations; VPC as a software-defined network; Cloud Foundations Modules 1–4 | Wireshark: capture browsing, find DNS, TCP handshake, HTTP; traceroute to youtube.com. AWS: explore default VPC | Quiz: internet architecture, switching, layer model |
| 3–4 | **Applications You Use Every Day: HTTP, DNS and the Web** | HTTP/1.1, HTTP/2, HTTP/3; HTTPS and the TLS handshake; DNS (recursive vs iterative, record types); CDNs and caching; SMTP, POP3, IMAP; client-server vs P2P, APIs and REST | Route 53: managed DNS, routing policies (simple, weighted, latency, failover, geolocation) | Wireshark DNS lab; DevTools (headers, caching, certificate chain); AWS: build VPC + web server, Route 53 A and CNAME records | Assignment 1: HTTP protocol deep dive |
| 5–6 | **Reliable Delivery: How TCP Makes the Internet Reliable** | Multiplexing/demultiplexing (ports); UDP; TCP 3-way handshake and teardown; Go-Back-N, Selective Repeat; flow control (sliding window); congestion control (AIMD, slow start); TLS at the transport level | ALB (Layer 7, path/host routing); NLB (Layer 4, TCP/UDP); Elastic Load Balancing (health checks, target groups) | Wireshark TCP lab; Python UDP pinger and TCP echo server; AWS: ALB + Auto Scaling | **Mid-Semester Exam** (Weeks 1–6) |
| 7–8 | **Addressing the World: IP, Subnetting and Cloud Network Design** | IPv4 classful (historical) and CIDR; subnet masks, network/host bits; NAT and PAT; DHCP; ICMP (ping, traceroute); IPv6 and transition | VPC CIDR blocks; public vs private subnets, IGW and NAT Gateway; VPC route tables (local, IGW, NAT); AWS reserves 5 IPs per subnet | Subnetting worksheet (3-tier app); AWS: networking environment lab, Cafe VPC challenge; Python subnet calculator | Assignment 2: cloud network design (dev/staging/prod VPC) |
| 9–10 | **Finding the Path: Routing Algorithms and Network Security** | Dijkstra (link state), Bellman-Ford (distance vector); count-to-infinity; RIP, OSPF, BGP basics; stateful vs stateless firewalls; TLS/SSL, certificate chains, symmetric/asymmetric crypto; MITM, DNS spoofing, DDoS; WireGuard, IPSec, OpenVPN | Security Groups (stateful) vs NACLs (stateless); ACM; WAF and Shield; VPC Flow Logs | Python Dijkstra; Packet Tracer static and OSPF routing; AWS: SG + NACL for multi-tier, ACM certificate on ALB, Flow Logs | — |
| 11–12 | **The Physical Foundation and Cloud at Scale** | Data link: MAC, ARP, Ethernet (CSMA/CD), framing; WiFi 802.11, CSMA/CA, WPA2/WPA3; error detection (CRC, checksums); physical layer: media, encoding, Shannon capacity | VPC Peering; Transit Gateway; VPC Endpoints; Site-to-Site VPN and Direct Connect; CloudFront (edge caching, origin failover) | AWS: VPC Peering, CloudFront streaming; CRC and encoding exercises; final project presentations | Final project; **End-Semester Exam** (Weeks 1–12, emphasis on Weeks 7–12; includes scenario-based Wireshark and VPC diagram questions) |

The handbook says topics marked * are covered if time permits (none are marked in this outline).

## 5. Evaluation

| Component | Weight |
|---|---|
| Contests | 20% |
| Projects | 20% |
| Mid Semester | 20% |
| End Semester | 40% |

## 6. Readings and references

- Kurose, J. F., & Ross, K. W. (2021). *Computer Networking: A Top-Down Approach* (8th ed.). Pearson.
- Forouzan, B. A. (2017). *Data Communications and Networking* (5th ed.). McGraw-Hill Education.
- Coursera, Computer Networking: [course link](https://www.coursera.org/learn/computer-networking/home/module/1)
- Videos / online: none listed.
