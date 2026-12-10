# OSPF_NPT_E

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: OSPF_Network

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/2r0agott9tfs/

#### Lab 14: OSPF Campus Network

*Newton School of Technology: Four-Building Full-Mesh Network*

#### Scenario

NST's four buildings are linked in a **full-mesh**. Each pair of adjacent buildings is connected in a ring, and two **diagonal cross-links** connect Router0↔Router2 and Router1↔Router3 for redundancy and shorter paths. Each building has its own router and local LAN with **two PCs**. **Router0** (Building 1) is the central DHCP server — all devices across all buildings get their IP addresses from it. **OSPF** is the routing protocol that makes the mesh work: every router advertises all its networks so traffic can flow between any two buildings.

**Building 2** hosts the campus **DNS server** (Server1). **Building 3** hosts the campus **web server** (Server2). Students in Building 4 (PC6, PC7) should be able to browse to `webserver.nst.local` and see the web portal page — a path that crosses the mesh.

**Note:** OSPF commands are available inside the router configuration terminal. After entering `configure terminal`

#### Full-Mesh Topology

|  Link |  Cable |  Router A (interface) |  Router B (interface) |  Subnet |
|---|---|---|---|---|  
|  Ring |  crossover |  Router0 Gi0/0 — 10.0.0.1 |  Router1 Gi0/0 — 10.0.0.2 |  10.0.0.0/30 |  
|  Ring |  crossover |  Router1 Gi0/2 — 10.0.0.5 |  Router2 Gi0/0 — 10.0.0.6 |  10.0.0.4/30 |  
|  Ring |  crossover |  Router2 Gi0/2 — 10.0.0.9 |  Router3 Gi0/0 — 10.0.0.10 |  10.0.0.8/30 |  
|  Ring |  crossover |  Router3 Gi0/2 — 10.0.0.13 |  Router0 Gi0/2 — 10.0.0.14 |  10.0.0.12/30 |  
|  **Diagonal** |  crossover |  Router0 Gi0/3 — 10.0.0.17 |  Router2 Gi0/3 — 10.0.0.18 |  10.0.0.16/30 |  
|  **Diagonal** |  crossover |  Router1 Gi0/3 — 10.0.0.21 |  Router3 Gi0/3 — 10.0.0.22 |  10.0.0.20/30 |  

Use **crossover cables** for all router-to-router (WAN) links. Use **straight-through cables** for router-to-switch and switch-to-device links.

#### IP Address Table

|  Segment |  Device / Interface |  IP Address |  Subnet |
|---|---|---|---|  
|  LAN-1 |  Router0 GigabitEthernet0/1 |  192.168.10.1 |  /24 |  
|  LAN-2 |  Router1 GigabitEthernet0/1 |  192.168.20.1 |  /24 |  
|  LAN-2 |  Server1 (DNS) |  192.168.20.10 |  /24, gw 192.168.20.1 |  
|  LAN-3 |  Router2 GigabitEthernet0/1 |  192.168.30.1 |  /24 |  
|  LAN-3 |  Server2 (Web) |  192.168.30.10 |  /24, gw 192.168.30.1 |  
|  LAN-4 |  Router3 GigabitEthernet0/1 |  192.168.40.1 |  /24 |  
|  All LANs |  PC0–PC7 (2 per LAN) |  DHCP |  — |  

#### DHCP Configuration (Router0 only)

Configure **four DHCP pools** on Router0 — one per LAN. Each pool must include the network, default gateway, and DNS server address.

|  Pool Name |  Network |  Gateway |  DNS Server |
|---|---|---|---|  
|  LAN1 |  192.168.10.0/24 |  192.168.10.1 |  192.168.20.10 |  
|  LAN2 |  192.168.20.0/24 |  192.168.20.1 |  192.168.20.10 |  
|  LAN3 |  192.168.30.0/24 |  192.168.30.1 |  192.168.20.10 |  
|  LAN4 |  192.168.40.0/24 |  192.168.40.1 |  192.168.20.10 |  

For remote LANs (LAN-2, LAN-3, LAN-4): configure the LAN interface of each router to forward DHCP requests to **192.168.10.1**. Use the interface sub-command `ip helper-address` to find the right syntax.

#### Your Tasks

1. **Build the topology** — place 4 routers, 4 switches, Server1, Server2, and PC0–PC7 (2 PCs per LAN). Connect the ring with crossover cables, add the two diagonal crossover links, and connect LANs with straight-through cables.
2. **Configure all router interfaces** — assign IP addresses from the table above (all 4 interfaces per router: Gi0/0, Gi0/1, Gi0/2, Gi0/3) and bring every interface up with `no shutdown`.
3. **Configure OSPF (process 1, area 0)** on each router — advertise all directly connected networks, including the diagonal subnets.
4. **Configure four DHCP pools** on Router0.
5. **Configure DHCP forwarding** on Router1, Router2, and Router3 so their LAN clients can reach the DHCP server on Router0.
6. **Assign static IPs** to Server1 (192.168.20.10) and Server2 (192.168.30.10).
7. **Enable HTTP on Server2** and edit the index page — it must contain the text *NST Web Portal*.
8. **Add a DNS record on Server1**: `webserver.nst.local → 192.168.30.10`.
9. **Set PC0–PC7 to DHCP mode** and run `ipconfig` on each before testing.

#### Verification

- Router0 CLI → `show ip ospf neighbor` → Router1, Router2, and Router3 appear as neighbors ✓
- Router0 CLI → `show ip route` → routes marked **O** for 192.168.20.0, 192.168.30.0, 192.168.40.0 ✓
- PC1 `ipconfig` → IP in **192.168.10.0/24**, gateway 192.168.10.1 ✓
- PC3 `ipconfig` → IP in **192.168.20.0/24**, gateway 192.168.20.1 ✓
- PC7 `ipconfig` → IP in **192.168.40.0/24**, gateway 192.168.40.1 ✓
- PC7 → Web Browser → **http://webserver.nst.local** → *NST Web Portal* page loads ✓

**Run `ipconfig` on every PC before clicking Run Tests** — the grader checks live DHCP lease state.

#### Hints

- **Wildcard for /24:** The wildcard mask for a /24 network is `0.0.0.255`. For a /30 (WAN link), it is `0.0.0.3`.
- **All 4 interfaces:** Each router uses all four GigabitEthernet interfaces (Gi0/0–Gi0/3). Gi0/1 is the LAN; Gi0/0, Gi0/2, and Gi0/3 are WAN links. Don't forget `no shutdown` on each.
- **DHCP relay:** On each remote router's LAN interface (Gi0/1), type `ip helper-address` in interface config mode. Point it to `192.168.10.1` (Router0's LAN interface).
- **DNS entry:** In Server1's Services → DNS panel, enable DNS and add an A record: hostname `webserver.nst.local`, IP `192.168.30.10`.

---

## Topics covered

**Syllabus units:** 5.2 Routing Protocols — RIP, OSPF, BGP; 4.3 DHCP

- Packet Tracer: four routers in a full mesh (ring plus diagonals) with crossover WAN links, Q1
- OSPF process 1, area 0, advertising all connected networks, Q1
- DHCP pools on one router with `ip helper-address` relay on the others, Q1
- DNS record on a server, HTTP page reachable across the OSPF network, Q1
