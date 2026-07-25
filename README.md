\# AWS EC2 Static Website Hosting using Nginx



\## Project Overview



This project demonstrates how to deploy a static HTML, CSS, and JavaScript website on an Amazon EC2 instance using Nginx. The infrastructure was built manually by creating a custom VPC, configuring networking, launching an EC2 instance, installing Nginx, and hosting the website.



\---



\## AWS Services Used



\- Amazon VPC

\- Public Subnet

\- Private Subnet

\- Internet Gateway

\- Route Table

\- Security Group

\- Amazon EC2

\- Amazon Linux 2023

\- Nginx



\---



\## Architecture



```

Internet

&#x20;   │

&#x20;   ▼

Internet Gateway

&#x20;   │

&#x20;   ▼

Public Subnet

&#x20;   │

&#x20;   ▼

EC2 Instance

&#x20;   │

&#x20;   ▼

Nginx Web Server

&#x20;   │

&#x20;   ▼

Static Website

```



\---



\## Steps Performed



1\. Created a custom VPC.

2\. Created Public and Private Subnets.

3\. Attached an Internet Gateway.

4\. Configured Route Tables.

5\. Created a Security Group.

6\. Allowed SSH (22) from My IP.

7\. Allowed HTTP (80) from Anywhere.

8\. Launched an Amazon Linux 2023 EC2 instance.

9\. Connected to the instance using SSH and a PEM key.

10\. Installed Nginx.

11\. Deployed a static HTML/CSS/JavaScript website.

12\. Verified the deployment using the EC2 Public IP.



\---



\## Security Group Rules



| Port | Protocol | Source |

|------|----------|--------|

| 22 | SSH | My IP |

| 80 | HTTP | Anywhere (0.0.0.0/0) |



\---



\## Linux Commands Used



```bash

sudo dnf install nginx -y

sudo systemctl start nginx

sudo systemctl enable nginx

sudo systemctl reload nginx

```



\---



\## Skills Demonstrated



\- Amazon EC2

\- Amazon VPC

\- Security Groups

\- Linux

\- SSH

\- Nginx

\- Static Website Hosting

\- Networking



\---



\## Project Status



✅ Completed



\---



\## Author



\*\*Kalik Sharma\*\*

