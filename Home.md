# CMS Solution Design Document

Prepared by [Syed]
Date: [21/05/25]
Version: 1.0
________________________________________
# Contents
# 1. Introduction	
# 2. Architecture Diagram	
# 3. Infrastructure Components	
## 3.1 Networking	
## 3.2 Security	
## 3.3 Compute & Storage	
# 4. Achievements	
# 5. Recommendations	
## 5.1 Security Enhancements	
## 5.2 High Availability	
## 5.3 Cost Optimization	

________________________________________
## 1. Introduction
This document demonstrates serverless approach of hosting a CMS in AWS Cloud using:
* ECS Fargate (Docker containers)
* RDS MySQL (Multi-AZ)
* ALB (Public-facing)
* Terraform (Infrastructure as Code)
### Key Features:
* Scalable: Auto-scaling ECS tasks (2–4 containers)
* Secure: Isolated subnets, Bastion host, least-privilege access
* Highly Available: Multi-AZ RDS and VPC design

## 2. Architecture Diagram
![image](https://github.com/user-attachments/assets/936bf673-8e3b-41a5-b453-836a582067e6)

Key Components:
• VPC with 3 AZs (Public/Private subnets)
• ALB → ECS → RDS MySQL
• NAT Gateway + Internet Gateway
• Bastion Host (SSH jumpbox)

