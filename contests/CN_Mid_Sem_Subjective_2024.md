# CN| Mid-Sem| Subjective| 2024

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 5
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/5: TCP Flow Control and Congestion Control

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** TCP Congestion Control

**Original link:** https://my.newtonschool.co/playground/subjective/nuuxf99ryvkj/

A server is transferring a large file to a client using TCP. Initially, acknowledgments arrive normally and the sender increases the amount of data in flight. After some time, the client becomes busy processing other tasks and advertises that it can accept less data. Later, the client has enough buffer space again, but the network becomes crowded. The sender first receives three duplicate ACKs for a missing segment and, at another point, experiences an ACK timeout.

Explain how TCP should react throughout this complete situation. Clearly distinguish the roles of flow control and congestion control, and explain how the flow control and congestion control methods collectively control the sender’s behaviour.  
Also explain why treating receiver overload and network congestion as the same problem would lead to an incorrect solution.

---

### Question 2/5: DNS, ALB, NLB and Target Groups

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** DNS

**Original link:** https://my.newtonschool.co/playground/subjective/yz15qd2icpm6/

**Diagram Compulsory:**

An online platform uses the domain `learn.example.com`. Its application has two groups of servers:

- `/api/*` requests must reach **API servers**
- `/images/*` requests must reach **content servers**

The servers are distributed across multiple Availability Zones. During operation, one API server crashes, while the remaining servers continue working normally.

The infrastructure team suggests replacing the current Application Load Balancer with a Network Load Balancer, arguing:

"Both distribute traffic, so the application will behave exactly the same."

**Draw a well-labelled end-to-end diagram in the sheet provided, beginning from the user's domain-name request and ending at the selected backend server. **

Your diagram must clearly show:

**Client → DNS resolution → Load Balancer → Target Groups → Healthy Servers across AZs **

Using your diagram, explain:

- The DNS resolution path through the DNS hierarchy.
- Why ALB and NLB cannot be treated as equivalent for this requirement.
- How `/api/*` and `/images/*` requests can be handled differently.

---

### Question 3/5: Subnetting 192.168.50.0/24

**Type:** Subjective Text AI · **Portal topic tag:** Subnetting

**Original link:** https://my.newtonschool.co/playground/subjective/3j6j6sffa516/

Diagram Compulsory

A college receives the address block:

192.168.50.0/24

It wants to create four separate networks, each supporting up to 50 devices. Devices inside the same network should communicate locally, while communication between the four networks must pass through the appropriate networking core device.

Explain the complete addressing and communication plan. Determine an appropriate CIDR prefix for each of the four networks, identify the network address, usable host range and broadcast address for every subnet, and justify why the chosen prefix satisfies the host requirement without unnecessarily wasting addresses.  

Draw a well-labelled network diagram in the given sheet showing the four subnets, switches and the device required for communication between the subnets. The diagram must clearly associate IP ranges with the corresponding subnet, rather than drawing only four generic LANs.

---

### Question 4/5: TCP Reliability from Establishment to Termination

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** TCP Handshake

**Original link:** https://my.newtonschool.co/playground/subjective/y6g3mi7lkz0b/

A client establishes a TCP connection with a server and starts transferring a large document. During transmission, the following events occur:

- Some segments arrive out of order.
- One received segment is corrupted.
- An acknowledgment for successfully received data is lost.
- The sender waits but does not receive the expected acknowledgment within the required time.
- After all data transfer is complete, the client wants to close the connection while the server still has a small amount of data left to send.

Justify how TCP handles these communication events from connection establishment to connection termination.

---

### Question 5/5: Multiplexing, Ports, Sockets and Demultiplexing

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** IP Address

**Original link:** https://my.newtonschool.co/playground/subjective/i8ko6kku12it/

A student's laptop simultaneously runs a browser, an email application and another network application. At the same time, the browser opens multiple conversations with the same remote server. All traffic leaving the laptop uses the same host IP address, and traffic returning from the network successfully reaches that laptop.  
A student argues:  
“Since the destination IP address already identifies the laptop, the network should automatically know which application should receive every incoming message. Port numbers and sockets are unnecessary.”  
Explain why this reasoning is incorrect. Starting from multiple application processes at the sender and ending at the correct process at the receiver, explain the roles of multiplexing and about the OSI layer it works on, source and destination port numbers, sockets, and demultiplexing. Also explain how multiple simultaneous conversations can involve the same destination IP while remaining distinguishable, and why routers forwarding packets toward the correct host do not themselves solve the problem of delivering received data to the correct application process.

---

## Topics covered

**Syllabus units:** 2.3 DNS; 3.1 Multiplexing and the TCP Connection; 3.2 Reliable Data Transfer and Flow Control; 3.3 TCP Congestion Control; 3.4 Load Balancing; 4.2 Subnetting

- Flow control vs congestion control through rwnd changes, 3 duplicate ACKs and a timeout, and why they're different problems (80 XP), Q1
- DNS hierarchy plus ALB vs NLB, path routing to target groups and healthy servers across AZs, with a diagram (80 XP), Q2
- Subnetting 192.168.50.0/24 into four networks of 50 hosts: prefix, network, host range, broadcast, router diagram (120 XP), Q3
- TCP reliability from handshake to teardown: out-of-order, corrupted and lost segments, lost ACKs, timeout, half-close (80 XP), Q4
- Multiplexing, ports, sockets and demultiplexing; why IP and routers alone can't pick the process (80 XP), Q5
