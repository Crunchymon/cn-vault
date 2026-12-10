# CN_LAB_SG_E

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: Two-Tier VPC with stateful SG

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/lddzsctm2dcd/

#### Build a Two-Tier VPC for stateful SG.

*Fresh VPC · public/private subnets · routing · EC2 · stateful Security Groups*

#### What you will build

Your task is to build a new isolated AWS network and prove that a public-subnet EC2 can reach an HTTP service running on a private-subnet EC2. You will then restrict the connection using Security Group membership, and finally demonstrate that AWS Security Groups are **stateful** — reply traffic is permitted even with no outbound rule.

---

#### ⚠ Before you start

- Start your AWS Academy Learner Lab and wait for the 45 sec if status dot to turn **green or **chek AWS details for console URL.
- Use **us-east-1 (N. Virginia)** throughout. Do not change region mid-lab.
- Create *only* the resources listed in this guide. No NAT Gateway, Load Balancer or database is needed.

#### ⚠ Tag rule — apply to every resource you create

|  Key |  Value |
|---|---|
|  `Lab` |  `lab9a` |  

The grader finds your work by this tag. Add it on every resource's Tags panel. Named resources keep their names *and* carry this tag.

#### Keep your resources after this lab

Do **not** delete the VPC or EC2 instances when you finish. Lab 9B reuses the same VPC and instances. Stop the lab session only as your instructor directs.

---

#### Learning outcomes

- Create a VPC, two subnets, an Internet Gateway and two route tables.
- Launch two EC2 instances and run an HTTP server on the private instance.
- Change Security Group permissions and test stateful reply traffic.

#### IP plan and resource names

|  Resource |  Name / Value |
|---|---|  
|  VPC |  `Lab9-VPC`  \|  `10.40.0.0/16` |  
|  Public subnet |  `Lab9-Public-Subnet`  \|  `10.40.1.0/24` |  
|  Private subnet |  `Lab9-Private-Subnet`  \|  `10.40.2.0/24` |  
|  Internet Gateway |  `Lab9-IGW` |  
|  Route tables |  `Lab9-Public-RT`, `Lab9-Private-RT` |  
|  Instances |  `Lab9-Web-EC2`, `Lab9-Backend-EC2` |  

---

#### Part 1 – Start AWS and create the VPC  (0 – 10 min)

#### Step 01 – Open Learner Lab

- Open your AWS Academy course and click **Start Lab**.
- Wait for the dot next to "AWS" to turn green, then click **AWS** to open the console.
- Confirm the region is **N. Virginia (us-east-1)** in the top-right corner.

#### Step 02 – Create Lab9-VPC

- Search for **VPC** → **Your VPCs** → **Create VPC**.
- Resources to create: **VPC only**.
- Name tag: `Lab9-VPC`.
- IPv4 CIDR: **Manual input** → `10.40.0.0/16`.
- IPv6: No IPv6 CIDR block. Tenancy: Default.
- Tags: add `Lab` = `lab9a`.
- Click **Create VPC**.

**Why this matters:** The /16 is the VPC-wide private IPv4 address space; it contains our two /24 subnets.

**CHECKPOINT 1**  
VPC page shows `Lab9-VPC` with CIDR `10.40.0.0/16`.

---

#### Part 2 – Create both subnets  (10 – 20 min)

#### Step 03 – Create the public subnet

- VPC → **Subnets** → **Create subnet**.
- VPC: `Lab9-VPC`. Name: `Lab9-Public-Subnet`.
- Availability Zone: choose any available zone and **note it down**.
- CIDR: `10.40.1.0/24`.
- Tags: add `Lab` = `lab9a`. Create subnet.

#### Step 04 – Create the private subnet

- Create subnet again in the **same VPC and same Availability Zone**.
- Name: `Lab9-Private-Subnet`. CIDR: `10.40.2.0/24`.
- Tags: add `Lab` = `lab9a`. Create subnet.

**Why this matters:** The names alone do not make a subnet public or private. Route tables determine internet reachability — you will set that up in Part 3.

|  Subnet |  CIDR |  Purpose |
|---|---|---|  
|  Public |  `10.40.1.0/24` |  EC2 with public IPv4; accessed via SSH |  
|  Private |  `10.40.2.0/24` |  Backend EC2 with private IPv4 only |  

**CHECKPOINT 2**  
Both subnets appear under `Lab9-VPC` and have non-overlapping CIDRs.

---

#### Part 3 – Internet Gateway and routing  (20 – 35 min)

#### Step 05 – Create and attach an Internet Gateway

- VPC → **Internet Gateways** → **Create internet gateway**.
- Name: `Lab9-IGW`. Tags: add `Lab` = `lab9a`. Create.
- Select `Lab9-IGW` → **Actions → Attach to VPC** → choose `Lab9-VPC` → **Attach internet gateway**.

#### Step 06 – Create the public route table

- VPC → **Route Tables** → **Create route table**.
- Name: `Lab9-Public-RT`. VPC: `Lab9-VPC`. Tags: `Lab` = `lab9a`. Create.
- Select `Lab9-Public-RT` → **Routes** tab → **Edit routes** → **Add route**:

   - Destination: `0.0.0.0/0`
   - Target: Internet Gateway → `Lab9-IGW`
Save changes.
- **Subnet associations** tab → **Edit subnet associations** → select `Lab9-Public-Subnet` → Save.

|  Public route table — Destination |  Target |
|---|---|  
|  `10.40.0.0/16` |  local (created automatically) |  
|  `0.0.0.0/0` |  `Lab9-IGW` |  

#### Step 07 – Create the private route table

- Create another route table: name `Lab9-Private-RT`, VPC `Lab9-VPC`. Tags: `Lab` = `lab9a`.
- Leave only the automatic `10.40.0.0/16 → local` route. **Do NOT add an Internet Gateway route.**
- Subnet associations → Edit → select `Lab9-Private-Subnet` → Save.

#### Step 08 – Set public-IP behaviour on subnets

- VPC → Subnets → select `Lab9-Public-Subnet` → **Actions → Edit subnet settings**.
- Check **Enable auto-assign public IPv4 address** → Save.
- Check `Lab9-Private-Subnet`: its auto-assign public IPv4 must be **disabled**.

**Why this matters:** A public route plus a public IPv4 makes an internet-reachable EC2 possible. A private-subnet EC2 stays private because it has neither.

**CHECKPOINT 3**  
Public subnet route: `0.0.0.0/0 → Lab9-IGW`. Private subnet route: local only.  
Do not continue until both are correct.

---

#### Part 4 – Create three Security Groups  (35 – 45 min)

Open **EC2 → Network & Security → Security Groups → Create security group**. Create each group inside `Lab9-VPC` (not the default VPC). Add tag `Lab` = `lab9a` to each.

|  Group name |  Inbound rules |  Outbound rules |
|---|---|---|  
|  `Lab9-Web-SG` |  SSH, TCP 22, source **My IP** |  Default allow-all (keep) |  
|  `Lab9-Trusted-Web-SG` |  None |  **None** — delete the default allow-all rule |  
|  `Lab9-Backend-SG` |  Custom TCP 8080, source `0.0.0.0/0` |  Default allow-all (keep for now) |  

#### Step 09 – Create Lab9-Web-SG

- Create `Lab9-Web-SG` with an inbound rule: SSH / TCP 22 / source **My IP**.
- Leave outbound at the default allow-all.
- If EC2 Instance Connect is used instead of local SSH, the source may need the region-specific EC2 Instance Connect managed prefix list. Ask your instructor if My IP SSH does not work.

#### Step 10 – Create Lab9-Trusted-Web-SG

- Create with **no inbound rules**.
- Under outbound rules, **delete** the default allow-all rule so the group has no rules at all.
- This group is an *authorisation identity* — attaching it to an EC2 instance is what grants that instance access to the backend. Its own rules are irrelevant; only its membership matters.

#### Step 11 – Create Lab9-Backend-SG

- Inbound: Custom TCP, port **8080**, source **Anywhere-IPv4 (0.0.0.0/0)**.
- Outbound: keep default allow-all.

**Why this matters:** This broad inbound rule is deliberate. You will demonstrate why it should be narrowed in Part 7.

---

#### Part 5 – Launch the two EC2 instances  (45 – 60 min)

#### Step 12 – Create an SSH key pair

- EC2 → **Key Pairs → Create key pair**.
- Name: `lab9-key`. Type: RSA. Format: **.pem**.
- Download and store the file securely. Never share the .pem file.

#### Step 13 – Launch Lab9-Web-EC2 (public subnet)

- EC2 → **Instances → Launch instances**. Name: `Lab9-Web-EC2`.
- AMI: **Amazon Linux 2023**. Instance type: `t3.micro` (or permitted equivalent).
- Key pair: `lab9-key`.
- Network settings → Edit:

   - VPC: `Lab9-VPC`
   - Subnet: `Lab9-Public-Subnet`
   - Auto-assign public IP: **Enable**
   - Security group: select existing → `Lab9-Web-SG` only

- Tags: add `Lab` = `lab9a`. Launch.

#### Step 14 – Launch Lab9-Backend-EC2 (private subnet)

- Launch another Amazon Linux 2023 instance. Name: `Lab9-Backend-EC2`.
- Same VPC. Subnet: `Lab9-Private-Subnet`. Auto-assign public IP: **Disable**.
- Security group: select existing → `Lab9-Backend-SG` only.
- Tags: add `Lab` = `lab9a`.
- Expand **Advanced details → User data** and paste the full script below before launching:

```
#!/bin/bash
set -eux
mkdir -p /opt/lab9
echo "Hello from the PRIVATE EC2 server!" > /opt/lab9/index.html
cat > /etc/systemd/system/lab9-http.service <<'EOF'
[Unit]
Description=Lab 9 Private HTTP Server
After=network.target
[Service]
Type=simple
User=nobody
ExecStart=/usr/bin/python3 -m http.server 8080 --bind 0.0.0.0 --directory /opt/lab9
Restart=always
RestartSec=2
[Install]
WantedBy=multi-user.target
EOF
chmod -R a+rX /opt/lab9
systemctl daemon-reload
systemctl enable --now lab9-http.service
```

This script creates a sample web page and starts a Python HTTP server on port 8080. No internet access or package download is required on the private EC2.

#### Step 15 – Record both IP addresses

EC2 → Instances → select each instance → Details tab. Wait for **Running** state and both status checks to pass before continuing.

---

#### Part 6 – Verify private HTTP connectivity  (60 – 70 min)

#### Step 16 – Connect to the web EC2

On your laptop, open a terminal in the folder containing `lab9-key.pem`. Replace `REPLACE_WEB_PUBLIC_IP` with the actual public IPv4 of Lab9-Web-EC2:

```
chmod 400 lab9-key.pem
ssh -i lab9-key.pem ec2-user@REPLACE_WEB_PUBLIC_IP
```

Alternatively, use EC2 → Instances → select Web EC2 → **Connect → EC2 Instance Connect**.

#### Step 17 – Send HTTP to the backend

Inside the web EC2 terminal, replace the sample IP with the actual **backend private IPv4**:

```
DB_IP=10.40.2.25      # REPLACE with actual backend private IP
curl -i --connect-timeout 3 --max-time 6 http://$DB_IP:8080/
```

Expected result:

```
HTTP/1.0 200 OK
...
Hello from the PRIVATE EC2 server!
```

**Important:** Use `http://`, not `https://`. The Python server does not support TLS. An HTTPS request returns `curl: (35) SSL routines::wrong version number`.

---

#### Part 7 – Restrict the backend Security Group  (70 – 80 min)

#### Step 18 – Replace the over-open backend rule

- EC2 → Security Groups → **Lab9-Backend-SG** → Inbound rules → **Edit inbound rules**.
- **Delete** the port 8080 / source 0.0.0.0/0 rule.
- Add: Custom TCP, port 8080, Source: Security Group → choose **Lab9-Trusted-Web-SG**. Save.

#### Step 19 – Predict and test (web EC2 not yet trusted)

The web EC2 is currently **not** a member of `Lab9-Trusted-Web-SG`. Predict whether the curl will succeed or time out, then test:

**Check your prediction (allow / block)**

```
curl --connect-timeout 3 --max-time 6 http://$DB_IP:8080/
```

Expected: the connection **times out**, because the web EC2 does not belong to the SG referenced as the backend's inbound source.

#### Step 20 – Authorise the web EC2

- EC2 → Instances → **Lab9-Web-EC2** → **Actions → Security → Change security groups**.
- Keep `Lab9-Web-SG`, add `Lab9-Trusted-Web-SG`. Save.
- Rerun the same curl. Expected: **HTTP 200 OK**.

**Why this matters:** A Security Group reference grants access to network interfaces *associated with that SG*, instead of relying on a hard-coded IP address that could change.

---

#### Part 8 – Demonstrate stateful return traffic  (80 – 90 min)

#### Step 21 – Remove all backend outbound SG rules

- EC2 → Security Groups → **Lab9-Backend-SG** → Outbound rules → **Edit outbound rules**.
- Delete **all** outbound rules. Save. Confirm: the backend now has Lab9-Backend-SG only, with zero outbound rules.

#### Step 22 – Run curl again and explain

```
curl -i --connect-timeout 3 --max-time 6 http://$DB_IP:8080/
```

Expected: **HTTP 200 OK**.

**The key insight:** Security Groups are *stateful*. Return traffic for an already-allowed inbound connection is automatically permitted — even with no outbound rule. This does *not* allow arbitrary new outbound connections from the backend.

---

#### Observations table

Fill in each row after completing the corresponding step.

|  Experiment |  Observed result |
|---|---|  
|  Step 17 — broad backend inbound rule (0.0.0.0/0) |    |  
|  Step 19 — SG reference rule, web EC2 not yet a member |    |  
|  Step 20 — SG reference rule, web EC2 added as member |    |  
|  Step 22 — backend SG has no outbound rules |    |  

---

#### Quick troubleshooting

|  Symptom |  Check first |
|---|---|  
|  SSH timeout |  Web public IP, public route to IGW, TCP 22 source, campus firewall |  
|  HTTP curl timeout at baseline |  Backend private IP, SG 8080 rule, NACL, User Data still running |  
|  HTTP curl connection refused |  Python server may not be listening — check `systemctl status lab9-http` on the backend |  
|  `curl: (35) wrong version number` |  Use `http://` not `https://` |  
|  SG test still allows when it should block |  Wrong SG edited, trusted identity still attached, or an existing keep-alive connection — open a new terminal session |  

---

#### Submit for grading

The grader checks the state of your AWS resources. Make sure:

- Every resource has the tag `Lab = lab9a`.
- Both EC2 instances are **running**.
- Both instances are **running** (not stopped) and the HTTP server is active.
- Complete Part 8 (remove backend outbound rules) before submitting — the grader checks that the routing and SG configuration are in their final state.

1. Go back to the Learner Lab page → click **AWS Details**.
2. Copy the **Access Key ID**, **Secret Access Key**, and **Session Token**.
3. For Region enter **us-east-1**.
4. Paste into the form below and click Submit.

**Note:** Lab credentials expire when the session ends (~4 hours). Build and submit in one session. Remember: **do not delete your resources** — Lab 9B continues from this point.

---

## Topics covered

**Syllabus units:** 5.3 Firewalls, Security Groups and NACLs; 4.2 AWS VPC Design

- AWS lab: two-tier VPC (10.40.0.0/16, public and private subnets, IGW, two route tables), Q1
- Private EC2 serving HTTP on 8080, reached from the public EC2, Q1
- Restricting access by Security Group membership (SG as source), Q1
- Showing that Security Groups are stateful (replies allowed automatically), Q1
