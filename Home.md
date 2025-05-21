# CMS Solution Design Document

**Prepared by**: Syed  
**Date**: 2025-05-21  
**Version**: 1.0  

---
# **Demo URL:** http://demo-ALB-77093254.ap-southeast-2.elb.amazonaws.com
 
## Contents
1. [Introduction](#1-introduction)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Infrastructure Components](#3-infrastructure-components)  
   3.1 [Networking](#31-networking)  
   3.2 [Security](#32-security)  
   3.3 [Compute & Storage](#33-compute--storage)  
4. [Achievements](#4-achievements)  
5. [Recommendations](#5-recommendations)  
   5.1 [Security Enhancements](#51-security-enhancements)  
   5.2 [High Availability](#52-high-availability)  
   5.3 [Cost Optimization](#53-cost-optimization)  
6. [Docker container info](#6-docker-container-info)
---

## 1. Introduction
This document demonstrates serverless approach of hosting a CMS application in AWS Cloud using:
- ECS Fargate (Docker containers 'Directus')
- RDS MySQL (Multi-AZ)
- ALB (Public-facing)
- Terraform (Infrastructure as Code)

**Key Features**:
- **Scalable**: Auto-scaling ECS tasks (2–4 containers)
- **Secure**: Isolated subnets, Bastion host, least-privilege access
- **Highly Available**: Multi-AZ RDS and VPC design

---

## 2. Architecture Diagram
![CMS Architecture Diagram](https://github.com/user-attachments/assets/936bf673-8e3b-41a5-b453-836a582067e6)

**Key Components**:
- VPC with 3 AZs (Public/Private subnets)
- ALB → ECS → RDS MySQL
- NAT Gateway + Internet Gateway
- Bastion Host (SSH jumpbox)

---

## 3. Infrastructure Components

### 3.1 Networking
| Component          | Configuration                          |
|--------------------|----------------------------------------|
| VPC               | CIDR: `10.0.0.0/16`, DNS enabled       |
| Public Subnets    | 1 per AZ (`10.0.1.0/24`, `10.0.2.0/24`, etc.) |
| Private Subnets   | 1 per AZ (`10.0.10.0/24`, `10.0.11.0/24`, etc.) |
| Internet Gateway  | Attached to VPC                        |
| NAT Gateway       | EIP in Public Subnet                   |

### 3.2 Security
- **Public (Bastion)**: SSH (port 22) from a known public IP.
- **Private (ECS)**: HTTP (80) from ALB only
- **ALB**: HTTP traffic from internet
- **Directus**: Custom ports (e.g., 8055 for CMS API)

### 3.3 Compute & Storage
- **Bastion Host**: EC2 `t3.micro` (SSH access)
- **ECS Cluster**: Fargate, 2-4 tasks (CPU auto-scaling)
- **RDS MySQL**: Multi-AZ deployment
- **ALB**: Routes HTTP traffic to ECS

---

## 4. Achievements
✅ **Implemented**:
- Terraform-managed VPC, IGW, NAT, EC2, Security Groups
- ECS auto-scaling (2 min, 4 max tasks). 
- This infrastructure is designed to scale horizontally at application level, however, when the application data demands grows, consider scaling RDS infrastructure to suite the demand. One option is to consider using Serverless MYSQL.
- ALB restricting CMS traffic

✅ **Security**:
- No public RDS/ECS exposure

---

## 5. Recommendations

### 5.1 Security Enhancements

Due to lack of hosted domain, this solution is using http but in production it must be using traffic over https.

🔹 **HTTPS (ALB + ACM)**  
- *Action*: Add HTTPS listener (443) with ACM  
- *Benefit*: Encrypts CMS traffic  

🔹 **AWS WAF**  
- *Action*: Block SQLi/XSS attacks  
- *Benefit*: Protects against exploits  

🔹 **GuardDuty**  
- *Action*: Enable threat detection 

🔹 **Database Security**  
- *Action*: Create a dedicated DB user for CMS Database

### 5.2 High Availability
🔹 **Multi-AZ NAT Gateway**  
- *Action*: Deploy NAT in each AZ  
- *Benefit*: Avoids single point of failure  

### 5.3 Cost Optimization
🔹 **ALB Access Logs to S3**  
- *Action*: Enable logging for traffic analysis  

---

## 6. Docker container info

- Information about the Directus Docker container can be found at the following link:
https://hub.docker.com/r/directus/directus