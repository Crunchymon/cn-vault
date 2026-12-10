# CN| Mid-Sem | Quiz| 2024

- **Subject:** CN - E (Computer Networks)
- **Type:** Quiz contest
- **Date:** 13 Oct 2026
- **Questions:** 25
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/gqav6xxbbgd1
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn&contest-tab=quiz

---

## Questions

### Question 1/25

*XP: 4*

Why does the DNS exchange appear first in the student's capture?

- **A.** The domain name must resolve to an IP address before TCP can connect
- **B.** The connection must be established before any name lookup can be sent
- **C.** The session keys must be derived before any lookup can be transmitted
- **D.** The browser must announce the request path before it opens a connection

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

The browser starts with a domain name, but the TCP connection requires a destination IP address. DNS therefore resolves www.shopkart.in before the browser can establish the TCP connection to the load-balancer address.

</details>

---

### Question 2/25

*XP: 4*

How many /24 subnets can the Mumbai VPC hold, and how many usable addresses does AWS leave in each?

- **A.** 256 subnets, with 251 usable addresses in each
- **B.** 256 subnets, with 254 usable addresses in each
- **C.** 128 subnets, with 254 usable addresses in each
- **D.** 65,536 subnets, with 251 usable addresses in each

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

Moving from /16 to /24 adds 8 subnet bits, giving 2^8 = 256 possible /24 subnets. A /24 contains 256 addresses, and AWS reserves five addresses in each subnet, leaving 251 available for use.

</details>

---

### Question 3/25

*XP: 4*

The unhealthy instance stops receiving traffic with no visible downtime. Which mechanism is chiefly responsible?

- **A.** The load balancer's target-group health check removing that target
- **B.** The Route 53 latency policy steering users to the other Region
- **C.** The CloudFront edge cache answering from a nearby edge location
- **D.** TCP retransmission recovering the packets that instance dropped

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

The load balancer periodically health-checks its targets. When an EC2 instance becomes unhealthy, it is removed from normal traffic distribution while requests continue to the remaining healthy instances.

</details>

---

### Question 4/25

*XP: 4*

Frankfurt users report that product images appear instantly but checkout feels slow. The best explanation and fix is

- **A.** images come from nearby CloudFront edges while checkout reaches Mumbai; serve checkout from Frankfurt too
- **B.** images come from nearby CloudFront edges while checkout reaches Mumbai; raise the cache TTL on the images
- **C.** checkout runs over UDP while images run over TCP; move checkout onto a connectionless transport as well
- **D.** checkout is being throttled by the load balancer health check; disable health checks on the checkout targets

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

CloudFront can serve cached images from an edge location close to Frankfurt users, while dynamic checkout requests may still need to reach the application Region. Serving checkout from the closer Frankfurt deployment would reduce the network distance for those dynamic requests.

</details>

---

### Question 5/25

*XP: 4*

The team proposes swapping the ALB for an NLB to shave latency. What would they primarily lose?

- **A.** Path-based routing and TLS termination, which require Layer 7 visibility
- **B.** Health checks and target groups, which require Layer 7 visibility
- **C.** Multi-AZ distribution and Auto Scaling, which require Layer 7 visibility
- **D.** Source-IP preservation and static IPs, which require Layer 7 visibility

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

An ALB understands HTTP-layer information such as host names and URL paths and can perform TLS termination. An NLB primarily operates at Layer 4 using TCP/UDP connection information and cannot provide the same application-aware path-routing behaviour.

</details>

---

### Question 6/25

*XP: 6*

A service must terminate HTTPS and send /api/* and /web/* to different backend fleets. Choose

- **A.** ALB, because it routes on HTTP host and path and terminates TLS
- **B.** NLB, because it routes on HTTP host and path and terminates TLS
- **C.** ALB, because it forwards raw TCP flows and preserves the source IP
- **D.** NLB, because it forwards raw TCP flows and preserves the source IP

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

An Application Load Balancer understands application-layer HTTP information such as URLs and paths and can perform TLS termination. An NLB operates at the transport layer and does not inspect URL paths for this type of routing.

</details>

---

### Question 7/25

*XP: 2*

An isolated cluster of data centres within an AWS Region is called an `[___]`.

*(Fill in the blanks: `___`)*

<details><summary>Answer</summary>

**Correct answers:** ___ = availability zone

</details>

---

### Question 8/25

*XP: 2*

Because HTTP is a stateless protocol, servers track a logged-in user across requests by sending a `[_]` in a response header, which the browser then returns on every subsequent request.

*(Fill in the blanks: `_`)*

<details><summary>Answer</summary>

**Correct answers:** _ = cookie

</details>

---

### Question 9/25

*XP: 6*

A multiplayer game sends 60 position updates per second and tolerates occasional loss. Switching it from UDP to TCP would most likely

- **A.** increase perceived lag, because retransmitting stale updates delays newer ones
- **B.** decrease perceived lag, because retransmitting lost updates repairs newer ones
- **C.** leave perceived lag unchanged, because each update fits inside one segment
- **D.** decrease bandwidth use, because acknowledgements replace repeated updates

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

For rapidly changing real-time data, an old position update may no longer be useful once a newer update exists. TCP's ordered reliable delivery and retransmission can introduce additional waiting, whereas UDP can tolerate occasional loss and prioritize timely delivery.

</details>

---

### Question 10/25

*XP: 4*

A router forwarding your packet does not read the HTTP request body because

- **A.** routers operate at the network layer and process only up to the IP header
- **B.** routers operate at the transport layer and process only up to the TCP header
- **C.** routers operate at the link layer and process only up to the frame header
- **D.** routers operate at the application layer but discard payload data by default

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

A router makes forwarding decisions at the Network Layer using IP information. The HTTP request belongs to the Application Layer and is not required for the router's normal packet-forwarding decision.

</details>

---

### Question 11/25

*XP: 2*

A TCP connection is established by a three-way handshake consisting of SYN, `[Packet_flag]` and ACK.

*(Fill in the blanks: `Packet_flag`)*

<details><summary>Answer</summary>

**Correct answers:** Packet_flag = syn-ack

</details>

---

### Question 12/25

*XP: 6*

Packets 5, 6, 7 and 8 are in flight and packet 5 is lost. On timeout,

- **A.** Go-Back-N resends 5, 6, 7, 8 while Selective Repeat resends only 5
- **B.** Go-Back-N resends only 5 while Selective Repeat resends 5, 6, 7, 8
- **C.** Go-Back-N resends only 5 and Selective Repeat also resends only 5
- **D.** Go-Back-N resends 5, 6, 7, 8 and Selective Repeat also resends all four

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

Go-Back-N retransmits the lost packet and subsequent unacknowledged packets in the window. Selective Repeat retransmits only the specific packet that was lost or timed out, avoiding unnecessary retransmissions of correctly received packets.

</details>

---

### Question 13/25

*XP: 4*

During iterative resolution of instagram.com, what does a root server return to the resolver?

- **A.** A referral to the .com TLD name servers
- **B.** The authoritative A record for the domain
- **C.** A cached response carrying a very short TTL
- **D.** A CNAME alias pointing back at the resolver

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

The root DNS server does not normally provide the final IP address for instagram.com. It directs the resolver toward the appropriate .com TLD name servers, which then direct it toward the authoritative server.

</details>

---

### Question 14/25

*XP: 4*

A 12,000-bit packet travels over a three-link store-and-forward path with link rates of 10 Mbps, 2 Mbps and 5 Mbps. Ignore processing, queuing and propagation delay. The transmission delay on each link is `[delay]` ms.

*(Fill in the blanks: `delay`)*

<details><summary>Answer</summary>

**Correct answers:** delay = 1.2

</details>

---

### Question 15/25

*XP: 2*

Which well-known port does DNS use?

- **A.** 22
- **B.** 25
- **C.** 53
- **D.** 80

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** **Correct Answer: C**

DNS commonly uses well-known port 53 for DNS queries and responses.

</details>

---

### Question 16/25

*XP: 2*

Load Balancer

| # | Column A | Column B |
|---|---|---|
| 1 | Load balancing based on HTTP/application-level information | ALB |
| 2 | Load balancing operating at Layer 4 | NLB |
| 3 | Suitable for very high-performance network-level traffic handling | TCP |
| 4 | Distributes HTTP requests among backend targets | Application Layer |
| 5 | Works with TCP connections as transport-level traffic |  |
| 6 | Understands application-layer HTTP characteristics |  |
| 7 | Operates without needing HTTP semantics |  |

<details><summary>Answer</summary>

**Correct matching:**
- Load balancing based on HTTP/application-level information → ALB
- Load balancing operating at Layer 4 → NLB
- Suitable for very high-performance network-level traffic handling → NLB
- Distributes HTTP requests among backend targets → ALB
- Works with TCP connections as transport-level traffic → TCP
- Understands application-layer HTTP characteristics → Application Layer
- Operates without needing HTTP semantics → NLB

</details>

---

### Question 17/25

*XP: 4*

A subnet must support 500 usable host addresses. The smallest prefix that fits is

- **A.** /22
- **B.** /23
- **C.** /24
- **D.** /25

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** **Correct Answer: B**

A /23 leaves 9 host bits, giving 2^9 = 512 total addresses and 510 usable host addresses after excluding the network and broadcast addresses. A /24 provides only 254 usable hosts, so /23 is the smallest suitable choice.

</details>

---

### Question 18/25

*XP: 2*

HTTP/2 removed application-level head-of-line blocking, yet one lost TCP segment still stalls every stream. HTTP/3 escapes this by

- **A.** running over QUIC on UDP, so streams are delivered independently
- **B.** running over TCP with larger windows, so losses are repaired sooner
- **C.** opening six parallel TCP connections, so a stalled one is bypassed
- **D.** compressing headers using HPACK, so fewer bytes must be resent

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

HTTP/2 multiplexes streams over one TCP connection, so TCP-level loss can still affect all of them. HTTP/3 uses QUIC over UDP with independent streams, allowing loss affecting one stream to avoid blocking unrelated streams in the same way.

</details>

---

### Question 19/25

*XP: 6*

A 3,000 km link is upgraded from 100 Mbps to 1 Gbps, but its propagation delay is unchanged. Why?

- **A.** Propagation delay depends on distance and signal speed, not on link rate
- **B.** Propagation delay depends on packet size and router speed, not on link rate
- **C.** Propagation delay depends on buffer occupancy at each hop, not on link rate
- **D.** Propagation delay depends on the number of intermediate hops, not on link rate

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

Propagation delay is determined by the physical distance travelled and the propagation speed of the signal. Increasing the link rate reduces transmission delay, but it does not make the signal travel faster through the medium.

</details>

---

### Question 20/25

*XP: 4*

TCP Congestion Control

| # | Column A | Column B |
|---|---|---|
| 1 | Congestion window starts small and increases rapidly | Flow Control |
| 2 | Congestion window increases approximately linearly after initial phase | Slow Start |
| 3 | Sender multiplicatively decreases its sending window after congestion | AIMD |
| 4 | Sender increases its window additively during congestion avoidance | Congestion Avoidance |
| 5 | Sender changes transmission rate in response to network congestion | Congestion Control |
| 6 | Receiver's advertised window limits unacknowledged data |  |
| 7 | Initial phase rapidly probes available network capacity |  |

<details><summary>Answer</summary>

**Correct matching:**
- Congestion window starts small and increases rapidly → Slow Start
- Congestion window increases approximately linearly after initial phase → Congestion Avoidance
- Sender multiplicatively decreases its sending window after congestion → AIMD
- Sender increases its window additively during congestion avoidance → AIMD
- Sender changes transmission rate in response to network congestion → Congestion Control
- Receiver's advertised window limits unacknowledged data → Flow Control
- Initial phase rapidly probes available network capacity → Slow Start

</details>

---

### Question 21/25

*XP: 4*

Protocols

| # | Column A | Column B |
|---|---|---|
| 1 | A client sends a request, but the communication mechanism does not maintain a session state between successive requests. The application itself must carry any required context. | HTTPS |
| 2 | A transport mechanism prioritizes speed and low overhead, while accepting that lost or reordered datagrams may need to be handled by the application. | UDP |
| 3 | A mail client needs to keep messages synchronized across multiple devices, with message state maintained on the server. | IMAP |
| 4 | A browser accesses a web resource where the application data must be protected against interception and the server's identity must be established before exchanging sensitive information. | TCP |
| 5 | A mail server needs to relay an outgoing message toward another mail server rather than provide a synchronized mailbox to the user's mail client. | SMTP |
| 6 | A user downloads messages locally and primarily works with the local copy rather than continuously synchronizing mailbox state across devices. |  |
| 7 | An application needs a transport service where delivery is connection-oriented, reliable, and ordered. |  |
| 8 | A transport protocol is selected when the application can tolerate loss and wants to avoid the overhead of establishing a connection. |  |

<details><summary>Answer</summary>

**Correct matching:**
- A client sends a request, but the communication mechanism does not maintain a session state between successive requests. The application itself must carry any required context. → HTTPS
- A transport mechanism prioritizes speed and low overhead, while accepting that lost or reordered datagrams may need to be handled by the application. → UDP
- A mail client needs to keep messages synchronized across multiple devices, with message state maintained on the server. → IMAP
- A browser accesses a web resource where the application data must be protected against interception and the server's identity must be established before exchanging sensitive information. → HTTPS
- A mail server needs to relay an outgoing message toward another mail server rather than provide a synchronized mailbox to the user's mail client. → SMTP
- A user downloads messages locally and primarily works with the local copy rather than continuously synchronizing mailbox state across devices. → IMAP
- An application needs a transport service where delivery is connection-oriented, reliable, and ordered. → TCP
- A transport protocol is selected when the application can tolerate loss and wants to avoid the overhead of establishing a connection. → UDP

</details>

---

### Question 22/25

*XP: 4*

Select correct choices out of below

| # | Column A | Column B |
|---|---|---|
| 1 | The receiver's advertised window shrinks even though the network path has abundant unused capacity. | Receiver-limited transmission — Flow Control |
| 2 | The sender's congestion window decreases after evidence that packets are being lost because the network cannot sustain the current sending rate. | AIMD |
| 3 | The sender may have a large congestion window, but transmission is still restricted because the receiver advertises very little available buffer space. | Network-limited transmission — Congestion Control |
| 4 | Multiple independent TCP senders simultaneously increase their rates, causing queues in an intermediate router to grow until packet loss occurs. | Slow Start |
| 5 | A receiver continuously processes incoming data fast enough, but the sender must still reduce its rate because competing flows are consuming the bottleneck link. |  |
| 6 | The network path is uncongested, but the sender cannot place additional unacknowledged bytes on the wire because the receiving application is consuming data slowly. |  |
| 7 | After detecting network congestion, TCP reduces its sending rate and subsequently increases it gradually as conditions permit. |  |
| 8 | At the beginning of a connection, TCP increases its sending rate rapidly rather than immediately operating at its long-term congestion-avoidance rate. |  |

<details><summary>Answer</summary>

**Correct matching:**
- The receiver's advertised window shrinks even though the network path has abundant unused capacity. → Receiver-limited transmission — Flow Control
- The sender's congestion window decreases after evidence that packets are being lost because the network cannot sustain the current sending rate. → AIMD
- The sender may have a large congestion window, but transmission is still restricted because the receiver advertises very little available buffer space. → Receiver-limited transmission — Flow Control
- Multiple independent TCP senders simultaneously increase their rates, causing queues in an intermediate router to grow until packet loss occurs. → Network-limited transmission — Congestion Control
- A receiver continuously processes incoming data fast enough, but the sender must still reduce its rate because competing flows are consuming the bottleneck link. → Network-limited transmission — Congestion Control
- The network path is uncongested, but the sender cannot place additional unacknowledged bytes on the wire because the receiving application is consuming data slowly. → Receiver-limited transmission — Flow Control
- After detecting network congestion, TCP reduces its sending rate and subsequently increases it gradually as conditions permit. → AIMD
- At the beginning of a connection, TCP increases its sending rate rapidly rather than immediately operating at its long-term congestion-avoidance rate. → Slow Start

</details>

---

### Question 23/25

*XP: 6*

A startup runs one EC2 instance in one Availability Zone. Which change best protects it against a single data-centre failure?

- **A.** Place instances in two AZs behind a multi-AZ load balancer
- **B.** Place two instances in the same AZ behind a load balancer
- **C.** Move to a larger instance type with more CPU and memory
- **D.** Put a CDN in front so static assets are cached at the edge

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

Multiple instances in different Availability Zones remove the single-AZ failure point. A multi-AZ load balancer can direct traffic to available instances when one Availability Zone becomes unavailable.

</details>

---

### Question 24/25

*XP: 4*

IPv4 CIDR

| # | Column A | Column B |
|---|---|---|
| 1 | A block contains 1024 total IPv4 addresses. Its prefix length is required. | /22 |
| 2 | 172.16.32.0/21 is divided into equal-sized subnets, each containing 256 total addresses. Determine the resulting prefix. | /27 |
| 3 | A subnet uses 255.255.255.240. Determine the number of usable host addresses available in each subnet. | /19 |
| 4 | A /18 network is divided into /22 networks. Determine the number of resulting subnets. | /24 |
| 5 | An organization needs at least 1000 usable hosts per subnet. Select the smallest suitable CIDR block. | /25 |
| 6 | A /24 network is divided into subnets supporting 30 usable hosts each. Determine the new prefix. | /20 |
| 7 | 192.168.64.0/18 is divided into /21 networks. Determine how many equal-sized networks result. | /21 |
| 8 | A subnet has 13 host bits. Determine its CIDR prefix. | /23 |
| 9 | A /19 network is divided into /25 networks. Determine the number of resulting subnets. | /28 |
| 10 | A network has 8192 total addresses. Determine its prefix length. |  |

<details><summary>Answer</summary>

**Correct matching:**
- A block contains 1024 total IPv4 addresses. Its prefix length is required. → /23
- 172.16.32.0/21 is divided into equal-sized subnets, each containing 256 total addresses. Determine the resulting prefix. → /24
- A subnet uses 255.255.255.240. Determine the number of usable host addresses available in each subnet. → /28
- A /18 network is divided into /22 networks. Determine the number of resulting subnets. → /20
- An organization needs at least 1000 usable hosts per subnet. Select the smallest suitable CIDR block. → /20
- A /24 network is divided into subnets supporting 30 usable hosts each. Determine the new prefix. → /27
- 192.168.64.0/18 is divided into /21 networks. Determine how many equal-sized networks result. → /22
- A subnet has 13 host bits. Determine its CIDR prefix. → /21
- A /19 network is divided into /25 networks. Determine the number of resulting subnets. → /25
- A network has 8192 total addresses. Determine its prefix length. → /19

</details>

---

### Question 25/25

*XP: 4*

A TCP connection has **MSS = 1000 bytes**, `cwnd = 1 MSS`, and `ssthresh = 16 MSS`.

**Assume:**

- Slow Start: `cwnd` doubles every RTT.
- Congestion Avoidance: `cwnd` increases by 1 MSS per RTT.
- 3 Duplicate ACKs: `cwnd` and `ssthresh` become half of the current `cwnd`.
- Timeout: `ssthresh` becomes half of the current `cwnd`, and `cwnd` resets to 1 MSS.

During the connection, `cwnd` reaches **16 MSS**, then **10 MSS**, and finally **5 MSS**. The losses are detected by **3 duplicate ACKs, timeout, and 3 duplicate ACKs**, respectively.

**What are the final values of `cwnd` and `ssthresh`?**

- **A.** Cwnd = 1 MSS, ssthresh = 2.5 MSS
- **B.** Cwnd = 2.5 MSS, ssthresh = 2.5 MSS
- **C.** Cwnd = 5 MSS, ssthresh = 2.5 MSS
- **D.** Cwnd = 2.5 MSS, ssthresh = 5 MSS

<details><summary>Answer</summary>

**Correct answer:** B

</details>

---

## Topics covered

**Syllabus units:** 1.2–1.4; 2.1–2.4; 3.1–3.4; 4.1–4.2 (everything up to subnetting and VPC)

- Delay: per-link transmission delay (12,000 bits at 10 Mbps = 1.2 ms), propagation delay independent of link rate, Q14, Q19
- Routers work at the network layer only, Q10
- AWS Availability Zone (fill-in), Q7
- HTTP cookies for state (fill-in), Q8
- HTTP/3 over QUIC/UDP removes TCP head-of-line blocking, Q18
- DNS resolution before TCP, root server returns a TLD referral, DNS port 53, Q1, Q13, Q15
- CloudFront edge caching vs dynamic checkout from a far Region, Q4
- Protocol choice by scenario: stateless HTTP(S), UDP, TCP, IMAP, SMTP (match), Q21
- UDP vs TCP for a real-time game, Q9
- TCP handshake SYN, SYN-ACK, ACK (fill-in), Q11
- Go-Back-N vs Selective Repeat retransmission, Q12
- Slow start, congestion avoidance, AIMD, flow control (match), Q20
- Receiver-limited (flow control) vs network-limited (congestion control) (match), Q22
- cwnd/ssthresh trace through 3-dup-ACK, timeout, 3-dup-ACK, Q25
- Target-group health checks remove an unhealthy instance, Q3
- ALB vs NLB: Layer 7 path routing and TLS termination, Q5, Q6, Q16
- Multi-AZ behind a load balancer survives a data-centre failure, Q23
- Smallest prefix for 500 hosts (/23), Q17
- CIDR numericals: prefix from block size, host count, splitting blocks (match), Q24. The portal's answer key for Q24 looks wrong for several rows (e.g. 1024 addresses is /22, not /23); work them out yourself.
- /16 VPC into /24 subnets: 256 subnets, 251 usable each after AWS's 5 reserved, Q2
