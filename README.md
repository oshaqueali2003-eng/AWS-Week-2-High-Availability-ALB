# AWS Week 2 Assignment: Deploying a Highly Available Web Application

## 📌 Project Overview
This repository contains the implementation of a highly available and fault-tolerant web application architecture deployed on Amazon Web Services (AWS). The primary objective of this project was to eliminate single points of failure by distributing application traffic across multiple Availability Zones (AZs) and managing it through an Application Load Balancer (ALB). 

The architecture ensures that the web application remains continuously accessible to users, even if an entire server or an individual Availability Zone experiences an unexpected failure. This lab demonstrates core cloud networking concepts, including VPC subnet isolation, strict Security Group configurations, target group health checks, and automated traffic failover.

## 🏗️ Architecture Diagram
![Architecture Diagram](architecture.png)
<img width="1344" height="756" alt="Gemini_Generated_Image_z7siuqz7siuqz7si" src="https://github.com/user-attachments/assets/e7ce4678-1577-4753-94d8-070d46179123" />


## 🌐 Network Design & Infrastructure
The entire infrastructure is built within a custom Virtual Private Cloud (VPC) using the CIDR block `10.20.0.0/16`. To ensure high availability, the network is logically divided into multiple subnets spanning two distinct Availability Zones (`ap-south-1a` and `ap-south-1b`).

<img width="1384" height="562" alt="Screenshot 2026-12-08 125129" src="https://github.com/user-attachments/assets/2cb6e056-f135-4c6a-b757-00a852d3d6e9" />


The Application Load Balancer is placed in the **Public Subnets** to receive traffic from the internet, while the actual application servers (EC2 instances) are securely isolated within the **Private Subnets**. This dual-layer subnet approach prevents direct public access to the backend servers, significantly reducing the attack surface.

<img width="1663" height="666" alt="Screenshot 2026-12-08 125147" src="https://github.com/user-attachments/assets/f6a85e79-5504-4ea4-9427-0c5d62dd2dad" />


## 🚦 Key Implementations & Configurations

**1. Application Server Deployment (EC2):**
Two Amazon Linux 2023 EC2 instances (`t3.micro`) were launched in separate private subnets across two AZs. To automate the setup, a Bash script was passed via the **User Data** field during launch. This script automatically updated the server, installed the Apache Web Server (`httpd`), started the service, and created a custom `index.html` page. One server acts as "Backend 1" and the other as "Backend 2" to clearly distinguish traffic routing.

<img width="1667" height="639" alt="Screenshot 2026-12-08 124809" src="https://github.com/user-attachments/assets/bd456819-9c89-4349-9445-1528de9c92e6" />


**2. Strict Security Group Rules (Least Privilege):**
Security was a primary focus in this design. Two distinct Security Groups were created:
- **ALB-SG:** Attached to the Load Balancer, allowing inbound HTTP traffic (Port 80) from anywhere (`0.0.0.0/0`) to ensure public accessibility.
- **EC2-SG:** Attached to the backend instances. It strictly allows HTTP (Port 80) traffic **only** from the `ALB-SG`. SSH access (Port 22) is restricted solely to the administrator's specific IP address. The servers are completely shielded from direct internet access.

  <img width="1796" height="536" alt="Screenshot 2026-12-08 124736" src="https://github.com/user-attachments/assets/4ffd72ea-8085-467c-94b6-b13a9e962eab" />


**3. Application Load Balancer & Target Group:**
An Internet-facing ALB (`project-elb`) was provisioned across both public subnets. A Target Group (`project-tg`) was created using the HTTP protocol on Port 80, with a health check path of `/`. Both EC2 instances were registered as targets. The ALB continuously monitors these targets and distributes incoming requests using a round-robin algorithm.

<img width="1600" height="817" alt="Screenshot 2026-12-08 124639" src="https://github.com/user-attachments/assets/51e48cff-d794-434b-b00e-09a889ae3b5f" />

<img width="1643" height="629" alt="Screenshot 2026-12-08 124719" src="https://github.com/user-attachments/assets/925f92f5-ccd0-4386-9c77-836b08b44a78" />


## 🧪 Connectivity & Failover Testing (Evidence)

To validate the architecture, the following tests were conducted and documented:

- **Load Balancing Test:** By accessing the ALB's DNS name (`project-elb-2065529640.ap-south-1.elb.amazonaws.com`) in a web browser and refreshing the page, the requests successfully alternated between "Hello from Backend 1" and "Hello from Backend 2". This proved that the ALB was correctly distributing the workload.

<img width="1140" height="515" alt="Screenshot 2026-12-08 124523" src="https://github.com/user-attachments/assets/4b38109c-07cc-4939-a116-d09178b62275" />

  
- **High Availability / Failover Test:** To simulate a real-world failure, the `web-2` EC2 instance was manually stopped. The Target Group immediately detected the failure via health checks and marked the target as "Unhealthy". Upon refreshing the browser, the ALB intelligently routed 100% of the traffic to the healthy `web-1` instance. The application remained fully operational without any downtime, proving the system's fault tolerance.

  <img width="1663" height="565" alt="Screenshot 2026-12-08 125056" src="https://github.com/user-attachments/assets/0a4fd2b8-9a22-400c-bb9b-8e1b471751ac" />

  <img width="1159" height="533" alt="Screenshot 2026-12-08 124927" src="https://github.com/user-attachments/assets/edd55314-8d4b-41ef-b666-c73ff3ecb2ef" />



## 🚀 Deployment Summary
1. Configured the VPC, Public Subnets, and Private Subnets across two AZs.
2. Created Security Groups (ALB-SG and EC2-SG) with strict least-privilege rules.
3. Launched two EC2 instances with automated Apache installation via User Data.
4. Configured a Target Group with HTTP health checks.
5. Deployed an Internet-facing Application Load Balancer.
6. Conducted traffic distribution and failover tests.

## 🧹 Cleanup Steps
To prevent unnecessary AWS billing, all resources were systematically deleted after capturing the required evidence:
1. Deleted the Application Load Balancer (`project-elb`).
2. Deleted the Target Group (`project-tg`).
3. Terminated both EC2 instances (`project-web-01` and `project-web-02`).
4. (Optional) Removed Security Groups and VPC resources if no longer required.

## 👨‍💻 Author
**Oshaque Ali**
- Cloud & DevOps Enthusiast
- GitHub: [oshaqueali2003-eng](https://github.com/oshaqueali2003-eng)
