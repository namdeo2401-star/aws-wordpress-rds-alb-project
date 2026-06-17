# 🚀 AWS WordPress Deployment with VPC, RDS and Application Load Balancer

## 📌 Project Overview

Designed and deployed a secure WordPress application on AWS using a custom VPC, Amazon RDS MySQL and an Application Load Balancer.

This project demonstrates a real-world multi-tier architecture by separating the application and database layers while controlling communication using Security Groups.

---

## 🏗️ Architecture Diagram

```text
                 Internet
                     │
                     ▼
      ┌──────────────────────────┐
      │ Application Load Balancer│
      │      (Public Subnets)    │
      └─────────────┬────────────┘
                    │
                    ▼
         ┌──────────────────┐
         │ WordPress EC2    │
         │ Application Tier │
         └────────┬─────────┘
                  │
                  ▼
         ┌──────────────────┐
         │ Amazon RDS MySQL │
         │ Database Tier    │
         └──────────────────┘
```

---

## 🎯 Project Objective

Build a secure WordPress environment where:

✅ Users access the application through ALB

✅ WordPress runs on EC2

✅ Database runs on Amazon RDS

✅ Security Groups control communication

✅ Database remains inaccessible from the internet

---

## ☁️ AWS Services Used

| Service | Purpose |
|----------|----------|
| VPC | Network Isolation |
| EC2 | WordPress Hosting |
| RDS MySQL | Managed Database |
| ALB | Traffic Distribution |
| Security Groups | Access Control |
| Target Groups | Load Balancer Routing |

---

## 🔨 Implementation Steps

### Phase 1 – Networking

- Created custom VPC
- Created 3 Public Subnets
- Created 3 Private Subnets
- Attached Internet Gateway
- Configured Route Tables

### Phase 2 – Database

- Created RDS Subnet Group
- Created MySQL RDS Instance
- Configured RDS Security Group

### Phase 3 – Application

- Launched EC2 Instance
- Installed Apache
- Installed PHP
- Installed WordPress
- Connected WordPress to RDS

### Phase 4 – Load Balancing

- Created Target Group
- Registered EC2 Instance
- Created Application Load Balancer
- Verified Health Checks

---

## 📸 Screenshots

### Architecture

![Architecture](screenshots/architecture-diagram.png)

### VPC

![VPC](screenshots/vpc.png)

### RDS

![RDS](screenshots/rds.png)

### Target Group

![Target Group](screenshots/target-group.png)

### Load Balancer

![ALB](screenshots/alb.png)

### WordPress Homepage

![WordPress](screenshots/final-wordpress-homepage.png)

---

## 🎓 Key Learnings

- Public vs Private Subnets
- Security Group Referencing
- RDS Connectivity
- WordPress Database Configuration
- ALB Health Checks
- Multi-Tier Architecture Design

---

## 🚧 Challenges Faced

### RDS Connectivity

Issue:
Unable to connect WordPress to database.

Resolution:
Verified Security Group rules and RDS endpoint configuration.

### Target Group Health Checks

Issue:
Target appeared unhealthy.

Resolution:
Validated Apache service, Security Groups and Health Check Path.

---

## 🏆 Outcome

Successfully deployed and accessed WordPress using the ALB DNS endpoint while maintaining database isolation using private networking.

---

## 📚 Future Enhancements

- Auto Scaling Group
- Route53
- HTTPS using ACM
- CloudFront
- AWS WAF
- Terraform Automation
