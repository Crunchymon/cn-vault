# CN_Lab_NPT_E_post

- **Subject:** CN Lab - E
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=wjk80zs7wsfg
- Each question below has its own original link.

---

## Questions

### Question 1/1: Industrial Multi-Segment Network

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/vr1obf4gy8v4/

#### Objective

Configure an **Industrial Multi-Segment Network** for a manufacturing facility. The network has five separate segments: two *physically isolated* LANs (IT and Operations departments) connected to dedicated router interfaces, and three *VLANs* (Engineering, Manufacturing, Management) carried over a single trunk link to a managed switch. Router0 acts as the gateway, DHCP server, and DNS resolver for all five segments. You will discover every configuration command yourself using the CLI help system.

#### Topology to Build

Add all devices and connect with straight-through cables. The two physical LANs each have their own unmanaged switch. The three VLANs share one ManagedSwitch0 via a trunk.

- **Router0** GigabitEthernet0/0 → **ManagedSwitch0** FastEthernet0/1 (LAN-A, IT)
- **Router0** GigabitEthernet0/1 → **ManagedSwitch1** FastEthernet0/1 (LAN-B, Operations)
- **Router0** GigabitEthernet0/2 → **ManagedSwitch2** FastEthernet0/1 (trunk)
- **ManagedSwitch0** Fa0/2 → **PC0**, Fa0/3 → **PC1**
- **ManagedSwitch1** Fa0/2 → **PC2**, Fa0/3 → **PC3**
- **ManagedSwitch2** Fa0/2 → **Server0** (Engineering), Fa0/3 → **PC4**
- **ManagedSwitch2** Fa0/4 → **Server1** (Manufacturing), Fa0/5 → **PC5**
- **ManagedSwitch2** Fa0/6 → **PC6** (Management)

#### IP Address Table

|  Segment |  Device |  Interface |  IP / Gateway |  Assigned By |
|---|---|---|---|---|  
|  LAN-A (IT) |  Router0 |  GigabitEthernet0/0 |  192.168.1.1 /24 |  Static |  
|  LAN-A (IT) |  PC0, PC1 |  FastEthernet0 |  192.168.1.x — gw 192.168.1.1 |  DHCP pool **LAN-A** |  
|  LAN-B (Ops) |  Router0 |  GigabitEthernet0/1 |  192.168.2.1 /24 |  Static |  
|  LAN-B (Ops) |  PC2, PC3 |  FastEthernet0 |  192.168.2.x — gw 192.168.2.1 |  DHCP pool **LAN-B** |  
|  VLAN 10 (Engineering) |  Router0 |  GigabitEthernet0/2.10 |  10.10.10.1 /24 |  Static |  
|  VLAN 10 (Engineering) |  Server0 |  FastEthernet0 |  10.10.10.10 — gw 10.10.10.1 |  Static |  
|  VLAN 10 (Engineering) |  PC4 |  FastEthernet0 |  10.10.10.x — gw 10.10.10.1 |  DHCP pool **ENGINEERING** |  
|  VLAN 20 (Manufacturing) |  Router0 |  GigabitEthernet0/2.20 |  10.10.20.1 /24 |  Static |  
|  VLAN 20 (Manufacturing) |  Server1 |  FastEthernet0 |  10.10.20.10 — gw 10.10.20.1 |  Static |  
|  VLAN 20 (Manufacturing) |  PC5 |  FastEthernet0 |  10.10.20.x — gw 10.10.20.1 |  DHCP pool **MANUFACTURING** |  
|  VLAN 30 (Management) |  Router0 |  GigabitEthernet0/2.30 |  10.10.30.1 /24 |  Static |  
|  VLAN 30 (Management) |  PC6 |  FastEthernet0 |  10.10.30.x — gw 10.10.30.1 |  DHCP pool **MANAGEMENT** |  

**DNS entries on Router0:** `eng-server → 10.10.10.10`, `mfg-server → 10.10.20.10`

#### Configuration Steps

No step-by-step commands are provided. Use the `?` help character in the CLI to explore available commands at every point. Below are the configuration *goals* you need to achieve.

#### Goal 1 — Router0 physical interfaces (LAN-A and LAN-B)

Assign IP addresses to `GigabitEthernet0/0` (192.168.1.1 /24) and `GigabitEthernet0/1` (192.168.2.1 /24). Both interfaces must be brought up. Enter each interface and use `ip ?` to see address options.

#### Goal 2 — Router0 trunk interface and subinterfaces (VLANs)

Bring up `GigabitEthernet0/2` (no IP address; it is the physical trunk). Then create three subinterfaces using the dot notation: `GigabitEthernet0/2.10`, `.20`, and `.30`. Inside each subinterface, use `encapsulation dot1Q <vlan-id>` to tag VLAN traffic and assign the gateway IP. Use `encapsulation ?` to confirm the syntax.

#### Goal 3 — DHCP pools on Router0

Create five DHCP pools with these exact names (case-sensitive): **LAN-A**, **LAN-B**, **ENGINEERING**, **MANUFACTURING**, **MANAGEMENT**. In global config mode, type `ip ?` to locate the `dhcp` keyword. The following commands are available to explore:

- `ip dhcp pool <name>` — Create or edit a DHCP pool
- `no ip dhcp pool <name>` — Delete a DHCP pool

Inside the DHCP pool sub-mode, type `?` to see sub-commands like `network` and `default-router`.

#### Goal 4 — DNS host entries on Router0

Add two static DNS entries so devices can reach servers by hostname: **eng-server → 10.10.10.10** and **mfg-server → 10.10.20.10**. In global config mode, explore using:

- `ip host <hostname> <ip>` — Add a static DNS entry
- `no ip host <hostname>` — Remove a static DNS entry

#### Goal 5 — ManagedSwitch2 VLAN and trunk configuration

In ManagedSwitch2's CLI, create VLANs 10, 20, and 30 with names **Engineering**, **Manufacturing**, and **Management**. Configure `ManagedSwitch2`'s `FastEthernet0/1` as a trunk port. Assign each remaining port to its VLAN. Explore with `switchport ?` inside an interface to see available switchport modes.

#### Goal 6 — Server and PC configuration

Set Server0 (IP 10.10.10.10 /24, gw 10.10.10.1) and Server1 (IP 10.10.20.10 /24, gw 10.10.20.1) using **Desktop → IP Configuration**. Enable HTTP on both servers via **Services → HTTP** and add a custom page for each.

On PC0–PC3 (physical LANs) and PC4–PC6 (VLANs), select DHCP in **Desktop → IP Configuration**, then run `ipconfig` in the **Command Prompt** to request a lease. Do this for all graded PCs before clicking *Run Tests*.

#### Verification

- From PC0 Command Prompt: `ipconfig` → IP in 192.168.1.0/24, gateway 192.168.1.1.
- From PC4 Command Prompt: `ipconfig` → IP in 10.10.10.0/24, gateway 10.10.10.1.
- From PC4 Command Prompt: `ping 10.10.20.10` → success (cross-VLAN via Router0).
- From PC4 Web Browser: `http://10.10.20.10` → Manufacturing server page loads.
- Click **Run Tests** — all checks must pass.

#### Hint

For the subinterface trunk, remember to bring up the *physical* interface (`GigabitEthernet0/2`, `no shutdown`) before configuring subinterfaces — the subinterfaces inherit the physical interface's up/down state. On ManagedSwitch0, the trunk port (`FastEthernet0/1`) must be configured *before* VLAN-tagged traffic from the router reaches access ports. Use `show running-config` on any device to review your settings.

---

## Topics covered

**Syllabus unit:** 4.5 Lab — Multi-Segment Campus Networks in Packet Tracer

- Five segments: two physical LANs plus three VLANs on a trunk, Q1
- dot1Q subinterfaces, five DHCP pools, two `ip host` DNS entries, Q1
- VLANs, trunk and access ports on the managed switch, Q1
