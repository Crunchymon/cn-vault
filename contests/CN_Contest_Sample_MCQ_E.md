# CN_Contest|Sample|MCQ|E

- **Subject:** CN - E (Computer Networks)
- **Type:** Quiz contest
- **Date:** 03 Sep 2026
- **Questions:** 10
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/963krh7z5jq2
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn&contest-tab=quiz

---

## Questions

### Question 1/10

*XP: 3*

While sending data, each networking layer adds information needed for its own responsibility. At the receiver, the data is delivered correctly only if these additions are interpreted and removed in the proper order. Which description best captures what is happening?

- **A.** Every layer replaces all headers created by the layer above it
- **B.** The sender encapsulates data as it moves downward through the layers, and the receiver reverses the process through decapsulation
- **C.** Only the Application Layer adds information; lower layers forward the original message unchanged
- **D.** The receiver performs encapsulation again so that more headers are added before the application reads the message

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** **Correct Answer: B**

Encapsulation adds layer-specific information as data moves down the sender's protocol stack. The receiving stack performs the reverse operation, removing the appropriate information as data moves upward.

</details>

---

### Question 2/10

*XP: 3*

A client sends JSON data to an API and also indicates that it would prefer the response in JSON. A developer places both pieces of information into one HTTP header because "they both describe JSON." Why is this reasoning flawed?

- **A.** The format being sent and the format the client can accept describe different things and therefore belong to different request metadata
- **B.** HTTP headers cannot describe data formats at all
- **C.** The response format can be specified only in the URL
- **D.** A request body cannot contain JSON when headers are present

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

Content-Type describes the type of data being sent by the client, whereas Accept communicates formats the client can process in the response. Both may mention JSON, but they express different properties of the exchange.

</details>

---

### Question 3/10

*XP: 1*

0. What is the code snippet to change the class and let the stylesheet specify the details?

- **A.** timestamp.className = "highlight";
- **B.** timestamp.className = "change";
- **C.** timestamp.className = "specify";
- **D.** timestamp.className = "move";

<details><summary>Answer</summary>

**Correct answer:** A

</details>

---

### Question 4/10

*XP: 3*

An attacker can observe encrypted traffic but cannot understand its contents. Later, the attacker modifies data while it is in transit, and the receiving side must detect that the message is no longer exactly what the sender transmitted. Which security property is required in addition to keeping the contents secret?

- **A.** Authentication, because it only verifies the physical cable
- **B.** Integrity, because the receiver must detect unauthorized modification of the transmitted data
- **C.** Propagation, because the attacker changed the signal's travel time
- **D.** Availability, because encrypted data must always arrive faster

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** **Correct Answer: B**

Confidentiality prevents an observer from reading the information. Detecting whether the information was changed during transit is a different security goal: integrity.

</details>

---

### Question 5/10

*XP: 3*

A webpage contains HTML, CSS, JavaScript, and six images. A legacy design creates a fresh connection whenever another resource is needed. After changing the design, multiple resources can reuse an existing connection, reducing repeated setup work, but responses may still block behind an earlier slow response. Which change has most likely occurred?

- **A.** HTTP/3 was replaced by HTTP/1.0
- **B.** The system moved from HTTP/1.0-style separate connections toward HTTP/1.1 persistent connections
- **C.** The system replaced HTTP with peer-to-peer networking
- **D.** The system moved from TLS to plain HTTP because encryption caused the setup overhead

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** **Correct Answer: B**

HTTP/1.0 commonly required repeated connections for separate resources. HTTP/1.1 introduced persistent connections, reducing repeated setup while still retaining limitations such as ordered-response head-of-line blocking.

</details>

---

### Question 6/10

*XP: 3*

An HTTP client sends several requests without waiting for earlier responses. A developer includes operations that modify server state along with ordinary retrieval requests and assumes they are equally safe to pipeline. Why is this assumption dangerous?

- **A.** State-changing operations can have side effects, so treating them like safe retrieval operations can create incorrect application behavior
- **B.** State-changing methods cannot contain an HTTP body
- **C.** Only requests without URLs can be pipelined
- **D.** Retrieval requests use TCP while state-changing requests always use UDP

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

The lecture distinguishes safe methods used with HTTP/1.1 pipelining from methods such as POST or PUT that can change destination state. Their side effects make blindly treating them like safe retrievals problematic.

</details>

---

### Question 7/10

*XP: 3*

A long-running online meeting successfully transfers bits and packets, but after a temporary interruption the two systems lose track of the ongoing conversation and cannot properly resume the interaction. Routing and data representation remain correct. Which responsibility has most directly failed?

- **A.** Managing the establishment, continuity, synchronization, and termination of the communication session
- **B.** Selecting the physical cable used to transmit individual bits
- **C.** Choosing the route between different IP networks
- **D.** Translating an image from JPEG into PNG

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

The issue is not physical transmission, routing, or representation. The failure concerns maintaining and coordinating an ongoing communication conversation, which corresponds to the session-related responsibility discussed in the OSI lecture.

</details>

---

### Question 8/10

*XP: 3*

A shared link easily handles the average traffic generated by 500 users. However, when many users suddenly transmit at the same time, router queues grow and some packets are eventually dropped. Which statement best explains why this does not contradict the efficiency advantage of packet switching?

- **A.** Statistical sharing improves link utilization but does not guarantee that simultaneous traffic bursts will never exceed available buffering or capacity
- **B.** Packet switching guarantees capacity only when the number of users is greater than the number of routers
- **C.** Dropped packets prove that the network was actually using circuit switching
- **D.** Average traffic determines the maximum instantaneous traffic that can enter a router

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

Packet switching efficiently shares resources because users are usually not active simultaneously. That is a statistical assumption, not a guarantee. Simultaneous bursts can still create queues and buffer overflow.

</details>

---

### Question 9/10

*XP: 3*

A company wants one logically isolated AWS network containing two groups of machines in different Availability Zones. The groups should use different IP ranges but remain parts of the same controlled cloud network. Which design best matches this requirement?

- **A.** Create a separate AWS Region for every group because subnets cannot exist inside one logical network
- **B.** Create one VPC and divide its address range into subnets associated with the required Availability Zones
- **C.** Use one edge location as the private network and place both groups inside its cache
- **D.** Connect both groups to a physical hub because VPC routing is limited to one Availability Zone

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** **Correct Answer: B**

A VPC provides the logically isolated software-defined network. Its address space can be partitioned into subnets, and those subnets can be associated with different Availability Zones.

</details>

---

### Question 10/10

*XP: 3*

A browser requests /old-profile. The server wants clients to use /new-profile from now on because the resource has permanently changed location. In another case, /admin exists but the logged-in user is not permitted to access it. Why should these cases not produce the same type of HTTP response?

- **A.** The first is a redirection decision about where the resource now lives, while the second is an authorization decision even though the resource exists
- **B.** Both cases mean that the requested resource does not exist
- **C.** Both cases mean that the server encountered an internal processing failure
- **D.** The first concerns encryption while the second concerns TCP routing

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** **Correct Answer: A**

A permanently moved resource should direct the client to its new location, whereas a forbidden resource may exist normally but the server refuses authorization. These represent fundamentally different outcomes.

</details>

---

## Topics covered

**Syllabus units:** 1.2 Packet vs Circuit Switching; 1.3 Protocol Layers; 1.4 Network Devices and AWS Global Infrastructure; 2.1 HTTP and REST APIs; 2.2 TLS and HTTPS

- Encapsulation and decapsulation through the stack, Q1
- Session-layer responsibility (keeping a conversation going after an interruption), Q7
- Statistical multiplexing: efficient sharing, but bursts still overflow queues, Q8
- One VPC split into subnets in different AZs, Q9
- HTTP headers: Content-Type vs Accept, Q2
- DOM/class change from DevTools (web inspect lab), Q3
- HTTP/1.0 separate connections → HTTP/1.1 persistent connections (head-of-line blocking remains), Q5
- Pipelining: safe vs state-changing methods, Q6
- Status codes: permanent redirect vs forbidden, Q10
- Integrity as a separate goal from confidentiality, Q4
