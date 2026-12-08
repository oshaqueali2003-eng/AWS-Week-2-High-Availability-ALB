# AWS-Week-2-High-Availability-ALB
AWS Week-02 project demonstrates the deployment of a highly available web application on AWS.


# AWS Week 2 Assignment: Deploy a Highly Available Web Application

## 📌 Overview
This project demonstrates the deployment of a highly available web application on AWS. The architecture uses two EC2 instances across different Availability Zones, managed by an Application Load Balancer (ALB) to distribute traffic and ensure fault tolerance.

## 🏗️ Architecture Diagram
![Architecture Diagram](architecture.png) 


## 🌐 Network Design
- **VPC:** `project-AWS-02-vpc` (10.20.0.0/16)
- **Public Subnets:** Used for the Application Load Balancer (ap-south-1a and ap-south-1b).
- **Private Subnets:** Used for the EC2 Instances (ap-south-1a and ap-south-1b).
  <img width="1384" height="562" alt="Screenshot 2026-12-08 125129" src="https://github.com/user-attachments/assets/19323b76-9026-4774-9ba3-c1a6962949b1" />


## 🚦 Key Configurations

### 1. EC2 Instances (Application Servers)
- Launched two `t3.micro` instances in private subnets across two AZs.
- Installed Apache Web Server via User Data.
- **Backend 1** configured in AZ1, **Backend 2** configured in AZ2.

### 2. Security Groups
- **ALB-SG:** Allows HTTP (Port 80) from the internet (`0.0.0.0/0`).
- **EC2-SG:** Allows HTTP (Port 80) strictly from `ALB-SG` and SSH (Port 22) from my IP. No direct internet access to EC2.
  

### 3. Application Load Balancer (ALB)
- Created an Internet-facing ALB (`project-elb`) mapped to both public subnets.
- Configured a Target Group (`project-tg`) with HTTP on Port 80.
- Health check path set to `/`. Both instances passed health checks.

## 🧪 Testing & Results
1.  **Load Balancing:** Successfully accessed the ALB DNS name. Refreshing the page showed traffic routing to both Backend 1 and Backend 2.
2.  **Failover Test:** Stopped `project-web-02`. The Target Group marked it as Unhealthy. The ALB automatically routed all traffic to `project-web-01`, keeping the application online.

## 🧹 Cleanup
1.  Deleted the Application Load Balancer (`project-elb`).
2.  Deleted the Target Group (`project-tg`).
3.  Terminated both EC2 instances.
4.  (Optional) Deleted the Security Groups and VPC if not needed for future labs.

## 👨‍💻 Author
**Oshaque Ali**
