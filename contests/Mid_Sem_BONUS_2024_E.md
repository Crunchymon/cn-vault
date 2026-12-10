# CN | Mid Sem | BONUS | 2024 | E

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 1
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: NST Campus Network Integration

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/d3t0v31nw04s/

#### NST Campus Network Integration

*Newton School of Technology Campus Network Design & Commissioning*

**Discovery Mode:** No configuration commands are shown in this lab. Explore the CLI.

#### Scenario

Newton School of Technology is setting up its new campus network. The campus has five distinct segments that must be isolated from each other but routed through a single **Router0**. Two segments are physically separate buildings; three are virtual LANs (VLANs) on a shared switch in the Academic Block.

As the network engineer, you must bring up all five segments, assign DHCP pools so every PC gets an address automatically, add DNS hostname records for the campus servers, and configure each server's HTTP page with department-specific content. When everything works, a Library student on **VLAN 30** must be able to browse the Admin Portal web page crossing through three network boundaries to reach it.

#### Network Segments

|  Segment |  Router Interface |  Subnet |  Gateway |  DHCP Pool Name |
|---|---|---|---|---|  
|  Admin Office LAN |  GigabitEthernet0/0 |  192.168.10.0 /24 |  192.168.10.1 |  ADMIN |  
|  Research Wing LAN |  GigabitEthernet0/1 |  192.168.20.0 /24 |  192.168.20.1 |  RESEARCH |  
|  CSE Lab — VLAN 10 |  GigabitEthernet0/2.10 |  172.16.10.0 /24 |  172.16.10.1 |  CSE-LAB |  
|  ECE Lab — VLAN 20 |  GigabitEthernet0/2.20 |  172.16.20.0 /24 |  172.16.20.1 |  ECE-LAB |  
|  Library — VLAN 30 |  GigabitEthernet0/2.30 |  172.16.30.0 /24 |  172.16.30.1 |  LIBRARY |  

#### Servers (Static IPs — do not use DHCP for servers)

|  Device |  Location |  IP Address |  HTTP Page Must Contain |  DNS Hostname |
|---|---|---|---|---|  
|  **Server0** |  Admin Office LAN |  192.168.10.10 /24, gw 192.168.10.1 |  *Admin Portal* |  admin-server |  
|  **Server1** |  Research Wing LAN |  192.168.20.10 /24, gw 192.168.20.1 |  *Research Portal* |  research-server |  
|  **Server2** |  CSE Lab (VLAN 10) |  172.16.10.10 /24, gw 172.16.10.1 |  *CSE Department Portal* |  cse-server |  
|  **Server3** |  ECE Lab (VLAN 20) |  172.16.20.10 /24, gw 172.16.20.1 |  *ECE Department Portal* |  ece-server |  

DNS records must be added on **Router0**.

#### Physical Topology

Router0 Gi0/0 ──── ManagedSwitch0 ──── Server0, PC0, PC1 (Admin Office LAN)  
Router0 Gi0/1 ──── ManagedSwitch1 ──── Server1, PC2, PC3 (Research Wing LAN)  
Router0 Gi0/2 ──── ManagedSwitch2 (Academic Block — 802.1Q trunk) │  
├── VLAN 10: Server2, PC4 (CSE Lab)  
├── VLAN 20: Server3, PC5 (ECE Lab)  
├── VLAN 30: PC6 (Library)

Devices needed: **Router0**, **ManagedSwitch0**, **ManagedSwitch1**, **ManagedSwitch2**, **Server0–Server3**, **PC0–PC6**

#### Your Tasks

1. **Build the topology**  place all devices and connect them with appropriate cables.
2. **Configure Router0 interfaces**  assign IPs to Gi0/0 and Gi0/1, create dot1Q subinterfaces on Gi0/2 for VLANs 10, 20, and 30, and bring all interfaces up. Use help at each step to discover the correct commands.
3. **Create five DHCP pools** on Router0: ADMIN, RESEARCH, CSE-LAB, ECE-LAB, and LIBRARY. Each pool must specify its network, subnet mask, and default gateway.  
4. **Add four DNS host entries** on Router0 mapping each server's hostname to its IP.  
5. **Configure ManagedSwitch2**  create VLANs 10, 20, and 30 (name them CSE, ECE, Library), configure Fa0/1 as a trunk port, and assign access ports to their correct VLANs.
6. **Set static IPs on Server0–Server3** and enable HTTP. Edit each server's HTTP index page to contain the required text shown in the table above.
7. **Set PC0–PC6 to DHCP mode**. Verify each gets an address in the correct subnet.

#### Verification Checklist

- Open PC0 → Desktop → IP Configuration → confirm IP is in **192.168.10.0/24**, gateway **192.168.10.1**
- Open PC4 → confirm IP is in **172.16.10.0/24**, gateway **172.16.10.1**
- Open PC6 → confirm IP is in **172.16.30.0/24**, gateway **172.16.30.1**
- From PC6 → Desktop → Web Browser → browse to **http://192.168.10.10** → the Admin Portal page must load  
- *(Bonus check)* From PC6 → Command Prompt → `ping 192.168.20.10` → should succeed

**Challenge:** PC6 is in VLAN 30 (172.16.30.x). Server0 is in a physically separate LAN (192.168.10.x). Getting this HTTP request to succeed proves that your entire five-segment routing setup is correct.

#### Hints:

- Subinterfaces on Router0 follow the pattern `interface GigabitEthernet0/2.<vlan-id>`. After entering the subinterface, use `?` to find how to set the VLAN encapsulation type.
- DHCP pool configuration requires entering a sub-mode from global config. Try "help" to find the pool command.
- DNS hostname mapping is a single-line global config command.  
- On ManagedSwitch2, VLAN creation, access-mode assignment, and trunk configuration all live under the `switchport` command family in interface config mode.
- Trunk ports carry all VLANs by default you do not need to restrict them unless asked.

---

## Topics covered

**Syllabus units:** 4.5 Lab — Multi-Segment Campus Networks in Packet Tracer; 4.3 DHCP; 2.3 DNS

- Packet Tracer (discovery mode): five segments on one router, two physical LANs plus three VLANs on a trunk, Q1
- Router-on-a-stick subinterfaces with `encapsulation dot1Q`, Q1
- Five DHCP pools, four `ip host` DNS entries, static server IPs with HTTP pages, Q1
- Verify by browsing from VLAN 30 to the Admin LAN server, Q1
