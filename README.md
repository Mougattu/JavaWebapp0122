Deploying Tomcat Web App on AWS EC2

This project demonstrates how to deploy a simple Tomcat web application on AWS using an EC2 instance.

---

## Steps to Deploy Tomcat App on AWS EC2

### Step 1: Launch an AWS EC2 instance
- Go to AWS Management Console → **EC2 Dashboard**
- Click **Launch Instance**
- Choose **Amazon Linux AMI**  
- Instance type: `t3.micro` (Free tier eligible)  
- Configure instance details:  
  - Instance name: `Ec2user-mum-01`
  - Assign public IP
- Storage: Default
- Security group rules:
  - Allow SSH (22) from your IP
  - Allow HTTP (80) from anywhere
  - Allow Tomcat default port (8080) from anywhere (optional, for testing)
- Review and launch
- Download the key pair (`.pem` or `.ppk`)

---

### Step 2: Connect to EC2 instance
```bash
ssh -i your-key.pem ec2-user@your-ec2-public-ip
