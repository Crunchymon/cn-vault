# CN_Lab_NPT_E

- **Subject:** CN Lab - E
- **Type:** Assignment (Post Class)
- **Questions:** 2
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=wjk80zs7wsfg
- Each question below has its own original link.

---

## Questions

### Question 1/2: Gaming Lab LAN

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/lf5lm17yrgrf/

#### Objective

Configure a **Gaming Lab LAN** for a gaming center. Router0 acts as the default gateway, DHCP server, and DNS resolver for the entire network. Server0 runs an HTTP game portal. Three gaming PCs (PC0–PC2) must receive their IPs automatically via DHCP and be able to browse to the game server by name. You will discover the configuration commands yourself using the router's built-in CLI help system.

#### Topology to Build

Add all six devices and connect them with straight-through cables:

- **Router0** GigabitEthernet0/0 → **ManagedSwitch0** FastEthernet0/1
- **ManagedSwitch0** FastEthernet0/2 → **Server0**
- **ManagedSwitch0** FastEthernet0/3 → **PC0**
- **ManagedSwitch0** FastEthernet0/4 → **PC1**
- **ManagedSwitch0** FastEthernet0/5 → **PC2**

#### IP Address Table

|  Device |  Interface |  IP Address |  Subnet Mask |  Assigned By |
|---|---|---|---|---|  
|  Router0 |  GigabitEthernet0/0 |  192.168.10.1 |  255.255.255.0 |  Static |  
|  Server0 |  FastEthernet0 |  192.168.10.10 |  255.255.255.0 |  Static |  
|  PC0, PC1, PC2 |  FastEthernet0 |  192.168.10.x |  255.255.255.0 |  DHCP |  

#### Configuration Steps

There are no step-by-step commands provided in this lab — you must configure the network by exploring the CLI help system. Use the `?` character at any prompt to discover available commands and their syntax.

#### Goal 1 — Configure Router0 interface

Assign IP address `192.168.10.1 255.255.255.0` to `GigabitEthernet0/0` and bring it up. Inside `configure terminal`, try typing `interface ?` to see interface options, then enter the interface and type `ip ?` to explore address configuration.

#### Goal 2 — Create DHCP pool on Router0

Create a DHCP pool named exactly **GAMING** that serves the `192.168.10.0 255.255.255.0` network with default gateway `192.168.10.1`. In global config mode, type `ip ?` and look for the `dhcp` keyword. Explore further with `ip dhcp ?`.

#### Goal 3 — Add a DNS host entry on Router0

Map the hostname **game-server** to IP `192.168.10.10` so PCs can reach the server by name. In global config mode, type `ip ?` and look for the `host` keyword. The required commands are:

- `ip host <hostname> <ip>` — Add a static DNS entry
- `no ip host <hostname>` — Remove a static DNS entry

Use `ip host ?` to see the exact syntax before entering the command.

#### Goal 4 — Configure Server0

Set Server0's IP address to `192.168.10.10 255.255.255.0` with gateway `192.168.10.1` using the **Desktop → IP Configuration** tab. In the **Services → HTTP** tab, enable the HTTP service and edit the default page so it contains the text **Welcome to Game Server**.

#### Goal 5 — Configure PCs

On each PC (PC0, PC1, PC2), open **Desktop → IP Configuration** and select **DHCP**. Then open **Desktop → Command Prompt** and run `ipconfig` to request a lease. Do this for all three PCs before clicking *Run Tests*.

#### Verification

- From PC0's Command Prompt, run `ipconfig` — the IP should be in the `192.168.10.0/24` range with gateway `192.168.10.1`.
- From PC0's Command Prompt, run `ping 192.168.10.10` — the ping should succeed.
- Open PC0's **Desktop → Web Browser** and visit `http://192.168.10.10` — the game portal page must load.
- Click **Run Tests** — all checks must pass.

#### Hint

In the router CLI, entering `configure terminal` and then typing a partial command followed by `?` (for example `ip dhcp ?`) displays a list of all sub-commands and their descriptions. This is the primary way to explore commands without referring to external documentation. The DHCP pool sub-mode also accepts `?`.

---

### Question 2/2: Lab: VLAN Trunking and Router-on-a-Stick

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/fo76670egtey/

#### Objective

Configure a University network with three VLANs — **Student** (VLAN 10), **Staff** (VLAN 20), and **Admin** (VLAN 30) — all on a single **ManagedSwitch0**. Use a *Router-on-a-Stick* topology: Router0's `GigabitEthernet0/0` connects to the switch trunk port, and three `802.1Q` subinterfaces route between VLANs. Configure per-VLAN DHCP pools on Router0 so all nine PCs receive addresses automatically. At the end, a Student PC must be able to ping an Admin PC across VLANs.

#### Topology to Build

Place all devices and connect with straight-through cables:

- **Router0** Gi0/0 → **ManagedSwitch0** Fa0/1 (trunk)
- **ManagedSwitch0** Fa0/2, Fa0/3, Fa0/4 → **PC0**, **PC1**, **PC2** (VLAN 10 — Student)
- **ManagedSwitch0** Fa0/5, Fa0/6, Fa0/7 → **PC3**, **PC4**, **PC5** (VLAN 20 — Staff)
- **ManagedSwitch0** Fa0/8, Fa0/9, Fa0/10 → **PC6**, **PC7**, **PC8** (VLAN 30 — Admin)

#### IP Address Table

|  Device |  Interface |  IP Address |  Subnet Mask |  Assigned By |
|---|---|---|---|---|  
|  Router0 |  GigabitEthernet0/0.10 |  10.0.1.1 |  255.255.255.0 |  Static |  
|  Router0 |  GigabitEthernet0/0.20 |  10.0.2.1 |  255.255.255.0 |  Static |  
|  Router0 |  GigabitEthernet0/0.30 |  10.0.3.1 |  255.255.255.0 |  Static |  
|  PC0, PC1, PC2 |  FastEthernet0 |  10.0.1.x |  255.255.255.0 |  DHCP |  
|  PC3, PC4, PC5 |  FastEthernet0 |  10.0.2.x |  255.255.255.0 |  DHCP |  
|  PC6, PC7, PC8 |  FastEthernet0 |  10.0.3.x |  255.255.255.0 |  DHCP |  

#### Configuration Steps

#### Step 1 — Configure ManagedSwitch0

Open ManagedSwitch0's CLI and run:

```
enable
configure terminal

vlan 10
 name Student
 exit

vlan 20
 name Staff
 exit

vlan 30
 name Admin
 exit

interface FastEthernet0/1
 switchport mode trunk
 exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 exit

interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
 exit

interface FastEthernet0/4
 switchport mode access
 switchport access vlan 10
 exit

interface FastEthernet0/5
 switchport mode access
 switchport access vlan 20
 exit

interface FastEthernet0/6
 switchport mode access
 switchport access vlan 20
 exit

interface FastEthernet0/7
 switchport mode access
 switchport access vlan 20
 exit

interface FastEthernet0/8
 switchport mode access
 switchport access vlan 30
 exit

interface FastEthernet0/9
 switchport mode access
 switchport access vlan 30
 exit

interface FastEthernet0/10
 switchport mode access
 switchport access vlan 30
 exit
```

#### Step 2 — Configure Router0 (Router-on-a-Stick)

Open Router0's CLI and run:

```
enable
configure terminal

interface GigabitEthernet0/0
 no shutdown
 exit

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.0.1.1 255.255.255.0
 exit

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.0.2.1 255.255.255.0
 exit

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 10.0.3.1 255.255.255.0
 exit

ip dhcp pool STUDENT
 network 10.0.1.0 255.255.255.0
 default-router 10.0.1.1
 exit

ip dhcp pool STAFF
 network 10.0.2.0 255.255.255.0
 default-router 10.0.2.1
 exit

ip dhcp pool ADMIN
 network 10.0.3.0 255.255.255.0
 default-router 10.0.3.1
 exit
```

The physical interface `GigabitEthernet0/0` must be `no shutdown` first. Each subinterface (`.10`, `.20`, `.30`) tags its frames with the matching VLAN ID using `encapsulation dot1Q`, acting as the default gateway for that VLAN.

#### Step 3 — Assign IP addresses using DHCP (strict order)

Open **Desktop → IP Configuration** on each PC and select **DHCP**. Then open **Desktop → Command Prompt** and run `ipconfig` to request the lease. Follow this order:

1. **PC0**, **PC1**, **PC2** — set DHCP, run `ipconfig` on each
2. **PC3**, **PC4**, **PC5** — set DHCP, run `ipconfig` on each
3. **PC6**, **PC7**, **PC8** — set DHCP, run `ipconfig` on each

**Important:** You must run `ipconfig` on every PC before clicking *Run Tests* — the DHCP lease checks will fail if a device has not yet requested its address.

#### Verification

- Click **Run Tests** — all checks should pass.
- From PC0's Command Prompt, run `ping 10.0.3.2` — a successful reply confirms inter-VLAN routing is working via Router0's subinterfaces.
- Switch to **Simulation** mode and trace the ping from PC0 to PC6; observe the dot1Q-tagged frames passing through the trunk and Router0's subinterface hop.

---

## Topics covered

**Syllabus units:** 4.3 DHCP; 2.3 DNS; 4.5 Lab — Multi-Segment Campus Networks in Packet Tracer

- Packet Tracer (discovery mode): router as gateway, DHCP server (pool GAMING) and DNS resolver (`ip host`), Q1
- Browsing to a server by hostname, Q1
- VLAN trunking and router-on-a-stick (same lab as CN_02), Q2
