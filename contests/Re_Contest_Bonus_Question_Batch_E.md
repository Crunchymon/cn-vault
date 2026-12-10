# CN | Re Contest | Bonus Question | Batch E

- **Subject:** CN - E (Computer Networks)
- **Type:** Quiz contest
- **Date:** 15 Sep 2026
- **Questions:** 1
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/2uaxe1fl9w2r
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn&contest-tab=quiz

---

## Questions

### Question 1/1

*XP: 3*

Match the following:

| # | Column A | Column B |
|---|---|---|
| 1 | Hundreds of users share the same link efficiently because most remain idle at different times. However, simultaneous traffic bursts can still create queues because no capacity was permanently reserved for individual users. | Allocating a shared transmission resource on demand among several independent flows, with no capacity permanently dedicated to any one of them |
| 2 | A router has already received most of a large packet and its outgoing interface is free, but transmission toward the next hop does not begin until the remaining part of the packet arrives. | Adherence to externally agreed representation and interaction conventions, allowing peers to interoperate independently of their internal realisation |
| 3 | A message reaches the intended computer through the correct route without corruption, but the receiving application cannot interpret it because the two endpoints used incompatible encoding and compression conventions. | Intermediate relay behaviour — a forwarding node fully receives each unit and then directs it onward toward a destination outside the local delivery scope |
| 4 | Two machines communicate normally while attached to the same local network. After one is moved behind another network, local frame forwarding alone is insufficient even though both end systems continue functioning correctly. |  |
| 5 | A webpage transfers several logically independent resources concurrently through one established connection. How does a single transport connection transfer multiple independent resources simultaneously without strict response sequencing? |  |
| 6 | A backend team changes its internal implementation without requiring frontend and third-party teams to change theirs, provided that the published operations, request structure, and response expectations remain consistent. |  |

<details><summary>Answer</summary>

**Correct matching:**
- Hundreds of users share the same link efficiently because most remain idle at different times. However, simultaneous traffic bursts can still create queues because no capacity was permanently reserved for individual users. → Allocating a shared transmission resource on demand among several independent flows, with no capacity permanently dedicated to any one of them
- A router has already received most of a large packet and its outgoing interface is free, but transmission toward the next hop does not begin until the remaining part of the packet arrives. → Intermediate relay behaviour — a forwarding node fully receives each unit and then directs it onward toward a destination outside the local delivery scope
- A message reaches the intended computer through the correct route without corruption, but the receiving application cannot interpret it because the two endpoints used incompatible encoding and compression conventions. → Adherence to externally agreed representation and interaction conventions, allowing peers to interoperate independently of their internal realisation
- Two machines communicate normally while attached to the same local network. After one is moved behind another network, local frame forwarding alone is insufficient even though both end systems continue functioning correctly. → Intermediate relay behaviour — a forwarding node fully receives each unit and then directs it onward toward a destination outside the local delivery scope
- A webpage transfers several logically independent resources concurrently through one established connection. How does a single transport connection transfer multiple independent resources simultaneously without strict response sequencing? → Allocating a shared transmission resource on demand among several independent flows, with no capacity permanently dedicated to any one of them
- A backend team changes its internal implementation without requiring frontend and third-party teams to change theirs, provided that the published operations, request structure, and response expectations remain consistent. → Adherence to externally agreed representation and interaction conventions, allowing peers to interoperate independently of their internal realisation

</details>

---

## Topics covered

**Syllabus units:** 1.2 Packet vs Circuit Switching; 1.3 Protocol Layers; 2.1 HTTP and REST APIs

- Match scenarios to principles, Q1:
  - statistical multiplexing (bursty users sharing a link; HTTP/2 streams on one connection)
  - store-and-forward relaying, and routers forwarding beyond the local network
  - agreed representation conventions (presentation layer, published API contracts)
