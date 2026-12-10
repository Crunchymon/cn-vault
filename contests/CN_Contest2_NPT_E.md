# CN_Contest2_NPT_E

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 1
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: Tech Hub Network Integration

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/hfaic0z242mo/

#### NST Tech Hub Network Integration

*Newton School of Technology Tech Hub Building Network*

**Discovery Mode:** No CLI commands are given.

#### Scenario

NST's new **Tech Hub** building houses Management, Operations, and three academic departments. A single router **Router0** serves all five segments. The Management and Operations wings each have a dedicated physical LAN. The academic block (Dev Lab, QA Lab, Auditorium) shares a single uplink from Router0 via **802.1Q trunk** and is segmented by VLANs on ManagedSwitch2.

Router0 uses **GigabitEthernet0/2** as the trunk interface with three subinterfaces  one per VLAN. All five subnets get their own DHCP pool, and the four servers each have a static IP with an HTTP page and a DNS entry.

#### Network Segments

|  Segment |  Interface |  Subnet |  Gateway |  DHCP Pool |
|---|---|---|---|---|  
|  Management LAN |  GigabitEthernet0/0 |  10.10.1.0 /24 |  10.10.1.1 |  MGMT |  
|  Operations LAN |  GigabitEthernet0/1 |  10.10.2.0 /24 |  10.10.2.1 |  OPS |  
|  Dev Lab (VLAN 10) |  GigabitEthernet0/2.10 |  172.20.10.0 /24 |  172.20.10.1 |  DEV-LAB |  
|  QA Lab (VLAN 20) |  GigabitEthernet0/2.20 |  172.20.20.0 /24 |  172.20.20.1 |  QA-LAB |  
|  Auditorium (VLAN 30) |  GigabitEthernet0/2.30 |  172.20.30.0 /24 |  172.20.30.1 |  AUDITORIUM |  

#### Servers (Static IPs — do NOT use DHCP)

|  Device |  Segment |  IP |  HTTP page must contain |  DNS hostname |
|---|---|---|---|---|  
|  **Server0** |  Management LAN |  10.10.1.10 /24, gw 10.10.1.1 |  *Management Portal* |  mgmt-server |  
|  **Server1** |  Operations LAN |  10.10.2.10 /24, gw 10.10.2.1 |  *Operations Portal* |  ops-server |  
|  **Server2** |  Dev Lab (VLAN10) |  172.20.10.10 /24, gw 172.20.10.1 |  *Dev Lab Portal* |  dev-server |  
|  **Server3** |  QA Lab (VLAN20) |  172.20.20.10 /24, gw 172.20.20.1 |  *QA Lab Portal* |  qa-server |  

Add all four DNS records on **Router0**. Use `help` in global config to discover the command.

#### Physical Topology

Router0 Gi0/0 ──── ManagedSwitch0 ──── Server0,  
PC0, PC1 (Management LAN 10.10.1.0/24)  

Router0 Gi0/1 ──── ManagedSwitch1 ──── Server1,  
PC2, PC3 (Operations LAN 10.10.2.0/24)  

Router0 Gi0/2 ──── ManagedSwitch2 (trunk)  
├─ Fa0/2,Fa0/3 VLAN10 ──── Server2, PC4 (Dev Lab 172.20.10.0/24)  
├─ Fa0/4,Fa0/5 VLAN20 ──── Server3, PC5 (QA Lab 172.20.20.0/24)  
└─ Fa0/6 VLAN30 ──── PC6 (Auditorium 172.20.30.0/24)

#### ManagedSwitch2 — VLAN & Port Configuration

|  Port |  Mode |  VLAN |  Connected to |
|---|---|---|---|  
|  FastEthernet0/1 |  trunk |  all |  Router0 Gi0/2 |  
|  FastEthernet0/2 |  access |  10 |  Server2 |  
|  FastEthernet0/3 |  access |  10 |  PC4 |  
|  FastEthernet0/4 |  access |  20 |  Server3 |  
|  FastEthernet0/5 |  access |  20 |  PC5 |  
|  FastEthernet0/6 |  access |  30 |  PC6 |  

VLAN names: VLAN 10 → **Dev**, VLAN 20 → **QA**, VLAN 30 → **Auditorium**. Create each VLAN with its name before assigning ports.

#### Your Tasks

1. **Build the topology** — place Router0, ManagedSwitch0, ManagedSwitch1, ManagedSwitch2, Server0–3, PC0–6 and connect with straight cables.
2. **Configure Router0 Gi0/0 and Gi0/1** — assign gateway IPs for the two physical LANs, bring both up.
3. **Bring up Gi0/2** (trunk physical) — no IP address, just `no shutdown`.
4. **Create three subinterfaces** on Gi0/2 — use `encapsulation dot1Q` then assign the gateway IP for each VLAN.
5. **Create five DHCP pools** on Router0 — one per segment, using the pool names above.
6. **Add four DNS records** on Router0 mapping each server hostname to its static IP.
7. **Configure VLANs on ManagedSwitch2** — create VLANs 10, 20, 30 with their names, set Fa0/1 as trunk, and assign access VLANs on Fa0/2–Fa0/6.
8. **Set static IPs on Server0–3**, enable HTTP, and edit the index page with the required text.
9. **Set PC0–6 to DHCP mode** and run `ipconfig` on each to get an address.

#### Verification Checklist

- PC0 `ipconfig` → IP in **10.10.1.0/24**, gateway 10.10.1.1 ✓
- PC4 `ipconfig` → IP in **172.20.10.0/24**, gateway 172.20.10.1 ✓
- PC6 `ipconfig` → IP in **172.20.30.0/24**, gateway 172.20.30.1 ✓
- Router0 CLI → `show ip dhcp binding` → 7 leases visible ✓
- PC6 → Web Browser → **http://10.10.1.10** → *Management Portal* loads ✓

**Run `ipconfig` on every PC before clicking Run Tests** — the grader checks live lease state, not just DHCP pool configuration.

---

## Topics covered

**Syllabus units:** 4.5 Lab — Multi-Segment Campus Networks in Packet Tracer; 4.3 DHCP; 2.3 DNS

- Packet Tracer: two physical LANs and three VLANs (802.1Q trunk) on one router, Q1
- Subinterfaces as VLAN gateways, five DHCP pools, four router DNS records, Q1
- VLAN creation, naming, access and trunk ports on the managed switch, Q1
- Live DHCP leases verified with `ipconfig` and `show ip dhcp binding`, Q1
