# CN Contest 1 | Bonus Question | E

- **Subject:** CN - E (Computer Networks)
- **Type:** Quiz contest
- **Date:** 04 Sep 2026
- **Questions:** 1
- **Original link:** https://my.newtonschool.co/course/vkj9ehlvrwsn/assessment/10d5n4o6t9ic
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn&contest-tab=quiz

---

## Questions

### Question 1/1

*XP: 3*

*Bonus Question - **Carries 1 Mark **of the whole course*  
Column I represents Situation  
Column II represents Best Match

| # | Column A | Column B |
|---|---|---|
| 1 | Packets successfully reach the correct laptop, but traffic belonging to two simultaneously running applications is repeatedly delivered to the wrong application process. | Network Layer / Router behaviour |
| 2 | Devices inside one laboratory communicate correctly, but none of them can reach a machine located in another IP network even though local switching works normally. | Firewall packet filtering |
| 3 | Every machine connected to one device sees traffic intended for every other machine. The administrator wants local forwarding to become destination-specific rather than indiscriminate. | Transport-layer multiplexing/demultiplexing |
| 4 | An externally originated packet follows the correct route toward the internal server but is rejected because traffic to that destination port is not permitted. | Data Link Layer / Switch behaviour |
| 5 | A cloud application is perfectly healthy at the software level but disappears completely when one physical data-centre fault domain loses power. | Multi-AZ deployment |
| 6 | Two directly connected devices exchange frames, but the mechanism responsible for local delivery and MAC-based identification behaves incorrectly even though inter-network routing is not involved. |  |

<details><summary>Answer</summary>

**Correct matching:**
- Packets successfully reach the correct laptop, but traffic belonging to two simultaneously running applications is repeatedly delivered to the wrong application process. → Transport-layer multiplexing/demultiplexing
- Devices inside one laboratory communicate correctly, but none of them can reach a machine located in another IP network even though local switching works normally. → Network Layer / Router behaviour
- Every machine connected to one device sees traffic intended for every other machine. The administrator wants local forwarding to become destination-specific rather than indiscriminate. → Data Link Layer / Switch behaviour
- An externally originated packet follows the correct route toward the internal server but is rejected because traffic to that destination port is not permitted. → Firewall packet filtering
- A cloud application is perfectly healthy at the software level but disappears completely when one physical data-centre fault domain loses power. → Multi-AZ deployment
- Two directly connected devices exchange frames, but the mechanism responsible for local delivery and MAC-based identification behaves incorrectly even though inter-network routing is not involved. → Data Link Layer / Switch behaviour

</details>

---

## Topics covered

**Syllabus units:** 1.3 Protocol Layers; 1.4 Network Devices; 3.4 Multi-AZ High Availability; 5.3 Firewalls

- Mapping a failure scenario to the responsible layer or mechanism (match the column), Q1:
  - wrong application process → transport multiplexing/demultiplexing
  - can't reach another IP network → network layer / router
  - indiscriminate local delivery, MAC identification → data link / switch
  - destination port rejected → firewall packet filtering
  - one fault domain loses power → multi-AZ deployment
