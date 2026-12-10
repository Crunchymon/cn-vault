# CN | Re Contest | Comprehension | Batch E

- **Subject:** CN - E (Computer Networks)
- **Type:** Quiz contest
- **Date:** 15 Sep 2026
- **Questions:** 5
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/lg5x0efzyc9c
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn&contest-tab=quiz

---

## Questions

### Question 1/5

*XP: 2*

After the two link upgrades, StreamBox sees a clear increase in download throughput, but the delay during live interaction remains nearly unchanged. Which explanation best accounts for both observations?

- **A.** Upgrading Link Y removed the main throughput bottleneck, while long-distance propagation continued to contribute significantly to interactive delay.
- **B.** Upgrading Link X reduced propagation delay, while upgrading Link Y mainly reduced processing time at intermediate networking devices.
- **C.** Upgrading Link Y improved both throughput and propagation delay, but application processing prevented the latency reduction from becoming visible.
- **D.** Upgrading Link X removed the bottleneck, while Link Y mainly controlled the geographical distance travelled by the transmitted signal.

<details><summary>Answer</summary>

**Correct answer:** A

</details>

---

### Question 2/5

*XP: 2*

During HTTP/2 testing, loss of one TCP segment temporarily affects several active streams. Under HTTP/3, loss in one resource stream does not stop an unrelated stream. Which explanation best fits this behavior?

- **A.** HTTP/2 creates separate TCP connections for each stream, whereas HTTP/3 combines all traffic into one shared UDP flow.
- **B.** HTTP/2 multiplexes streams over shared TCP behavior, whereas HTTP/3 uses QUIC streams with stronger independence during packet loss.
- **C.** HTTP/2 processes resources sequentially over UDP, whereas HTTP/3 processes the same resources simultaneously over multiple TCP sessions.
- **D.** HTTP/2 retransmits only the affected application stream, whereas HTTP/3 avoids retransmission by ignoring packets that fail to arrive.

<details><summary>Answer</summary>

**Correct answer:** B

</details>

---

### Question 3/5

*XP: 2*

The load balancer receives a user request and selects a healthy backend server, but the request is rejected before reaching the backend service because of a security-rule change. Which conclusion is most appropriate?

- **A.** The routing decision is incorrect because successful backend selection cannot occur unless the security rule also permits the destination service.
- **B.** The load-balancing decision is incorrect because selecting a backend server should automatically allow every packet sent toward that server.
- **C.** The forwarding path may be correct while a separate filtering rule still rejects traffic based on the destination service port.
- **D.** The backend server must be unavailable because port-based rejection can occur only when the selected server stops accepting network traffic.

<details><summary>Answer</summary>

**Correct answer:** C

</details>

---

### Question 4/5

*XP: 2*

All three application servers become unavailable when the single Availability Zone hosting them fails. What does this reveal about the original deployment design?

- **A.** Multiple servers improved capacity, but placing every server in one fault domain left the application exposed to a zone-wide failure.
- **B.** Multiple servers improved redundancy, but using one load balancer prevented the application from automatically switching between different backend locations.
- **C.** Multiple servers reduced processing load, but deploying them inside one VPC prevented the application from surviving an Availability Zone failure.
- **D.** Multiple servers improved throughput, but assigning them to one subnet prevented the load balancer from distributing requests after any infrastructure failure.

<details><summary>Answer</summary>

**Correct answer:** A

</details>

---

### Question 5/5

*XP: 2*

After the browser successfully validates StreamBox's certificate, a developer claims that encrypted application data can begin immediately because the server's identity is already verified. Which response best evaluates the claim?

- **A.** A. The claim is correct because certificate validation also creates the shared encryption key required for all subsequent application communication.
- **B.** The claim is incorrect because identity verification must still be followed by establishment of shared key material for encrypted communication.
- **C.** The claim is incorrect because the server must encrypt all application data using only its public key after certificate verification completes.
- **D.** The claim is correct because HTTPS requires server authentication, while encrypted application data does not depend on shared session keys.

<details><summary>Answer</summary>

**Correct answer:** B

</details>

---

## Topics covered

**Syllabus units:** 1.2 Delay and Throughput; 2.1 HTTP; 2.2 TLS; 3.4 Load Balancing and Multi-AZ; 5.3 Firewalls

- Upgrading the bottleneck raises throughput but propagation delay stays, Q1
- HTTP/2 streams share TCP's loss behaviour; HTTP/3 (QUIC) streams are independent, Q2
- Correct forwarding path but a security rule rejects the destination port, Q3
- All servers in one AZ = one fault domain, Q4
- Certificate validation must be followed by shared key establishment, Q5
