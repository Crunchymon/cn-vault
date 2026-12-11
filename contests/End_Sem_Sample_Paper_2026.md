# CN | End Sem | Sample Question Paper | 2026

- **Subject:** CN - E (Computer Networks), CSA01C3203, Semester 5
- **Type:** Sample paper for the End Sem (pen and paper), shared by the faculty on 1 Dec 2026
- **Duration:** 3 hours · **Marks:** 100 · scientific calculators are prohibited
- **Original file:** [[syllabus/CN_End_Sem_Sample_Paper.docx|CN_End_Sem_Sample_Paper.docx]]
- **Faculty solutions (shared 7 Dec 2026):** [[syllabus/CN_End_Sem_Sample_Paper_Solutions.pdf|CN_End_Sem_Sample_Paper_Solutions.pdf]]. They cover Section A, Section B and Section C Q1–Q3. The answers to Q4–Q6 below were written by Claude, not the faculty.

**General instructions (from the paper):** Write all answers in your answer booklet. Label each section and number your answers clearly. Scientific calculators are prohibited.

---

## Section A — Multiple Choice (15 × 2 = 30)

Answer all 15 questions. Write one option letter per question.

### Question A1
Packets reach an output interface faster than the interface can send them. Its queue is full. What can happen to the next packet arriving at that queue?

- **A.** It may be sent twice.
- **B.** It may be discarded.
- **C.** It may bypass the link.
- **D.** It may reset the interface.

<details><summary>Answer</summary>

**B.** The output queue is full, so the router drops the packet (tail drop). This is packet loss due to congestion.

</details>

### Question A2
Which physical layout connects every workstation to the same central switch using a separate cable for each workstation?

- **A.** Bus
- **B.** Ring
- **C.** Full mesh
- **D.** Star

<details><summary>Answer</summary>

**D.** Star.

</details>

### Question A3
An Ethernet hub receives a signal on one port. Under normal operation, where does the hub repeat the signal?

- **A.** On the incoming port only
- **B.** On the port used by the gateway
- **C.** On the port used by the destination
- **D.** On all other connected ports

<details><summary>Answer</summary>

**D.** A hub is a Layer-1 repeater with no MAC table, so it repeats the signal out of every port except the one it came in on.

</details>

### Question A4
A laptop has joined a LAN and needs an IPv4 address, subnet mask, and default gateway automatically. Which protocol provides these settings?

- **A.** ARP
- **B.** DNS
- **C.** DHCP
- **D.** ICMP

<details><summary>Answer</summary>

**C.** DHCP (DORA: Discover, Offer, Request, Ack) gives the IP address, subnet mask, default gateway and DNS server.

</details>

### Question A5
A router has a default route. When does it use that route to forward a packet?

- **A.** When the link is idle
- **B.** When no more specific route matches
- **C.** When the destination is on the same LAN
- **D.** When the packet carries a DNS request

<details><summary>Answer</summary>

**B.** The default route 0.0.0.0/0 has prefix length 0, so by longest prefix match it is used only when nothing else matches.

</details>

### Question A6
Two clients use the same TCP source port to contact the same server IP and port. They have different source IP addresses. Which field distinguishes their connections at the server?

- **A.** Server IP address
- **B.** Server port number
- **C.** Client port number
- **D.** Client IP address

<details><summary>Answer</summary>

**D.** A TCP connection is identified by the 4-tuple (source IP, source port, destination IP, destination port). Three are the same here; only the client IP differs.

</details>

### Question A7
A developer wants to check the HTTP request method and response headers for a page served over plain HTTP. Which tool can capture that exchange on the client machine?

- **A.** Wireshark
- **B.** ping
- **C.** traceroute
- **D.** dig

<details><summary>Answer</summary>

**A.** Wireshark captures packets on the client and decodes the HTTP method and headers. ping and traceroute only send probes; dig only queries DNS.

</details>

### Question A8
A server's IPv4 address changes, but users can still type the same domain name. Which service lets the administrator update the mapping without changing the name users type?

- **A.** DHCP
- **B.** SMTP
- **C.** DNS
- **D.** TCP

<details><summary>Answer</summary>

**C.** The administrator updates the A record (name → new IP).

</details>

### Question A9
A single HTTP/2 connection carries several requests and responses at the same time. Which feature makes that possible?

- **A.** DNS caching
- **B.** IP fragmentation
- **C.** TCP flow control
- **D.** Stream multiplexing

<details><summary>Answer</summary>

**D.** HTTP/2 breaks messages into frames with stream IDs and interleaves many streams over one TCP connection.

</details>

### Question A10
Why does HTTPS use TLS when a browser loads a page?

- **A.** To discover the server's IP
- **B.** To protect data in transit
- **C.** To assign the client's port
- **D.** To choose the packet route

<details><summary>Answer</summary>

**B.** TLS gives encryption, integrity and server authentication.

</details>

### Question A11
A static site serves the same large images to viewers in several countries. Which change can bring copies of those images closer to viewers?

- **A.** Cache images at CDN edge servers.
- **B.** Move all images to one origin server.
- **C.** Reduce the DNS record's TTL.
- **D.** Increase the origin server's storage.

<details><summary>Answer</summary>

**A.** Edge servers in many countries keep copies: shorter distance, lower latency, less load on the origin.

</details>

### Question A12
An application running in AWS needs a virtual machine on which the team can install and run its own web server. Which service provides that virtual machine?

- **A.** Amazon Route 53
- **B.** Amazon VPC
- **C.** Amazon EC2
- **D.** AWS Certificate Manager

<details><summary>Answer</summary>

**C.** EC2 gives virtual machines. Route 53 is DNS, VPC is the private network, ACM issues TLS certificates.

</details>

### Question A13
A load balancer's health check marks one of three registered backends unhealthy. The other two backends pass. What should the load balancer do with new requests?

- **A.** Send one third to each backend.
- **B.** Send traffic to the two healthy backends.
- **C.** Stop sending traffic to all backends.
- **D.** Send all requests to the failed backend.

<details><summary>Answer</summary>

**B.** The failed backend is taken out of rotation until it passes the health check again.

</details>

### Question A14
On a single link, propagation takes 8 ms each way. Ignore transmission, processing, and queuing. The destination replies immediately. What is the round-trip time?

- **A.** 4 ms
- **B.** 8 ms
- **C.** 12 ms
- **D.** 16 ms

<details><summary>Answer</summary>

**D.** 8 ms going + 8 ms coming back = 16 ms.

</details>

### Question A15
An IPv4 router receives a packet with TTL = 1. The packet is not addressed to the router. What does the router do when it tries to forward it?

- **A.** Drop it after decrementing TTL.
- **B.** Forward it with TTL set to 0.
- **C.** Forward it with TTL set to 1.
- **D.** Reset TTL before forwarding it.

<details><summary>Answer</summary>

**A.** TTL 1 − 1 = 0, so the packet is discarded and an ICMP "Time Exceeded" message goes back to the source. Traceroute uses this.

</details>

---

## Section B — Comprehension (5 × 2 = 10)

Read the scenario and answer all five fill-in-the-blank questions.

> A workstation connects to a lab switch. Its IPv4 address is 10.14.8.22/24, and its default gateway is 10.14.8.1. It sends data first to a lab server at 10.14.8.60/24 and then to a server at 10.14.9.20 on another subnet. Assume there is no NAT, the workstation has no other routes, and it has yet to learn any Ethernet addresses.

1. The workstation and the lab server are on the __________ IPv4 subnet (same or different).
2. To send an Ethernet frame directly to the lab server, the workstation needs the server's __________ address.
3. To forward traffic to the server at 10.14.9.20, the workstation first sends it to its default gateway at __________.
4. The workstation learns the Ethernet address for that gateway using __________.
5. The final IPv4 destination address in the packet sent toward the remote server is __________.

<details><summary>Answers</summary>

Working: /24 means mask 255.255.255.0, so the network is the first three numbers. Workstation: 10.14.8.0. Lab server: 10.14.8.0 (same). Remote server: 10.14.9.0 (different, so via the gateway).

1. **same**
2. **MAC** (hardware / Ethernet) address
3. **10.14.8.1**
4. **ARP**: it broadcasts "Who has 10.14.8.1?" and the gateway replies with its MAC
5. **10.14.9.20**: the destination IP does not change end to end; only the destination MAC in the frame is the gateway's

</details>

---

## Section C — Subjective (5 × 12 = 60)

Attempt exactly five of the six questions. Start each answer on a fresh page and answer its parts in order. Include a clear, labelled diagram for each answer, show intermediate working where applicable, and state any additional assumptions.

### Question C1 — Ethernet forwarding on a LAN
A printer, a desktop, and a laptop are connected to separate ports of one Ethernet switch. The switch's MAC address table is empty, but the desktop already knows the printer's MAC address. The desktop sends a unicast frame to the printer, and the printer replies.

- (a) Draw the topology and label each switch port. Trace the ports used by the first frame and the reply. (5 marks)
- (b) Show the MAC address table after each frame reaches the switch. (4 marks)
- (c) Explain how forwarding changes when the desktop sends another frame to the printer. (3 marks)

<details><summary>Answer (faculty solution, shortened)</summary>

Assume Printer on P1 (MAC AA-01), Desktop on P2 (BB-02), Laptop on P3 (CC-03).

- **(a)** Frame 1 enters on P2. The switch learns BB-02 → P2. AA-01 is not in the table, so the frame is an unknown unicast and is flooded out of P1 and P3 (never back out of P2). The printer accepts it; the laptop discards it. The reply enters on P1; the switch learns AA-01 → P1; BB-02 is known on P2, so it is forwarded out of P2 only.
- **(b)** Initially empty. After frame 1: BB-02 → P2. After the reply: BB-02 → P2 and AA-01 → P1. The laptop is not in the table because it has not sent anything; the switch learns only from source addresses.
- **(c)** Both MACs are now known, so the next frame is a known unicast: forwarded out of P1 only. The laptop gets nothing. If the entry ages out (about 300 s), the switch floods once and learns again.

</details>

### Question C2 — IPv4 subnet troubleshooting
A lab network uses 172.20.4.0/24. Host A is correctly configured as 172.20.4.18/24. Host B is configured as 172.20.4.34/28 by mistake. Both hosts connect to the same switch.

- (a) Draw the topology and label each host with its IPv4 address and prefix. Use each host's configured prefix to find the network address that host calculates for itself. (5 marks)
- (b) From each host's point of view, determine whether the other host is on the same subnet. Show your working. (4 marks)
- (c) Give the corrected prefix for Host B and explain how the correction lets both hosts treat each other as local. (3 marks)

<details><summary>Answer (faculty solution, shortened)</summary>

- **(a)** A: 172.20.4.18 AND 255.255.255.0 = 172.20.4.0, so network 172.20.4.0/24, broadcast .255, hosts .1–.254. B: /28 means mask 255.255.255.240, block size 16. 34 AND 240 = 32, so network 172.20.4.32/28, broadcast .47, hosts .33–.46.
- **(b)** A's view (/24): 172.20.4.34 falls in 172.20.4.0/24, so B is local. B's view (/28): 18 AND 240 = 16, so A is in 172.20.4.16, which is not B's network .32: A is remote. The decision is asymmetric. A reaches B directly; B hands its reply to its default gateway. With the usual gateway 172.20.4.1, even the gateway is outside B's /28, so the reply is lost.
- **(c)** Set B to 172.20.4.34/24. Both hosts now compute 172.20.4.0, each treats the other as local, they ARP for each other and the switch delivers the frames. No router is needed.

</details>

### Question C3 — TCP flow control during a file upload
A sender uploads a file over an established TCP connection. At one point, the receiver advertises a window of 6,000 bytes and the sender has 4,000 unacknowledged bytes in flight. Assume the congestion window is larger than the receive window throughout this example. Later the receiver advertises a window of zero.

- (a) Calculate how many additional bytes the sender can send before the next acknowledgement or window update. Show your working. (3 marks)
- (b) Draw a labelled sequence diagram showing a zero-window advertisement and a later window update after the receiving application reads data. Explain when normal data transmission can resume. (5 marks)
- (c) Explain how receiver flow control and network congestion control address different conditions. (4 marks)

<details><summary>Answer (faculty solution, shortened)</summary>

- **(a)** Effective window = min(cwnd, rwnd) = 6,000. Usable = 6,000 − 4,000 = **2,000 bytes**.
- **(b)** Buffer full → receiver sends an ACK with Win = 0. The sender stops sending new data and starts the persist timer. When it expires the sender sends a 1-byte window probe. If the buffer is still full the reply is Win = 0 again. When the application reads data, the receiver sends a window update (ACK with Win > 0) and the sender resumes at once.
- **(c)** Flow control protects the receiver's buffer: the receiver states its free space in the Window field (rwnd) of every ACK. Congestion control protects the network: the sender keeps cwnd itself and infers congestion from timeouts and duplicate ACKs (slow start, AIMD, fast retransmit, fast recovery). The sender's limit is min(cwnd, rwnd).

</details>

### Question C4 — HTTP cache revalidation
A browser has a stale cached copy of a course timetable. That copy was previously served with the header ETag: "v7". On the next visit, the browser checks whether its cached copy is still current.

- (a) Draw a request-and-response diagram showing the conditional request header and value the browser should send. (4 marks)
- (b) Show the response status and what the browser displays if the resource is unchanged. State whether the response includes the timetable body. (4 marks)
- (c) Show what the server returns if the timetable's ETag has changed to "v8". Explain what the browser does with the new response. (4 marks)

<details><summary>Answer (written by Claude; no faculty solution)</summary>

- **(a)** `GET /timetable` with the header `If-None-Match: "v7"`.
- **(b)** `304 Not Modified`, with no body. The browser shows its cached copy and marks it fresh again.
- **(c)** `200 OK` with the full new body and `ETag: "v8"`. The browser shows the new page and replaces the cached copy and its ETag.

</details>

### Question C5 — Latency along a multi-link path
A telemetry packet crosses three links from a sensor through two routers to a collector. Link propagation delays are 4 ms, 7 ms, and 3 ms. Each router adds 1 ms of processing delay. At busy times, the first router also adds 12 ms of queuing delay. Ignore transmission delay and other delays.

- (a) Draw and label the path with the delay values at the appropriate links or routers. (4 marks)
- (b) Calculate the one-way delay at quiet and busy times. Assume there is no queuing at quiet times. (4 marks)
- (c) The network team can halve the second link's propagation delay or remove the busy-time queue. Which change lowers the busy-time delay more? Show both results. (4 marks)

<details><summary>Answer (written by Claude; no faculty solution)</summary>

- **(b)** Quiet: 4 + 7 + 3 + 1 + 1 = **16 ms**. Busy: 16 + 12 = **28 ms**.
- **(c)** Halving link 2 (7 → 3.5 ms): 28 − 3.5 = **24.5 ms**. Removing the queue: **16 ms**. Removing the queue helps more.

</details>

### Question C6 — Comparing HTTP and HTTPS captures
In a lab, two browsers fetch the same page from the same test server. The first uses HTTP over TCP. The second uses HTTPS with TLS over TCP. The capture is taken at the client, and Wireshark has no TLS decryption keys.

- (a) Draw two labelled exchanges showing where the HTTP request and response occur in each case. Indicate where the TLS handshake takes place. (5 marks)
- (b) For each capture, state whether you can read the HTTP method, request path, and response headers. Give a reason. (4 marks)
- (c) Name one endpoint detail still visible in the HTTPS capture and identify the header that carries it. (3 marks)

<details><summary>Answer (written by Claude; no faculty solution)</summary>

- **(a)** HTTP: TCP handshake, then the HTTP request and response in plain text. HTTPS: TCP handshake, then the TLS handshake, then the HTTP request and response inside encrypted TLS records.
- **(b)** HTTP: all three are readable because nothing is encrypted. HTTPS: none are readable; they appear only as encrypted application data.
- **(c)** The server's IP address and port (IP and TCP headers) stay visible. The server's name is usually visible too, in the Server Name Indication field of the TLS ClientHello.

</details>

---

## Topics covered

**Syllabus units:** 1.2 Delay and Throughput; 1.4 Network Devices and Topologies; 2.1 HTTP; 2.2 TLS and HTTPS; 2.3 DNS; 2.4 CDNs and Caching; 3.1 Ports and the TCP Connection; 3.2 TCP Flow Control; 3.4 Load Balancing; 4.2 Subnetting; 4.3 DHCP; 4.4 ICMP and TTL; 5.2 Default Route; 6.1 MAC, ARP, Ethernet and Switching

- Full queue drops packets; star topology; hub repeats to all ports, A1–A3
- DHCP settings; default route; 4-tuple; Wireshark; DNS mapping, A4–A8
- HTTP/2 multiplexing; TLS purpose; CDN edge; EC2; health checks, A9–A13
- RTT from propagation delay; TTL = 1, A14–A15
- Same subnet or not, MAC address, default gateway, ARP, destination IP unchanged, Section B
- Switch MAC learning, flooding, forwarding, C1
- Subnet mismatch (/24 vs /28), each host's own view, C2
- Flow control, zero window, window update, flow vs congestion control, C3
- ETag revalidation, 304 vs 200, C4
- Multi-link delay with processing and queuing, C5
- HTTP vs HTTPS captures, SNI, C6
