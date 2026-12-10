# Circuit Switching, Packet Switching, Loss and throughput, Delay - Revision

- **Subject:** CN - E (Computer Networks)
- **Type:** Lecture revision quiz
- **Date:** 14 Aug 2026
- **Questions:** 5
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/tyzl77ecggg1
- **Quiz list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Quiz&subject=vkj9ehlvrwsn
- **Portal topic tags:** Circuit Switching, Packet Switching, Loss and throughput

---

## Questions

### Question 1/5

In the store-and-forward model, when can a router begin forwarding a packet to the next link?

- **A.** As soon as the first bit arrives
- **B.** Only after the entire packet has been received and checked
- **C.** After half the packet arrives
- **D.** Immediately, without waiting

---

### Question 2/5

One scenario where circuit switching is still preferable over packet switching?

- **A.** Downloading a large file — guaranteed bandwidth for the whole transfer
- **B.** A traditional PSTN voice call requiring guaranteed constant bandwidth with predictable delay
- **C.** Web browsing — packets need to be reserved
- **D.** DNS lookups — they require dedicated paths

---

### Question 3/5

A 10,000-bit packet crosses three links with rates 10 Mbps, 2 Mbps, and 5 Mbps. What are the three transmission delays and which link is the bottleneck?

- **A.** 1 ms, 5 ms, 2 ms — bottleneck is the 2 Mbps link
- **B.** 0.1 ms, 2 ms, 0.5 ms — bottleneck is the 5 Mbps link
- **C.** 1 ms, 5 ms, 2 ms — bottleneck is the 5 Mbps link
- **D.** 1 ms, 2 ms, 5 ms — bottleneck is the 10 Mbps link

---

### Question 4/5

A geostationary satellite link is advertised at 500 Mbps but feels sluggish for video calls. Which delay dominates, and why doesn't more bandwidth fix it?

- **A.** Queuing delay — more bandwidth adds queue space
- **B.** Propagation delay — the satellite orbits ~35,000 km up; d/s ≈ 240 ms one-way regardless of link rate
- **C.** Transmission delay — 500 Mbps is too low for HD video
- **D.** Processing delay — satellite routers are slow

---

### Question 5/5

Your home plan is 300 Mbps but a 4K stream still buffers. Where is the most likely bottleneck?

- **A.** The Internet backbone — tier-1 ISPs cannot handle 4K
- **B.** The bottleneck could be your WiFi radio, the streaming server's uplink, or a congested link inside your ISP — not necessarily your advertised plan speed
- **C.** Your router's DNS cache
- **D.** The CDN edge — they never cache 4K

---

## Topics covered

**Syllabus unit:** 1.2 Packet vs Circuit Switching — Delay, Loss and Throughput

- Store-and-forward: forward only after the whole packet arrives, Q1
- When circuit switching is still preferable (PSTN voice), Q2
- Transmission delay per link (L/R) and finding the bottleneck link, Q3
- Propagation delay dominates on a GEO satellite link (more bandwidth doesn't help), Q4
- Bottleneck may be WiFi, server uplink or ISP congestion, not the advertised plan, Q5
