# CN_MCQ | Contest 1 | Batch E

- **Subject:** CN - E (Computer Networks)
- **Type:** Quiz contest
- **Date:** 04 Sep 2026
- **Questions:** 10
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/ngqn2l8wzuqk
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn&contest-tab=quiz

---

## Questions

### Question 1/10

*XP: 3*

Two systems want to encrypt their communication using the same secret key, but they have never communicated before and are currently using an untrusted network. What is the main unresolved problem with using only symmetric encryption from the start?

- **A.** Symmetric encryption is unable to turn plaintext into ciphertext at all
- **B.** A different secret key is mathematically required for each direction of flow
- **C.** They still need a safe way to agree on the shared key
- **D.** Symmetric encryption works only when both systems share the same physical cable

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** Symmetric encryption assumes both parties already hold the same key; it says nothing about how they got it. On an untrusted network, sending that key in the clear hands it straight to an eavesdropper. This is the key-distribution problem, and it is why real systems bootstrap with asymmetric techniques such as Diffie-Hellman or RSA key exchange in the TLS handshake before switching to symmetric encryption for bulk data.

</details>

---

### Question 2/10

*XP: 3*

During a TLS handshake, what is the primary purpose of the server certificate?

- **A.** To increase the maximum IP packet size on the path
- **B.** To prove the server's identity using a trusted CA chain
- **C.** To assign the client a private IP address inside the local network
- **D.** To cache HTTP responses so repeat page loads are faster

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** The certificate binds the server's domain name to its public key and is signed by a Certificate Authority the client already trusts. The client validates the signature chain up to a trusted root, which is what stops an impostor from completing the handshake. Certificates play no role in addressing, caching, or packet sizing.

</details>

---

### Question 3/10

*XP: 3*

A download travels through serial connected links of 80 Mbps, 25 Mbps, 10 Mbps, and 40 Mbps. The first link is upgraded from 80 Mbps to 200 Mbps, but the download speed barely changes. Which explanation is most consistent with the network behavior?

- **A.** Upgrading one link forces all remaining links to run at 200 Mbps as well
- **B.** End-to-end throughput equals the average rate of all links on the path
- **C.** The 10 Mbps link still limits end-to-end throughput
- **D.** Only the last link on the path determines the throughput a user sees

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** End-to-end throughput on a path is governed by the slowest link, not the average and not any single position. Here the minimum was 10 Mbps before the upgrade and is still 10 Mbps after it, because the link that changed was never the constraint. Widening a non-bottleneck link cannot raise a rate that some other link caps.

</details>

---

### Question 4/10

*XP: 3*

A messaging application sends data only when users type, upload a photo, or make a call. During long idle periods, no data is sent. Why is packet switching a better fit than reserving a dedicated circuit for every user?

- **A.** Idle users' unused capacity is available to other users
- **B.** Each user gets a permanently reserved path with guaranteed capacity at all times
- **C.** Packet switching guarantees that no packet is ever delayed in the network
- **D.** Packet switching forces every user's data to follow one fixed route

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Messaging traffic is bursty: short activity separated by long silences. A reserved circuit would hold capacity idle for most of the session, so far fewer users could be supported on the same link. Packet switching uses statistical multiplexing, sending packets only when there are packets, so one user's silence is another user's bandwidth. It does not eliminate delay, since queues still build when bursts overlap.

</details>

---

### Question 5/10

*XP: 3*

An online shopping site uses HTTP. A student argues that because HTTP is stateless, the server can never support a shopping cart across multiple requests. What is the best correction?

- **A.** The argument is right, because a stateless protocol can store no user information at all
- **B.** The browser must hold a single TCP packet open for the whole shopping session
- **C.** The cart works only because HTTP/2 automatically remembers all earlier requests
- **D.** Cookies or session tokens tie separate stateless requests to one user session

<details><summary>Answer</summary>

**Correct answer:** D

**Explanation:** Statelessness is a property of the protocol, not of the application: the server is not required to remember anything about a request once it has answered it. That does not stop the application from keeping state. The client returns a cookie or token with every request, and the server uses it as a key to look up the cart in its own store, so each request stays self-contained while the session persists.

</details>

---

### Question 6/10

*XP: 2*

What is the main purpose of packet switching in the Internet?

- **A.** To share links by forwarding data in small units
- **B.** To reserve one dedicated circuit for each user for the whole session
- **C.** To send a complete file only after the connection has been closed
- **D.** To remove the need for routers in the network core

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Data is broken into packets that are forwarded hop by hop, so a single link can be shared statistically among many flows instead of being locked to one conversation. This is exactly the contrast with circuit switching, where capacity sits reserved whether or not it is used. Routers are what perform the forwarding, so they are essential rather than eliminated.

</details>

---

### Question 7/10

*XP: 2*

Which HTTP feature most directly reduces repeated connection setup compared with HTTP/1.0?

- **A.** Using UDP instead of TCP for all web page transfers
- **B.** Persistent (keep-alive) connections in HTTP/1.1
- **C.** Removing all request headers from every HTTP message
- **D.** Resolving domain names with ARP instead of DNS

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** HTTP/1.0 closed the TCP connection after each object, so every image, stylesheet, and script cost a fresh three-way handshake plus a new slow-start ramp. HTTP/1.1 keeps the connection open by default so many request-response pairs reuse one connection. Changing transport, stripping headers, or swapping DNS for ARP does nothing about setup cost.

</details>

---

### Question 8/10

*XP: 3*

A webpage loads HTML, CSS, JavaScript, and several images. Under one design, a slow response prevents later ready responses from being delivered because responses must leave in order. Which change most directly improves this at the application-protocol level?

- **A.** Go back to HTTP/1.0 and open a brand-new connection for every single file
- **B.** Use HTTP/2 multiplexing on a single connection
- **C.** Replace HTTP with a hub so that every response is broadcast to all hosts
- **D.** Increase the physical distance between the client and the server

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** The symptom described is head-of-line blocking in HTTP/1.1 pipelining, where responses must be returned in the order the requests were made, so one slow object stalls everything queued behind it. HTTP/2 breaks messages into frames belonging to independent streams and interleaves them over a single connection, so a stalled stream no longer blocks the others. The fix sits at the application protocol layer, which is what the question asks for.

</details>

---

### Question 9/10

*XP: 3*

A laptop receives network traffic correctly, but data intended for a video-call application is repeatedly delivered to the wrong application running on the same laptop. Routing to the laptop itself is correct. Which part of the communication process is most likely failing?

- **A.** Choosing the physical transmission medium for the link
- **B.** Selecting a path between two different networks
- **C.** Converting bits into radio signals on the wireless link
- **D.** Delivering data to the correct process on the host

<details><summary>Answer</summary>

**Correct answer:** D

**Explanation:** Packets are arriving at the right machine, so addressing and routing at the network layer are working. Handing an arriving segment to the right application on that machine is transport-layer demultiplexing, done using port numbers. A wrong port in the header or a socket bound to the wrong port sends the data to the wrong process while everything below keeps working.

</details>

---

### Question 10/10

*XP: 3*

In AWS, what is an Availability Zone (AZ)?

- **A.** One or more isolated data centres in one AWS Region
- **B.** A single AWS account that is shared across all Regions worldwide
- **C.** A subnet that automatically spans every AWS Region
- **D.** A public Internet exchange point operated by AWS

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** An AZ is one or more physically separate data centres within a single Region, each with independent power, cooling, and networking, linked to the other AZs in that Region over low-latency private connections. Spreading instances across AZs is what makes an application survive the loss of one facility. Accounts are global, and a subnet lives inside exactly one AZ.

</details>

---

## Topics covered

**Syllabus units:** 1.2 Packet vs Circuit Switching; 1.4 AWS Global Infrastructure; 2.1 HTTP; 2.2 TLS and HTTPS; 3.1 Multiplexing and Ports

- Symmetric encryption's key-distribution problem, Q1
- Server certificate proves identity via a trusted CA chain, Q2
- End-to-end throughput = bottleneck link (upgrading another link doesn't help), Q3
- Packet switching for bursty traffic; sharing links in small units, Q4, Q6
- HTTP is stateless; cookies/session tokens keep a cart, Q5
- HTTP/1.1 persistent connections, Q7
- HTTP/2 multiplexing fixes head-of-line blocking at the application layer, Q8
- Transport-layer demultiplexing to the right process, Q9
- AWS Availability Zone definition, Q10
