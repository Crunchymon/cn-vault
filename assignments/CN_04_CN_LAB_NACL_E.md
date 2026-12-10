# CN_LAB_NACL_E

- **Subject:** CN - E (Computer Networks)
- **Type:** Assignment (Post Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=vkj9ehlvrwsn
- Each question below has its own original link.

---

## Questions

### Question 1/1: Network ACLs

**Type:** Game · **Difficulty:** Medium

**Original link:** https://my.newtonschool.co/playground/game/nnmqeok2k7oh/

#### The Stateless Wall

*Continues Lab 9A · network ACLs · ephemeral ports · rule priority*

---

#### Scenario

Your startup's security team reviewed the two-tier VPC you built in Lab 9A and raised a concern. The backend EC2 is protected by a Security Group, but Security Groups are attached to individual instances. The team wants a **subnet-level** firewall so that even if someone launches a rogue EC2 in the public subnet without the correct Security Group, the private subnet's network boundary still blocks it.

You agree to add a **Network ACL** to the private subnet. You are confident it will work — after all, you just need to allow port 8080 inbound, the same rule that already exists in the Security Group. You make the change, go to test it… and the connection breaks.

This lab is about understanding *why* it broke, and what that reveals about the fundamental difference between Security Groups and Network ACLs.

---

#### Your existing environment (from Lab 9A)

Start your Learner Lab session, start both EC2 instances if stopped, and wait for status checks to pass. Verify these values in your console before starting.

|  Resource |  Expected |
|---|---|  
|  Region |  us-east-1 |  
|  VPC |  Lab9-VPC — 10.40.0.0/16 |  
|  Public subnet |  Lab9-Public-Subnet — 10.40.1.0/24 (web EC2 lives here) |  
|  Private subnet |  Lab9-Private-Subnet — 10.40.2.0/24 (backend EC2 lives here) |  
|  Backend service |  HTTP server on TCP port 8080 |  

#### Confirm the baseline before you start

SSH into the web EC2 (or use EC2 Instance Connect). Set the backend's private IP and confirm the service is up:

```
DB_IP=<backend-private-ip>          # find this in EC2 → Instances
curl -i --max-time 6 http://$DB_IP:8080/
```

If this returns **HTTP 200**, you are ready. If not, fix Lab 9A before continuing.

**Important:** Record the NACL currently associated with the private subnet before you touch anything. You will need to restore it at the end.

---

#### Challenge 1 — Add a subnet-level firewall  (~15 min)

Create a custom Network ACL called `lab9-private-nacl` inside `Lab9-VPC`. Add a rule that allows your public subnet to reach the backend on port 8080. Associate this NACL with the **private subnet only** — do not touch the public subnet.

Now run the curl again:

```
curl -i --max-time 6 http://$DB_IP:8080/
```

**What happened?**  
Write down the result. Did it behave the same as the Security Group rule? If not — form a hypothesis for *why* before reading further.

---

#### Challenge 2 — Diagnose the broken connection  (~20 min)

Your NACL allows the request to reach the backend. But a TCP connection is not just one packet — it is a two-way conversation.

Think about what happens after the backend receives the HTTP request on port 8080. It needs to send a response. The response is a new packet, going in a *different direction*, to a *different destination port*.

**Questions to answer before changing anything:**

1. In which direction does a response packet leave the private subnet?
2. What is the destination port of the response? Is it port 8080?
3. Does your NACL currently have any rule that allows this response out?
4. Why did the *Security Group* in Lab 9A not need a separate outbound rule for responses?

To observe the actual port your curl client uses, run this on the web EC2:

```
curl --local-port 45000-45000 --max-time 6 -i http://$DB_IP:8080/
```

This forces curl to use local port 45000 as its source port. The response from the backend will target *that* port on the way back.

Now add an outbound NACL rule to allow responses. Think carefully about *what port* and *what direction* the response travels before you add the rule. Verify your fix works, then try a different source port:

```
curl --local-port 45001-45001 --max-time 6 -i http://$DB_IP:8080/
```

**What happened when you changed only the source port from 45000 to 45001?**  
Does the Security Group care which source port the client uses for a return-traffic decision?

Fix the outbound rule so that *any* normal client source port produces a successful response, without opening all traffic. Verify with both of these:

```
curl --local-port 45001-45001 --max-time 6 -i http://$DB_IP:8080/
curl -i --max-time 6 http://$DB_IP:8080/
```

---

#### Challenge 3 — Rule priority  (~15 min)

Your NACL now has a working inbound ALLOW rule. Add a second inbound rule that **DENY**s all traffic to port 8080 from anywhere, and give it a *lower rule number* than your existing ALLOW rule.

```
curl -i --max-time 6 http://$DB_IP:8080/
```

**What happened, and why?**  
Now add a third rule — an ALLOW for your public subnet on port 8080 — and give it a rule number *lower* than the DENY. Run curl again. Explain why the result changed.

---

#### Challenge 4 — Something a Security Group cannot do  (~10 min)

Find the **private IPv4 address** of your web EC2 instance.

Add a single inbound rule to `lab9-private-nacl` that blocks *only that specific IP address* on port 8080, while still allowing the rest of the public subnet. Verify the block works, then remove the rule and verify connectivity is restored.

**Reflection:**  
Can you achieve this same "block one specific IP" behaviour using a Security Group alone? Why or why not?

---

#### Final reflection — the key insight

Before submitting, make sure you can answer this in your own words:

**In Lab 9A, the Security Group on the backend EC2 allowed inbound TCP port 8080 and that was enough for the curl to work. In Lab 9B, adding a NACL with the same inbound rule broke the connection. Why?**

|  Property |  Security Group |  Network ACL |
|---|---|---|  
|  Applied at |  Network interface (per EC2) |  Subnet boundary |  
|  Stateful? |  Yes — fill in from your observation |  No — fill in from your observation |  
|  Return traffic |  Fill in |  Fill in |  
|  Explicit DENY supported |  Fill in |  Fill in |  
|  Rule evaluation order |  Fill in |  Fill in |  

---

#### Cleanup before submitting

1. Restore the private subnet's NACL association to the **original NACL** you recorded at the start.
2. Confirm the baseline curl returns **HTTP 200** again.
3. Delete `lab9-private-nacl` once it is no longer associated with any subnet.
4. Do **not** delete the VPC, subnets, or EC2 instances — they may be needed for future labs.

---

#### Submit for grading

The grader checks that your Lab 9A infrastructure is intact and routing is clean after your experiments.

1. Go to the Learner Lab page → **AWS Details**.
2. Copy and paste below the **Access Key ID**, **Secret Access Key**, and **Session Token**.
3. Enter region **us-east-1** and submit.

---

## Topics covered

**Syllabus unit:** 5.3 Firewalls, Security Groups and NACLs

- AWS lab: subnet-level Network ACL on the private subnet, Q1
- Why the same inbound rule breaks the connection: NACLs are stateless, Q1
- Ephemeral ports: an outbound rule for the client's return port range, Q1
- Rule-number priority between ALLOW and DENY, Q1
- Blocking one IP with a NACL deny, which a Security Group can't do, Q1
