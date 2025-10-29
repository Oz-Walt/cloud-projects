# Week 1 — AWS EC2 NGINX Deployment

A minimal, production-style web server deployed on AWS using best practices:
- Secure IAM admin user (no daily root use)
- Security groups with least privilege (SSH from My IP, HTTP from anywhere)
- Ubuntu EC2 (t3.micro Free Tier)
- NGINX installed and serving a custom page

## Architecture

```mermaid
flowchart LR
  User((User)) -->|HTTP 80| SG[Security Group: HTTP 80 open]
  Admin((You)) -->|SSH 22 (My IP)| EC2[EC2: Ubuntu t3.micro]
  EC2 -->|Public IP| Internet[(Internet)]
