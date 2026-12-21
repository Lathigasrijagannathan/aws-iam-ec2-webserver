# AWS Security Group Configuration

## 1. Objective
To understand how AWS Security Groups control inbound and outbound network traffic.

## 2. Introduction
A Security Group acts as a virtual firewall for AWS resources such as EC2 instances.

## 3. Proposed Inbound Rules

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

## 4. Rule Explanation

### SSH - Port 22
Used for secure remote administration of an EC2 instance.

### HTTP - Port 80
Allows users to access a web server through a browser.

### HTTPS - Port 443
Allows secure web traffic when HTTPS is configured.

## 5. Security Best Practices
- Restrict SSH access to trusted IP addresses.
- Allow only necessary ports.
- Avoid opening unnecessary inbound traffic.
- Review security group rules regularly.

## 6. Evidence Status
Security Group configuration documentation prepared.

Actual AWS Security Group configuration: Pending.

## 7. Conclusion
Security Groups help protect EC2 instances by controlling network access.
