My First Linux Project
# Linux Server Setup and Web Server Deployment on AWS EC2

## Project Overview
A hands-on project covering Linux administration, networking, AWS EC2 configuration, SSH authentication, and Nginx website deployment.

## Technologies Used
- AWS EC2
- Ubuntu Linux 26.04 LTS
- Nginx
- SSH
- Linux CLI
- WSL Ubuntu

## 1. Linux Administration
- Linux CLI commands
- File and directory management
- File permissions
- User and group management
- Process management
- Service management

## 2. Networking and Security
- IP addressing
- DNS resolution
- Network ports
- Ping, curl and traceroute
- SSH connectivity
- AWS Security Groups
- Firewall basics

## 3. AWS EC2 Server Setup
- Created an EC2 virtual machine.
- Installed Ubuntu Linux.
- Configured secure server access.
- Connected using EC2 Instance Connect.
- Verified server status and connectivity.

## 4. SSH Key-Based Authentication
- Created and downloaded an SSH key pair.
- Copied the private key into WSL.
- Set secure permissions using chmod 400.
- Successfully connected without password authentication.

## 5. Nginx Installation
- Updated Ubuntu packages.
- Installed Nginx.
- Verified Nginx service status.
- Configured HTTP access through AWS Security Group.

## 6. Website Deployment
- Created a custom HTML webpage.
- Deployed it to /var/www/html/index.html.
- Reloaded Nginx.
- Accessed the website using EC2 public IP.

## 7. Port Verification
Used the command: sudo ss -tulnp

Verified:
- Port 22 - SSH
- Port 80 - HTTP / Nginx
- Port 53 - Local DNS resolver

## 8. Firewall
- Checked Ubuntu UFW status.
- UFW was inactive during testing.
- Configured AWS Security Group inbound rules.
- Restricted SSH access to the current public IP.

## Skills Learned
- Linux server administration
- AWS EC2
- SSH authentication
- Networking fundamentals
- Security Groups and firewall basics
- Nginx web server
- Static website deployment
- Troubleshooting

## Conclusion
Successfully configured an Ubuntu server on AWS EC2, established SSH key-based authentication, installed Nginx, and deployed a custom HTML website.
