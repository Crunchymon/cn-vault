# Application Layer - In Class

- **Subject:** CN Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=wjk80zs7wsfg
- Each question below has its own original link.

---

## Questions

### Question 1/1: Csai321-vpc-reach

**Type:** Game · **Difficulty:** Easy · **Portal topic tag:** Application Layer

**Original link:** https://my.newtonschool.co/playground/game/um65mak7ub8u/

#### CSAI321 — Q1. Build a Custom VPC and a Reachable Instance Inside It

**Duration:** 30 minutes  ·  **Marks:** 20  ·  **Environment:** AWS Academy Learner Lab, AWS Console only, region `us-east-1`, Amazon Linux 2023, `t3.micro`.

#### Scenario

Build a small network from scratch — **not** the default VPC — place one instance inside it, and leave it reachable on SSH. Nothing is hosted on the instance. Every step is done through the AWS Console.

Use the **exact** names, CIDRs, and tag values given. The grader matches strings literally; a renamed or re-sized resource is a wrong resource. (Names you type in the console are stored as `Name` tags; that is what is compared.)

#### Mandatory tagging contract

The grader finds your work *only* through this tag. Every resource you create must carry it, in `us-east-1`:

|  Tag key |  Tag value |
|---|---|
|  `csai321:lab` |  `vpc-reach` |  

Applies to: the VPC, both subnets, the internet gateway, **the route table**, the security group, and the EC2 instance. **Any resource missing this tag is invisible to the grader and scores zero.The route table is the one people forget.** An untagged route table is invisible to the grader, and a subnet whose routing cannot be seen reads as private — which silently costs you the routing marks in Part B on a build that looks correct in the console. Tag it.

*Tip:* the VPC creation wizard can apply a tag to every resource it creates in one pass. Use it, then confirm the tag landed on each resource individually.

#### Part A — VPC and subnets (7 marks)

**VPC → Your VPCs → Create VPC**

|  Setting |  Value |
|---|---|
|  Name |  `vpc-lab` |  
|  IPv4 CIDR |  `10.20.0.0/16` |  
|  IPv6 |  none |  
|  Tenancy |  default |  

**VPC → Subnets → Create subnet**, inside `vpc-lab`:

|  Name |  CIDR |  Availability Zone |  Auto-assign public IPv4 |
|---|---|---|---|
|  `subnet-a` |  `10.20.1.0/24` |  `us-east-1a` |  Enable |  
|  `subnet-b` |  `10.20.2.0/24` |  `us-east-1b` |  Leave disabled |  

Auto-assign is set after creation via **Actions → Edit subnet settings**.

`subnet-b` stays empty. It exists so the grader can confirm you placed two subnets in two distinct Availability Zones inside one region.

#### Part B — Internet gateway and routing (4 marks)

1. **Internet gateways → Create internet gateway**, name `igw-lab`.
2. **Actions → Attach to VPC → `vpc-lab`**.
3. **Route tables → Create route table**, name `rt-public`, VPC `vpc-lab`.
4. Open it → **Routes → Edit routes** → add route: destination `0.0.0.0/0`, target `igw-lab`.
5. **Subnet associations → Edit subnet associations**: tick `subnet-a` *only*. `subnet-b` must stay on the main route table.

#### Part C — Security group (3 marks)

*Note:* AWS reserves the `sg-` prefix for security group IDs and will reject a name that starts with it, which is why the name below is `admin-sg` and not `sg-admin`. Use it exactly as written — the grader matches the name literally, and a security group name cannot be changed after creation.

**VPC → Security groups → Create security group**

|  Field |  Value |
|---|---|
|  Name |  `admin-sg` |  
|  Description |  `csai321 admin access` |  
|  VPC |  `vpc-lab` |  
|  Inbound |  exactly one rule — Type SSH, Protocol TCP, Port 22, Source **My IP** |  
|  Outbound |  leave at default |  

The source must resolve to a single `/32`. Port 22 open to `0.0.0.0/0` scores zero for this part, and so does a second inbound rule.

#### Part D — EC2 instance (5 marks)

**EC2 → Instances → Launch instances**

|  Setting |  Value |
|---|---|
|  Name |  `ec2-lab` |  
|  AMI |  Amazon Linux 2023 |  
|  Instance type |  `t3.micro` |  
|  Key pair |  create new, `key-lab`, RSA, `.pem` |  
|  VPC |  `vpc-lab` |  
|  Subnet |  `subnet-a` |  
|  Auto-assign public IP |  Enable |  
|  Security group |  select existing → `admin-sg` |  
|  Storage |  default |  

Leave the instance **running**. On the instance detail page confirm it has both a private IPv4 in `10.20.1.x` and a public IPv4.

Optional self-check from your own terminal (*not graded*):

```
chmod 400 key-lab.pem
ssh -i key-lab.pem ec2-user@<PUBLIC_IPv4>
```

If it fails, the cause is almost always the route table association or a missing public IP.

#### Part E — Concept tag (1 mark)

The concept is graded through a tag value, so the answer must be exact. Add this **extra** tag to `vpc-lab` — on the VPC only:

|  Tag key |  What to enter |
|---|---|
|  `csai321:hosts` |  The number of usable host addresses in `10.20.1.0/24`, digits only |  

No spaces, no units, no punctuation.

#### Grading summary

Every part is scored automatically from your account when you submit. Each item is scored independently — a mistake in one part does not cascade into the others.

|  Part |  Checks |  Marks |
|---|---|---|
|  A |  VPC CIDR is `10.20.0.0/16`; two subnets in two distinct AZs |  7 |  
|  B |  IGW attached to the VPC; only one subnet routes `0.0.0.0/0` to it |  4 |  
|  C |  `admin-sg` has exactly one inbound rule, TCP 22, from a single `/32` |  3 |  
|  D |  `ec2-lab` is a running `t3.micro` in `subnet-a`, carrying `admin-sg`, with a public IPv4 |  5 |  
|  E |  `csai321:hosts` on the VPC matches the expected value |  1 |  
|  — |  Any resource missing `csai321:lab = vpc-reach` is invisible to the grader and scores zero |  — |  
|    |  **Total** |  **20** |  

#### How to submit

Finish the build, confirm `ec2-lab` shows state **running** and every resource carries `csai321:lab = vpc-reach`, then paste your Learner Lab credentials (Access Key ID, Secret Access Key, Session Token) and the region `us-east-1` into the form below and submit. The grader reads your account **read-only**; nothing is uploaded and your credentials are not stored.

#### Do not terminate

Leave all resources in place until your run has been scored. Stopping the Learner Lab session is fine; terminating the instance or deleting the VPC is not.

#### Notes for the Learner Lab

- **Session resets (~4h):** build and submit in the *same* lab session, before your resources are torn down and your credentials expire.
- **Region:** everything must be created in `us-east-1`. Resources in another region are invisible to the grader and score zero, with no warning.
- Log in to the lab from the AWS Academy course page (link in your class portal).

---

## Topics covered

**Syllabus units:** 4.2 Subnetting and AWS VPC Design; 4.1 CIDR

- AWS lab: custom VPC 10.20.0.0/16, public and private subnets, IGW and a public route table, Q1
- Security group with SSH from a single /32, EC2 reachable on SSH, Q1
- Concept tag: usable hosts in 10.20.1.0/24 on AWS (251, after 5 reserved), Q1
