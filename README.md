# Linux Terminal Labs - DevOps Project

![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazon-aws)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-black?logo=linux)
![Git](https://img.shields.io/badge/Git-Version%20Control-red?logo=git)
![SSH](https://img.shields.io/badge/SSH-Secure%20Connection-green)

## 📌 Overview

This project was developed inside an AWS EC2 Ubuntu instance and versioned remotely using SSH authentication with GitHub.

It demonstrates real-world DevOps practices including:

- Secure SSH configuration
- Git remote version control
- Linux command-line operations
- Cloud-based development workflow

---

## 🏗️ Environment

- AWS EC2 (Ubuntu Server)
- SSH authentication via ED25519 key
- Git configured manually inside cloud instance
- Remote repository hosted on GitHub

---

## 🔐 SSH Configuration

SSH key generated inside EC2:

```bash
ssh-keygen -t ed25519
Public key added to GitHub account.

Connection successfully tested:
ssh -T git@github.com

## 📂 Project Structure
linux-terminal-labs-devops/
│
├── docs/
│   └── comandos.md
│
└── scripts/
    └── backup.sh

## 🚀 Git Workflow

Repository initialized inside EC2:
git init
git add .
git commit -m "Initial commit from EC2 via SSH"
git push -u origin master

## 🧠 Skills Demonstrated

•	Linux fundamentals
•	Cloud environment management
•	SSH secure authentication
•	Git remote repository integration
•	Command-line workflow

## 🎯 Next Steps
•	Implement automation scripts
•	Install and configure Docker
•	Infrastructure as Code with Terraform
•	CI/CD pipeline integration
•	Monitoring and logging setup


# 👩‍💻 Author

Rayane Santana
DevOps & Cloud Enthusiast
AWS | Linux | Git | Infrastructure | Automation
