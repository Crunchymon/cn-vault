# Sample CN Contest Coding

- **Subject:** CN Lab - E
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=wjk80zs7wsfg
- Each question below has its own original link.

---

## Questions

### Question 1/1: Sample of Contest

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/qcb054ym9j25/

#### CSAI321 — Q3. Launch a Web Server and Lock Down Its Firewall

**Duration:** 20 minutes  ·  **Marks:** 15  ·  **Environment:** AWS Academy Learner Lab, AWS Console only, region `us-east-1`, Amazon Linux 2023, `t3.micro`.

#### Scenario

A web server has to be reachable by the public on HTTP and HTTPS, while administration stays locked to **your** machine alone. Build the security group first, then launch one instance behind it.

**You do not build a network in this question.** Use the **default VPC** that already exists in your lab account — do not create a VPC, subnet, internet gateway or route table. The whole exercise is the instance and its firewall.

Use the exact names given. The grader matches names literally, and a security group's name **cannot be changed after creation** — so read Part A before you start typing.

#### Mandatory tagging contract

Your work is found *only* through this tag. Both resources you create must carry it, in `us-east-1`:

|  Tag key |  Tag value |
|---|---|
|  `csai321:lab` |  `ec2-firewall` |  

Applies to: the **security group** and the **EC2 instance**. **Either one missing this tag is invisible to the grader and scores zero.** Both can be tagged at creation time — the console offers a tags panel on each.

#### Part A — The security group and its inbound rules (9 marks)

*Note:* AWS reserves the `sg-` prefix for security group IDs and will reject a name that starts with it. The name below is `web-sg`, not `sg-web`. Type it exactly — it cannot be edited afterwards.

**EC2 → Security groups → Create security group**

|  Field |  Value |
|---|---|
|  Name |  `web-sg` |  
|  Description |  `csai321 public web server` |  
|  VPC |  the **default** VPC |  

Add **exactly three** inbound rules — no more, no fewer:

|  # |  Type |  Protocol |  Port |  Source |
|---|---|---|---|---|
|  1 |  SSH |  TCP |  22 |  **My IP** — must resolve to a single `/32` |  
|  2 |  HTTP |  TCP |  80 |  `0.0.0.0/0` (Anywhere-IPv4) |  
|  3 |  HTTPS |  TCP |  443 |  `0.0.0.0/0` (Anywhere-IPv4) |  

Leave **outbound at its default** (all traffic allowed). Do not add an IPv6 source to any rule — an *Anywhere-IPv6* entry counts as a fourth rule and will cost you the rule-count mark.

The whole point of the split: **ports 80 and 443 are public, port 22 is not.** SSH open to `0.0.0.0/0` scores zero for that item even though the server would still work — an administrative port exposed to the internet is the single most common way a lab instance gets compromised.

#### Part B — The instance (5 marks)

**EC2 → Instances → Launch instances**

|  Setting |  Value |
|---|---|
|  Name |  `web-server` |  
|  AMI |  Amazon Linux 2023 |  
|  Instance type |  `t3.micro` |  
|  Key pair |  create new, `key-web`, RSA, `.pem` (or proceed without one) |  
|  Network |  the **default** VPC, any default subnet |  
|  Auto-assign public IP |  **Enable** |  
|  Security group |  select existing → `web-sg` |  
|  Storage |  default |  

Nothing needs to be installed on it. Leave the instance **running**, and confirm on the instance detail page that it has a public IPv4 and that `web-sg` is attached.

**Launch exactly one instance named `web-server`.** If an earlier attempt is still around, terminate it — two instances carrying that name make the grading ambiguous and the part scores zero.

#### Part C — Concept tag (1 mark)

The concept is graded through a tag value, so the answer must be exact. Add this **extra** tag to the `web-server` instance:

|  Tag key |  What to enter |
|---|---|
|  `csai321:defaultrules` |  The number of **inbound** rules a brand-new security group has before you add any, digits only |  

No spaces, no units, no punctuation.

#### Grading summary

Every part is scored automatically from your account when you submit. Each item is scored independently — a mistake in one does not cascade into the others.

|  Part |  Checks |  Marks |
|---|---|---|
|  A |  SSH on 22 from a single `/32` and not the world (3); HTTP on 80 admitted (2); HTTPS on 443 admitted (2); exactly three inbound rules in total (2) |  9 |  
|  B |  `web-server` is a running `t3.micro` with a public IPv4, carrying `web-sg` |  5 |  
|  C |  `csai321:defaultrules` on the instance matches the expected value |  1 |  
|  — |  Either resource missing `csai321:lab = ec2-firewall` is invisible to the grader and scores zero |  — |  
|    |  **Total** |  **15** |  

#### How to submit

Finish the build, confirm `web-server` shows state **running** and that both it and `web-sg` carry `csai321:lab = ec2-firewall`, then paste your Learner Lab credentials (Access Key ID, Secret Access Key, Session Token) and the region `us-east-1` into the form below and submit. The grader reads your account **read-only**; nothing is uploaded and your credentials are not stored.

#### Do not terminate

Leave both resources in place until your run has been scored. Stopping the Learner Lab session is fine; terminating the instance or deleting the security group is not.

#### Notes for the Learner Lab

- **Session resets (~4h):** build and submit in the *same* lab session, before your resources are torn down and your credentials expire.
- **Region:** everything must be created in `us-east-1`. Resources in another region are invisible to the grader and score zero, with no warning.
- **"My IP"** fills in your current public address as a `/32`. If your network changes between building and submitting, the rule is still a `/32` and still scores — it does not have to match where you are sitting at submission time.
- Log in to the lab from the AWS Academy course page (link in your class portal).

---

## Topics covered

**Syllabus unit:** 5.3 Firewalls, Security Groups and NACLs

- AWS lab (sample contest): security group with exactly three inbound rules, 80 and 443 public, 22 from My IP only, Q1
- Launch an EC2 web server behind it, Q1
- Concept tag: a new security group has 0 inbound rules, Q1
