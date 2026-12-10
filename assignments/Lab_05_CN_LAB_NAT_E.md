# CN_LAB_NAT_E

- **Subject:** CN Lab - E
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=wjk80zs7wsfg
- Each question below has its own original link.

---

## Questions

### Question 1/1: Static NAT: Publishing Internal Servers

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/h16em1b13gd8/

#### Static NAT: Publishing Internal Servers  24 pts

*Newton School of Technology NAT Gateway Configuration*

**Discovery Mode:** No CLI commands are given.

#### Scenario

NST's internal network is split into three VLANs: **Office (VLAN 10)**, **Admin (VLAN 20)**, and **Staff (VLAN 30)** all served by **Router0** using router-on-a-stick. Each VLAN has a server that must be reachable from the internet.

**Router0** is the NAT boundary. A WAN cable connects it to **Router1**, which represents the internet-side gateway. **PC6** on Router1's LAN acts as an external client. Using Static NAT, each internal server gets its own *public IP* — Router0 translates the public IP to the private IP on the fly.

**Static NAT in a sentence:** `ip nat inside source static <private> <public>` tells the router "any packet arriving for <public> on the outside should go to <private> inside, and vice-versa." its always One-one.

#### Network Addresses

|  Segment |  Router/Interface |  IP / Subnet |  DHCP Pool |
|---|---|---|---|  
|  Office VLAN 10 |  Router0 Gi0/2.10 |  10.0.10.1 / 255.255.255.0 |  OFFICE |  
|  Admin VLAN 20 |  Router0 Gi0/2.20 |  10.0.20.1 / 255.255.255.0 |  ADMIN |  
|  Staff VLAN 30 |  Router0 Gi0/2.30 |  10.0.30.1 / 255.255.255.0 |  STAFF |  
|  WAN (Router0) |  Router0 Gi0/3 |  100.1.1.1 / 255.255.255.248 (/29) |  — |  
|  WAN (Router1) |  Router1 Gi0/0 |  100.1.1.2 / 255.255.255.248 (/29) |  — |  
|  External LAN |  Router1 Gi0/1 |  192.168.100.1 / 255.255.255.0 |  EXTERNAL |  

#### Servers (Static IPs) and NAT Public Addresses

|  Device |  VLAN |  Private IP |  Public NAT IP |  HTTP page must contain |
|---|---|---|---|---|  
|  **Server0** |  VLAN 10 (Office) |  10.0.10.2 /24, gw 10.0.10.1 |  100.1.1.3 |  *Office Server* |  
|  **Server1** |  VLAN 20 (Admin) |  10.0.20.2 /24, gw 10.0.20.1 |  100.1.1.4 |  *Admin Server* |  
|  **Server2** |  VLAN 30 (Staff) |  10.0.30.2 /24, gw 10.0.30.1 |  100.1.1.5 |  *Staff Server* |  

#### Physical Topology

Inside (private) Outside (public/WAN)  
Router0 Gi0/2 ── ManagedSwitch0 (trunk)  
├─ Fa0/2,Fa0/3,Fa0/4 VLAN10 ── Server0, PC0, PC1 (Office 10.0.10.0/24)  
├─ Fa0/5,Fa0/6,Fa0/7 VLAN20 ── Server1, PC2, PC3 (Admin 10.0.20.0/24)  
└─ Fa0/8,Fa0/9,Fa0/10 VLAN30 ── Server2, PC4, PC5 (Staff 10.0.30.0/24)  
Router0 Gi0/3 ═══crossover══ Router1 Gi0/0 (WAN 100.1.1.0/29)  
Router1 Gi0/1 ── ManagedSwitch1 ── PC6 (External 192.168.100.0/24)

Use a **crossover cable** for the Router0–Router1 WAN link.

#### ManagedSwitch0 — VLAN & Port Configuration

|  Port |  Mode |  VLAN |  Connected to |
|---|---|---|---|  
|  FastEthernet0/1 |  trunk |  all |  Router0 Gi0/2 |  
|  Fa0/2, Fa0/3, Fa0/4 |  access |  VLAN 10 |  Server0, PC0, PC1 |  
|  Fa0/5, Fa0/6, Fa0/7 |  access |  VLAN 20 |  Server1, PC2, PC3 |  
|  Fa0/8, Fa0/9, Fa0/10 |  access |  VLAN 30 |  Server2, PC4, PC5 |  

VLAN names: VLAN 10 → **Office**, VLAN 20 → **Admin**, VLAN 30 → **Staff**.

#### Your Tasks

1. **Build the topology** — place all devices and connect them. Use a crossover cable for Router0 Gi0/3 → Router1 Gi0/0.
2. **Configure Router0 subinterfaces** — bring up Gi0/2 (no IP), then create Gi0/2.10, Gi0/2.20, Gi0/2.30 with `encapsulation dot1Q` and gateway IPs.
3. **Configure Router0 Gi0/3** (WAN) — IP 100.1.1.1, mask 255.255.255.248, bring up.
4. **Configure Router1 Gi0/0 and Gi0/1** — WAN IP 100.1.1.2/29, LAN IP 192.168.100.1/24, both up.
5. **Add default routes on both routers** — Router0 default next-hop 100.1.1.2, Router1 default next-hop 100.1.1.1. Use `ip route ?` to find the syntax.
6. **Create DHCP pools on Router0** — OFFICE (10.0.10.0/24), ADMIN (10.0.20.0/24), STAFF (10.0.30.0/24).
7. **Create DHCP pool EXTERNAL on Router1** — 192.168.100.0/24, gw 192.168.100.1.
8. **Configure VLANs on ManagedSwitch0** — create VLANs 10/20/30 with names, set Fa0/1 as trunk, assign access VLANs on Fa0/2–Fa0/10.
9. **Set static IPs on Server0, Server1, Server2** — enable HTTP and edit the index page.
10. **Mark NAT interfaces on Router0** — in each subinterface config, type `ip nat ?` and choose **inside**. On Gi0/3, choose **outside**.
11. **Add static NAT mappings on Router0** — three `ip nat inside source static <private> <public>` commands (one per server).
12. **Set PC0–PC5 and PC6 to DHCP mode**. Run `ipconfig` on each.

#### Verification Checklist

- Router0 CLI → `show ip nat translations` → three static entries visible ✓
- PC0 `ipconfig` → IP in **10.0.10.0/24**, gateway 10.0.10.1 ✓
- PC6 `ipconfig` → IP in **192.168.100.0/24**, gateway 192.168.100.1 ✓
- PC6 → Web Browser → **http://100.1.1.3** → *Office Server* page loads ✓
- PC6 → Web Browser → **http://100.1.1.4** → *Admin Server* page loads ✓

**Run `ipconfig` on every PC before clicking Run Tests** — the grader checks live DHCP lease state.

#### Hints (direction only — no commands)

- **NAT interface direction** is set inside the interface config mode (not global config). Enter `interface GigabitEthernet0/2.10` then type `ip nat ?`. Do this for each subinterface (inside) and for Gi0/3 (outside).
- **Static NAT mappings** are global config commands. Go back to global config (`exit` from interface mode or use `end` + `configure terminal`) and type `ip nat inside source static ?` to see the syntax.
- The **/29 mask** is 255.255.255.248. It gives only 6 usable hosts in 100.1.1.0/29 (addresses .1 through .6). The two routers use .1 and .2; the three NAT public IPs use .3, .4, .5.
- If PC6 can browse 100.1.1.3 but not 100.1.1.4, the NAT mapping or the Gi0/2.20 subinterface config for Server1 may be wrong check `show ip nat translations` and `show ip interface brief` on Router0.

---

## Topics covered

**Syllabus units:** 4.3 NAT, PAT, DHCP and VPC Route Tables; 4.5 Packet Tracer Lab; 5.2 Static and Default Routes

- Static NAT: `ip nat inside` on VLAN subinterfaces, `ip nat outside` on the WAN, one static mapping per server, Q1
- Router-on-a-stick with three VLANs and DHCP pools on two routers, Q1
- /29 WAN link and default routes on both routers, Q1
