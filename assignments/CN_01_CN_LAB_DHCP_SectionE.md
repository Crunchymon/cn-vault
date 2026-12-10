# CN_LAB_DHCP_SectionE

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: Dual-LAN DHCP: Router as DHCP Server with Relay

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/h6dymu1qtjh3/

#### Objective

Configure **Router0** as the DHCP server for two separate LANs. **LAN-A** (10.0.1.0/24) holds two PCs and an HTTP server; **LAN-B** (10.0.2.0/24) holds two more PCs whose DHCP requests are relayed back to Router0 via `ip helper-address`. At the end, PC0 must be able to reach PC2 across both LANs.

#### Topology to Build

Place all devices on the canvas and connect them with straight-through cables as shown below:

- **Router0** Gi0/0 → **ManagedSwitch0** (LAN-A switch)
- **ManagedSwitch0** → **PC0**, **PC1**, **Server0**
- **Router0** Gi0/1 → **ManagedSwitch1** (LAN-B switch)
- **ManagedSwitch1** → **PC2**, **PC3**

#### IP Address Table

|  Device |  Interface |  IP Address |  Subnet Mask |  Assigned By |
|---|---|---|---|---|  
|  Router0 |  GigabitEthernet0/0 |  10.0.1.1 |  255.255.255.0 |  Static |  
|  Router0 |  GigabitEthernet0/1 |  10.0.2.1 |  255.255.255.0 |  Static |  
|  PC0 |  FastEthernet0 |  10.0.1.2 |  255.255.255.0 |  DHCP |  
|  PC1 |  FastEthernet0 |  10.0.1.3 |  255.255.255.0 |  DHCP |  
|  Server0 |  FastEthernet0 |  10.0.1.4 |  255.255.255.0 |  DHCP |  
|  PC2 |  FastEthernet0 |  10.0.2.2 |  255.255.255.0 |  DHCP |  
|  PC3 |  FastEthernet0 |  10.0.2.3 |  255.255.255.0 |  DHCP |  

#### Configuration Steps

#### Step 1 — Configure Router0

Open Router0's CLI and run the following commands:

```
enable
configure terminal

interface GigabitEthernet0/0
 ip address 10.0.1.1 255.255.255.0
 no shutdown
 exit

interface GigabitEthernet0/1
 ip address 10.0.2.1 255.255.255.0
 ip helper-address 10.0.1.1
 no shutdown
 exit

ip dhcp pool LAN-A
 network 10.0.1.0 255.255.255.0
 default-router 10.0.1.1
 exit

ip dhcp pool LAN-B
 network 10.0.2.0 255.255.255.0
 default-router 10.0.2.1
 exit
```

The `ip helper-address 10.0.1.1` command on Gi0/1 forwards DHCP broadcast messages from LAN-B clients to Router0's own DHCP server (at 10.0.1.1), which then hands out addresses from the **LAN-B pool**.

#### Step 2 — Enable HTTP on Server0

1. Click **Server0** → **Services** tab → **HTTP**.
2. Confirm the service is **On**.
3. Add any HTML content you like to the page body.

#### Step 3 — Assign DHCP addresses (strict order)

Open **Desktop → IP Configuration** on each device and select **DHCP**. Then open **Desktop → Command Prompt** and run `ipconfig` to request the lease. Follow this exact order:

1. **PC0** — set DHCP, run `ipconfig`
2. **PC1** — set DHCP, run `ipconfig`
3. **Server0** — set DHCP in IP Configuration, run `ipconfig`
4. **PC2** — set DHCP, run `ipconfig`
5. **PC3** — set DHCP, run `ipconfig`

**Important:** You must run `ipconfig` on every device before clicking *Run Tests* — the DHCP lease checks will fail if a device has not yet requested its address.

#### Step 4 — (Optional) Test HTTP access

1. On **PC0**, open **Desktop → Web Browser**.
2. Enter `http://10.0.1.4` and click **Go**.
3. You should see the HTML page hosted on Server0.

#### Verification

- Click **Run Tests** — all checks should pass.
- From PC0's Command Prompt, run `ping 10.0.2.2` — a successful reply proves Router0 is routing between both LANs.
- Switch to **Simulation** mode and trace the ping to see the Router0 hop and both ARP exchanges.

---

## Topics covered

**Syllabus unit:** 4.3 NAT, PAT, DHCP and VPC Route Tables

- Packet Tracer: router as DHCP server for two LANs (two pools), Q1
- DHCP relay with `ip helper-address` for the second LAN, Q1
- Reaching a PC on the other LAN through the router, Q1
