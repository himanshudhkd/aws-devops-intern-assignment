# AWS DevOps Engineer Intern Assignment

# Assignment Objective

The objective of this assignment is to deploy a simple static website on an AWS EC2 Ubuntu instance using Nginx web server, perform basic Linux administration tasks, and upload the project files to GitHub with proper documentation.

---

# AWS Services Used

- Amazon EC2
- Amazon VPC (Default)
- Security Group
- Key Pair
- Public IPv4 Address

---

# Technologies Used

- AWS EC2
- Ubuntu Linux
- Nginx
- HTML
- Git
- GitHub
- SSH

---

# Project Architecture

```
User Browser
      │
      ▼
Public IPv4 Address
      │
      ▼
AWS EC2 Instance (Ubuntu)
      │
      ▼
Nginx Web Server
      │
      ▼
Custom HTML Website
```

---

# Task 1 - EC2 Instance Creation

## Instance Details

- Instance Name: DevOps-Assignment
- Operating System: Ubuntu Server 24.04 LTS
- Instance Type: t2.micro (AWS Free Tier)
- Storage: 8 GB gp3
- Key Pair: DevOps-Key.pem

## Security Group Configuration

### Inbound Rules

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| SSH | TCP | 22 | Anywhere (0.0.0.0/0) |
| HTTP | TCP | 80 | Anywhere (0.0.0.0/0) |

---

# Task 2 - Linux Commands Used

## Update Package List

```bash
sudo apt update
```

## Upgrade Installed Packages

```bash
sudo apt upgrade -y
```

## Install Nginx

```bash
sudo apt install nginx -y
```

## Check Nginx Status

```bash
sudo systemctl status nginx
```

## Restart Nginx

```bash
sudo systemctl restart nginx
```

## Enable Nginx

```bash
sudo systemctl enable nginx
```

## Check Disk Usage

```bash
df -h
```

## Check Memory Usage

```bash
free -h
```

## Check Running Processes

```bash
ps aux
```

---

# Task 3 - Website Deployment

The default Nginx web page was replaced with a custom HTML page containing:

- Name
- College
- Branch
- Email
- Current Date

## Navigate to Web Directory

```bash
cd /var/www/html
```

## Edit HTML File

```bash
sudo nano index.html
```

## Save File

```
CTRL + O
ENTER
CTRL + X
```

Website URL:

```
http://<EC2-PUBLIC-IP>
```

---

# Task 4 - Git & GitHub

## Initialize Git Repository

```bash
git init
```

## Add Files

```bash
git add .
```

## Commit Changes

```bash
git commit -m "Initial Commit"
```

## Rename Branch

```bash
git branch -M main
```

## Add Remote Repository

```bash
git remote add origin 
```

## Push Code

```bash
git push -u origin main
```

---

# Project Files

```
AWS-DevOps-Assignment/
│
├── index.html
├── README.md
├── Report.pdf
└── Screenshots/
      ├── EC2 Dashboard
      ├── Security Group
      ├── SSH Login
      ├── Nginx Installation
      ├── Nginx Status
      ├── Website
      ├── GitHub Repository
      └── Docker Bonus
```

---

# Bonus Task

Docker was installed on the EC2 instance.

Commands used:

```bash
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo docker run hello-world
```

---

# Problems Faced

- Configuring the Security Group correctly to allow HTTP traffic.
- Connecting to the EC2 instance using SSH for the first time.
- Understanding the Linux directory structure.
- Replacing the default Nginx webpage with a custom HTML page.

---

# Learnings

During this assignment, I learned:

- How to launch an EC2 instance on AWS.
- How Security Groups work.
- How to connect to an EC2 instance using SSH.
- Basic Linux administration commands.
- How to install and manage the Nginx web server.
- How to host a static website on AWS.
- How to use Git and GitHub for version control.
- Basic Docker installation and container execution.

---

# Time Taken

Approximately 2–3 hours.

---

# Deliverables

- AWS EC2 Instance
- Security Group
- Nginx Installed
- Custom Website Hosted
- GitHub Repository
- PDF Documentation
- Screenshots
- Bonus Task (Docker)

---
