# AWS DevOps Pro – End-to-End CI/CD Project

## 1. Project Overview

AWS DevOps Pro is an end-to-end DevOps project designed to automate application development, testing, containerization, deployment, monitoring and infrastructure management using AWS and DevOps tools.

**Project Repository:** https://github.com/kiruthikaaws26/aws-devops-pro

## 2. Project Objectives

- Develop a sample Python Flask application.
- Manage source code using Git and GitHub.
- Automate build and deployment using Jenkins.
- Containerize the application using Docker.
- Deploy the application on AWS EKS.
- Provision AWS infrastructure using Terraform.
- Automate configuration using Ansible.
- Monitor applications using Prometheus and Grafana.
- Configure AWS CloudWatch and SNS alerts.
- Store logs and backups in Amazon S3.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Flask | Web framework |
| Git | Version control |
| GitHub | Source code repository |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| AWS ECR | Container image registry |
| AWS EKS | Kubernetes orchestration |
| Terraform | Infrastructure as Code |
| Ansible | Configuration management |
| Prometheus | Metrics monitoring |
| Grafana | Monitoring dashboards |
| CloudWatch | AWS monitoring and logs |
| SNS | Email notifications |
| S3 | Log storage |

## 4. Project Architecture

Planned workflow:

Developer → Git → GitHub → Jenkins → Docker → AWS ECR → AWS EKS → Load Balancer

Supporting services:

- Terraform for infrastructure provisioning.
- Ansible for configuration management.
- Kubernetes HPA for autoscaling.
- Prometheus and Grafana for monitoring.
- CloudWatch and SNS for alerts.
- S3 for log storage.

## 5. Development Environment

- Operating System: Windows
- Terminal: MobaXterm
- Project Directory: `/home/mobaxterm/aws-devops-pro`
- Python Version: 3.9.16
- Flask Version: 3.1.3

## 6. Application Development

Created a sample Flask application using `app.py`.

Application endpoints:

| Endpoint | Description |
|---|---|
| `/` | Welcome message |
| `/health` | Application health status |
| `/version` | Application version |

Run the application:

```bash
python app.py
```

Local URL:

`http://127.0.0.1:5000`

## 7. Dependencies

Created `requirements.txt`:

```text
Flask==3.1.3
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## 8. Git Configuration

Initialized Git repository:

```bash
git init
```

Created `.gitignore` to exclude unnecessary files.

Added project files:

```bash
git add .
```

Created initial commit:

```bash
git commit -m "Initial Flask application"
```

Changed branch to main:

```bash
git branch -M main
```

## 9. GitHub Integration

GitHub repository:

https://github.com/kiruthikaaws26/aws-devops-pro

Connected local repository:

```bash
git remote add origin https://github.com/kiruthikaaws26/aws-devops-pro.git
```

Pushed code to GitHub:

```bash
git push -u origin main
```

GitHub Personal Access Token (PAT) was used for HTTPS authentication.

Verified the repository contains:

- `app.py`
- `requirements.txt`
- `.gitignore`

## 10. Project Progress

| Phase | Activity | Status |
|---|---|---|
| 1 | Python environment setup | Completed |
| 2 | Flask application development | Completed |
| 3 | Local application testing | Completed |
| 4 | Git setup | Completed |
| 5 | GitHub integration | Completed |
| 6 | Docker setup | Pending |
| 7 | Jenkins CI/CD | Pending |
| 8 | AWS ECR and EKS deployment | Pending |
| 9 | Terraform infrastructure | Pending |
| 10 | Ansible automation | Pending |
| 11 | Monitoring and alerting | Pending |

## 11. Next Steps

1. Set up Docker.
2. Create Dockerfile.
3. Build and test Docker image.
4. Configure Jenkins pipeline.
5. Push image to AWS ECR.
6. Deploy application to AWS EKS.
7. Provision infrastructure using Terraform.
8. Configure Ansible.
9. Set up Prometheus and Grafana.
10. Configure CloudWatch, SNS and S3.

## 12. Important Notes

- AWS resources have not yet been provisioned.
- EKS and other AWS services may incur charges.
- AWS resources will be monitored and cleaned up after testing.

---

**Project Name:** AWS DevOps Pro  
**Current Milestone:** Flask + Git + GitHub completed  
**Next Milestone:** Docker Containerization
