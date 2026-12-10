# CN_AWS_lab | Contest 1 | Batch E

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 1
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: Two-Tier Network: Public and Private Isolation

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/9vdwl59ar0ls/

#### Q. Two-Tier Network: Public and Private Isolation

**Duration:** 40 minutes  
**Marks:** 30  
**Environment:** AWS-Lab Console login, **region **`us-east-1`, **EC2 Machine: **Amazon Linux 2023, **type: **`t3.micro`.

#### **Scenario**

You are setting up **a network for a small application**. The **application backend server** must **not be reachable from the internet**, but an **administrator must still be able to log into it**. A second server, **placed** in a **publicly reachable** part of the network, will act as the **only entry point for that admin access**.

Your job is to **build the network**, **configure the routing** so **only one part **of it has **internet access**, set up **the security rules so the admin server **is the "***only* **" thing that can reach the application server, and **launch both servers in the correct locations(Availablity zones)**.

#### **Tagging requirementEvery resource you create must carry the following tag, or it will not be found during grading and will score zero:**

|  Key |  Value |
|---|---|
|  `csai:lab` |  `two-tier` |  

This applies to every resource: **the VPC, both subnets, the internet gateway, both route tables, both security groups, and both EC2 instances.**

#### Part A: **VPC and subnets (6 marks)**

Create a VPC named **`vpc-tier`** with the IPv4 CIDR block **`172.31.128.0/18`**. Do not enable IPv6, keep tenancy default.

Inside **`vpc-tier`**, create **two subnets**. Each must be in a **different Availability Zone**. Name them **`sn-public` **and **`sn-private`**.

|  Name |  CIDR |  Availability Zone |  Auto-assign public IPv4 |
|---|---|---|---|
|  `sn-public` |  `172.31.128.0/24` |  `us-east-1a` |  Enable |  
|  `sn-private` |  `172.31.160.0/24` |  `us-east-1b` |  Leave disabled |  

**Auto-assign IPV4 is set after creation** via **Actions → Edit subnet settings**.

#### Part B: **Internet gateway and split routing (5 marks)**

1. **Internet gateway details:** Name "`igw-tier"`, then **Actions → Attach to VPC → `vpc-tier`**.
2. Create **two** route tables in **`vpc-tier`**:

|  Name |  Routes |  Associated subnet |
|---|---|---|
|  `rt-pub` |  local, plus `0.0.0.0/0` → `igw-tier` |  `sn-public` |  
|  `rt-priv` |  local route only — add nothing |  `sn-private` |  

The **local route appears by itself**; you never create it. `rt-priv` having **no** default route is what makes the private tier private.

#### Part C: **Security groups (5 marks)**

Create two security groups inside **`vpc-tier`**.

**`ADMIN-sg`**: allows inbound SSH (port 22) from your current IP address only.

**`App-sg`**: allows inbound SSH (port 22) from the administration server only. The source for this SG rule must be the `ADMIN-sg` security group itself.

**1. `ADMIN-sg`** — description `csai321 bastion`

|  Direction |  Type |  Port |  Source / Destination |
|---|---|---|---|
|  Inbound |  SSH |  22 |  **My IP** (a single `/32`) |  
|  Outbound |  leave at default |  

**2. `App-sg`** — description `csai321 app tier`

|  Direction |  Type |  Port |  Source / Destination |
|---|---|---|---|
|  Inbound |  SSH |  22 |  **`ADMIN-sg:`** pick the security group from the source dropdown, *not* a CIDR |  
|  Outbound |  leave at default |  

`App-sg` must have **exactly one** inbound rule and its source must be a **group ID**, not an address range. This is what lets the ADMIN's private address change — or the fleet grow — without anyone editing the app tier.

**Leave all outbound rules at their defaults for both groups.**

#### Part D: **EC2 instances (3 marks)**

Launch two EC2 instances using Amazon Linux 2023 and the `t3.micro` instance type. **You may create one key pair and reuse it for both.**

|  Name |  Subnet |  Public IPv4 |  Security group |
|---|---|---|---|
|  `ADMIN` |  `sn-public` |  Enabled |  `ADMIN-sg` |  
|  `App` |  `sn-private` |  **Disabled** |  `App-sg` |  

Both instances must be in the **running** state when you submit.** The `App` instance must have no public IPv4 address.**

#### Part E: **Concept question (1 mark)**

Add an **additional tag to the "`vpc-tier"` VPC **only:

|  Key |  Value |
|---|---|
|  `csai:vpchosts` |  **The total number of Public Instance you just created.** |  

#### How to submit

Once both instances show state **running**, Copy your Learner Lab credentials from AWS deatils (Access Key ID, Secret Access Key, Session Token) and **region : `us-east-1`** into the **form below and submit**. **Your account will be accessed read-only; nothing is modified and your credentials are not stored.**

#### **"Do not delete your resources"**

Leave all resources running until your submission has been scored. Stopping the Learner Lab session is fine; "**terminating instances or deleting the VPC before scoring will result in zero"**

#### Learner Lab notes

- All resources must be in **`us-east-1`**. Resources in any other region are invisible to the grader and score zero.
- Build and submit within the same lab session — sessions reset after roughly 4 hours and credentials expire with them.

---

## Topics covered

**Syllabus units:** 4.2 Subnetting and AWS VPC Design; 4.3 VPC Route Tables; 5.3 Security Groups

- AWS lab (Learner Lab, graded by tag): VPC 172.31.128.0/18 with a public and a private /24 in different AZs, Q1
- Internet gateway; public route table with 0.0.0.0/0 → IGW, private route table local only, Q1
- Bastion pattern: ADMIN-sg allows SSH from My IP; App-sg allows SSH only from ADMIN-sg (SG as source), Q1
- EC2 placement with and without a public IPv4, Q1
