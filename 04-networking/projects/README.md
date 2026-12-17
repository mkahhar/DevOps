
# Networking Project – Deploying NGINX on AWS EC2 with Custom DNS

## Project Overview

As part of the CoderCo DevOps Academy Networking module, I deployed an NGINX web server on an AWS EC2 instance and made it accessible through a custom domain configured using Cloudflare DNS.

This project allowed me to apply the networking concepts covered throughout the module in a real-world cloud environment, bringing together IP addressing, DNS resolution, ports, protocols, security groups and remote server administration.

## Table of Contents

- [Project Objectives](#project-objectives)
- [Technologies Used](#technologies-used)
- [Project Architecture](#project-architecture)
- [1. Domain Registration](#1-domain-registration)
- [2. AWS EC2 Instance](#2-aws-ec2-instance)
- [3. Security Group Configuration](#3-security-group-configuration)
- [4. Connecting to EC2 via SSH](#4-connecting-to-ec2-via-ssh)
- [5. Installing and Verifying NGINX](#5-installing-and-verifying-nginx)
- [6. Testing Public IP Access](#6-testing-public-ip-access)
- [7. Cloudflare DNS Configuration](#7-cloudflare-dns-configuration)
- [8. DNS Resolution Verification](#8-dns-resolution-verification)
- [9. Testing Domain Access](#9-testing-domain-access)
- [Resource Cleanup](#resource-cleanup)
- [What I Learned](#what-i-learned)

## Project Objectives

- Register a custom domain using Cloudflare.
- Deploy an Ubuntu EC2 instance on AWS.
- Configure security group inbound rules for SSH and HTTP.
- Establish a remote connection using SSH.
- Install and verify an NGINX web server.
- Configure a DNS A record pointing to the EC2 public IPv4 address.
- Verify DNS resolution using networking commands.
- Successfully access the web server through a custom subdomain.

## Technologies Used

- **AWS EC2** – Cloud infrastructure and virtual server hosting.
- **Ubuntu Linux** – Server operating system.
- **NGINX** – Web server.
- **Cloudflare** – Domain registration and DNS management.
- **SSH** – Secure remote server administration.

## Project Architecture

```mermaid
flowchart LR
    A[Web Browser] -->|DNS Query| B[DNS Resolver]
    B -->|DNS Lookup| C[Cloudflare DNS]
    C -->|A Record| B
    B -->|Public IPv4 Address| A
    A -->|HTTP - TCP Port 80| D[AWS Security Group]
    D --> E[EC2 Instance]
    E --> F[NGINX Web Server]
```

Cloudflare provides DNS resolution for the subdomain. Once the public IP address is resolved, the browser connects directly to the EC2 instance over HTTP, as the DNS record is configured in DNS-only mode.

## 1. Domain Registration

I registered the domain `muhammadk.co.uk` using Cloudflare.

Rather than using the root domain for the web server, I chose to configure a dedicated subdomain:

`nginx.muhammadk.co.uk`

This allows the root domain to remain available for future projects while providing a separate address for the NGINX deployment.

### Evidence

![Successful domain registration](screenshots/01-domain-registration.png)

## 2. AWS EC2 Instance

I used an Ubuntu EC2 instance to host the NGINX web server.

### Instance Configuration

- **Instance name:** ubuntu-20
- **Instance type:** t3.micro
- **Operating system:** Ubuntu Linux
- **AWS region:** eu-north-1 (Stockholm)
- **Public IPv4 address:** 56.228.25.98
- **Private IPv4 address:** 172.31.43.132

The public IPv4 address allowed external devices to communicate with the server, while the private IPv4 address was used for communication within the AWS network.

### Evidence

![Running AWS EC2 instance](screenshots/02-ec2-instance-running.png)

## 3. Security Group Configuration

I configured the EC2 security group to control incoming network traffic.

The original security group allowed SSH access from any IPv4 address. I restricted SSH access to my own public IP address and added a new inbound rule for HTTP traffic.

### Inbound Rules

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| SSH | TCP | 22 | My public IP (/32) |
| HTTP | TCP | 80 | 0.0.0.0/0 |

- Port 22 allows secure remote administration through SSH.
- Port 80 allows external users to access the NGINX web server over HTTP.
- A `/32` CIDR prefix restricts SSH access to a single IPv4 address.
- `0.0.0.0/0` allows HTTP connections from any IPv4 address.

This configuration allows public access to the web server while restricting administrative access.

### Evidence

![EC2 security group inbound rules](screenshots/03-security-group-configuration.png)

## 4. Connecting to EC2 via SSH

I connected to the EC2 instance from my local Ubuntu terminal using SSH and a private key.

### Commands Used

```bash
ssh -i "ubuntu-20.pem" ubuntu@ec2-56-228-25-98.eu-north-1.compute.amazonaws.com
```

The `-i` option specifies the private key used for authentication.

After connecting, I verified that I was working on the remote server using:

```bash
whoami
hostname
hostname -I
```

- `whoami` – Displays the current user.
- `hostname` – Displays the server hostname.
- `hostname -I` – Displays the server's assigned IP addresses.

These commands confirmed that I was connected to the EC2 instance rather than working on my local machine.

### Evidence

![Successful SSH connection to EC2](screenshots/04-ssh-connection.png)

## 5. Installing and Verifying NGINX

I installed NGINX on the Ubuntu EC2 instance to serve web content over HTTP.

### Installation Commands

```bash
sudo apt update
sudo apt install nginx -y
```

NGINX was then tested locally on the EC2 instance before testing external connectivity.

### Verification Commands

```bash
curl -I http://localhost
```

The `-I` option requests HTTP response headers.

The server returned:

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
```

The `200 OK` response confirmed that NGINX was successfully responding to HTTP requests.

I also checked the listening network sockets:

```bash
sudo ss -tulnp | grep nginx
```

- `-t` – Displays TCP sockets.
- `-u` – Displays UDP sockets.
- `-l` – Displays listening sockets.
- `-n` – Displays numerical addresses and port numbers.
- `-p` – Displays associated processes.
- `grep nginx` – Filters the output to show NGINX.

The output confirmed that NGINX was listening on TCP port 80.

### Evidence

![NGINX HTTP response and listening ports](screenshots/05-nginx-verification.png)

## 6. Testing Public IP Access

After confirming that NGINX was working locally, I tested external connectivity by entering the EC2 public IPv4 address into my browser.

```text
http://56.228.25.98
```

The default NGINX welcome page loaded successfully.

This confirmed that:

- NGINX was running correctly.
- The EC2 instance was accessible over the internet.
- The security group permitted inbound HTTP traffic on port 80.

Testing the public IP address before configuring DNS allowed me to verify that the web server and network configuration were working independently of DNS.

### Evidence

![NGINX accessible through the EC2 public IP address](screenshots/06-nginx-public-ip.png)

## 7. Cloudflare DNS Configuration

I created a DNS A record in Cloudflare to map my chosen subdomain to the EC2 public IPv4 address.

### DNS Record Configuration

| Setting | Value |
|---------|-------|
| Record type | A |
| Name | nginx |
| Fully qualified domain name | nginx.muhammadk.co.uk |
| IPv4 address | 56.228.25.98 |
| Proxy status | DNS only |
| TTL | Auto |

An A record maps a domain or subdomain to an IPv4 address.

I selected DNS-only mode so that Cloudflare would provide DNS resolution without proxying HTTP traffic. This allowed the browser to communicate directly with the EC2 instance.

### Evidence

![Cloudflare DNS A record configuration](screenshots/07-cloudflare-dns-record.png)

## 8. DNS Resolution Verification

Before accessing the website through the subdomain, I verified DNS resolution from my local Ubuntu terminal.

### Commands Used

```bash
dig nginx.muhammadk.co.uk
```

This displayed detailed DNS information, including the record type, resolved IP address, TTL and query status.

```bash
dig +short nginx.muhammadk.co.uk
```

This returned the resolved IPv4 address without the additional DNS information.

```bash
nslookup nginx.muhammadk.co.uk
```

This provided another method of verifying the DNS resolution.

### Results

- **Query status:** NOERROR
- **Record type:** A
- **Resolved IPv4 address:** 56.228.25.98
- **TTL:** 300 seconds

All three commands confirmed that the subdomain resolved to the correct EC2 public IPv4 address.

### Evidence

![DNS resolution verified using dig and nslookup](screenshots/08-dns-resolution-verification.png)

## 9. Testing Domain Access

For the final test, I accessed the NGINX web server through my configured subdomain:

```text
http://nginx.muhammadk.co.uk
```

The default NGINX welcome page loaded successfully, confirming that the complete configuration was working.

The browser displayed a "Not secure" warning because the deployment used HTTP rather than HTTPS. TLS certificates and HTTPS configuration were outside the scope of this assignment.

### Evidence

![Successful NGINX deployment using a custom subdomain](screenshots/09-nginx-domain-access.png)

## Resource Cleanup

After successfully completing and verifying the deployment, I:

- Stopped the EC2 instance to avoid unnecessary compute usage and potential charges.
- Removed the DNS A record from Cloudflare to prevent the subdomain from pointing to a released public IP address.
- Retained the registered domain and EC2 instance for future learning and practical exercises.

Stopping the instance released its automatically assigned public IPv4 address. A new public IP address will typically be assigned when the instance is restarted.

The DNS record would therefore need to be recreated using the new public IP address for a future deployment.

**Note:** This was a temporary learning environment. The web server is no longer publicly accessible following resource cleanup.


## What I Learned

This project helped me understand how the networking concepts covered throughout the module work together in a practical cloud environment.

One of the most useful aspects was testing the deployment in stages. I first verified that NGINX was working locally on the EC2 instance, then tested access through its public IP address, verified DNS resolution and finally accessed the server through my custom subdomain.

This approach helped me understand how to isolate different parts of a network when troubleshooting, rather than attempting to diagnose the entire configuration at once.

I also gained a better understanding of the importance of security groups, restricting administrative access and managing cloud resources responsibly.

---

