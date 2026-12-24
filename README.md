# 01 - EC2 Web Server Project

## Project Overview
This project demonstrates how to launch an Amazon EC2 instance and host a website using Apache Web Server on AWS.

## AWS Services Used
- Amazon EC2
- Security Groups
- Key Pair

## Project Architecture

```text
User Browser
     |
     | HTTP (Port 80)
     |
Security Group
     |
EC2 Instance
     |
Apache Web Server
     |
Website
```

## Implementation Steps

### 1. Launch EC2 Instance
- Open AWS Management Console.
- Navigate to Amazon EC2.
- Launch an EC2 instance.
- Select Amazon Linux AMI.
- Choose instance type.
- Create or select a Key Pair.
- Configure Security Group.
- Launch the instance.

### 2. Security Group Configuration

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

### 3. Connect to EC2
- Select the running EC2 instance.
- Click Connect.
- Connect using EC2 Instance Connect or SSH.

### 4. Install Apache Web Server
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

### 5. Create Website

```bash
echo "<h1>My First AWS EC2 Web Server</h1>" | sudo tee /var/www/html/index.html
```

### 6. Test Web Server
- Copy the EC2 Public IPv4 address.
- Open a browser.
- Enter:

```text
http://YOUR-PUBLIC-IP
```

- Verify that the website is displayed.

## Project Outcome
Successfully hosted a simple website using Amazon EC2 and Apache Web Server.

## What I Learned
- Launching EC2 instances.
- Configuring Security Groups.
- Connecting to EC2.
- Installing Apache.
- Hosting a website on AWS.

## Cleanup
- Stop or terminate the EC2 instance when it is no longer needed.
- Delete unused resources to avoid unnecessary AWS charges.


## Project Screenshots

### 1. EC2 Instance Running
![EC2 Instance](ec2-instance.png)

### 2. Security Group Configuration
![Security Group](security-group.png)

### 3. Apache Web Server Running
![Apache Running](Apache-running.png)

### 4. Website Hosted on EC2
![Website Hosted](website-host.png)
