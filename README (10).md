# Testing VPC Connectivity on AWS

A hands-on project testing network connectivity within a custom AWS VPC — connecting to EC2 instances, verifying public-to-private server communication, and confirming internet access, while troubleshooting real security group and network ACL misconfigurations along the way.

**Project reference:** [NextWork — Testing VPC Connectivity](http://nextwork.ai/projects/aws-networks-connectivity)

---

## Overview

Amazon VPC (Virtual Private Cloud) lets you build an isolated, private network in AWS where you control IP ranges, subnets, route tables, internet gateways, security groups, and network ACLs. In this project, I used a VPC to test connectivity across a small network of EC2 instances — verifying that a public server could be reached remotely, that public and private servers could talk to each other, and that the public server had outbound internet access.

## Architecture

```
Internet
   │
Internet Gateway
   │
┌──────────────────────────────┐
│           VPC                │
│                               │
│  ┌─────────────┐  ping   ┌──────────────┐
│  │ Public       │◄───────►│ Private      │
│  │ Subnet       │         │ Subnet       │
│  │ (EC2: public │         │ (EC2: private│
│  │ server)      │         │ server)      │
│  └─────────────┘         └──────────────┘
│         │                                │
└─────────┼────────────────────────────────┘
          │ curl
          ▼
     External websites
```

## Tech stack

- **Amazon VPC** — custom network with public and private subnets
- **Amazon EC2** — public and private instances
- **EC2 Instance Connect** — browser-based SSH access
- **Security Groups & Network ACLs** — traffic control at instance and subnet level
- **Internet Gateway & Route Tables** — outbound internet access
- **ping / curl** — connectivity testing tools

## What I built — step by step

### 1. Connected to the public EC2 instance
Used EC2 Instance Connect through the AWS Console to remotely access the public server. First attempt failed — the security group didn't allow inbound SSH (port 22) traffic. Fixed it by adding an inbound rule for SSH from EC2 Instance Connect, then reconnected successfully.

![EC2 Instance Connect](docs/screenshots/01-ec2-connection-error.png)
![EC2 Instance Connect](docs/screenshots/02-ec2-successful-connection.png)

### 2. Tested public-to-private server connectivity with `ping`
Ran `ping <private-server-private-IP>` from the public server. The first attempt sent the request but got no reply — meaning traffic wasn't reaching the private server, or the response was being blocked.
![EC2 Instance Connect](docs/screenshots/03-Private-Server-connection-blocked.png)

**Root cause:** the private subnet's network ACL and security group weren't configured to allow ICMP traffic.

**Fix:** updated both the inbound and outbound NACL rules to allow ICMP (IPv4) from the public subnet, and updated the private security group to allow ICMP from the public security group. Re-ran the ping — got replies, confirming the two instances could communicate inside the VPC.
![EC2 Instance Connect](docs/screenshots/04-ec2-ping-success.png)

### 3. Verified internet access with `curl`
From the public server, ran `curl` against external sites (`example.com`, `learn.nextwork.org`, and a NextWork project page) and got back full HTML responses — confirming the internet gateway, route table, and security group rules were correctly allowing outbound traffic.
![EC2 Instance Connect](docs/screenshots/05-curl-output.png)
## Key concept: ping vs. curl

| | Ping | Curl |
|---|---|---|
| **Protocol** | ICMP | HTTP/HTTPS |
| **Purpose** | Checks if a host is reachable, measures response time | Retrieves data/content from a server |
| **Used here for** | Public ↔ private EC2 communication | Public EC2 ↔ internet |

## What I learned

The main surprise was that **network security in a VPC operates in layers that both have to agree.** I expected updating either the network ACL or the security group would be enough to allow ICMP traffic between servers — but both had to explicitly permit it before ping actually worked. NACLs act at the subnet level and security groups at the instance level, and traffic gets evaluated against both. That layered-defense model is something I hadn't internalized until I saw it block traffic firsthand and had to debug it from both sides.

## Time to complete

~55–60 minutes, including environment setup, connecting to instances, troubleshooting the ICMP block, and verifying both internal and internet connectivity.

## Next steps / how I'd extend this

- Add a NAT Gateway so the private instance can reach the internet for updates without being publicly exposed
- Automate the VPC, subnet, and security group setup with Terraform or CloudFormation instead of manual console configuration
- Add VPC Flow Logs to capture and analyze traffic for deeper visibility into allowed/denied connections

---

*Part of my hands-on AWS learning path through [NextWork](https://nextwork.ai).*
