---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Containerize applications effectively using Docker (Dockerfile, Docker Compose).
- Store Docker Images in Amazon ECR and deploy containers to Amazon ECS (Fargate).
- Understand container orchestration fundamentals with Amazon EKS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review Docker fundamentals: <br>&emsp; + Image, Container, Volume, Network <br>&emsp; + Write optimized Dockerfiles (Multi-stage build) | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Practice:** Package Frontend/Backend web apps into Docker Images and test locally with Docker Compose | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon Elastic Container Registry (ECR) <br> - **Practice:** Create an ECR Repository, authenticate via AWS CLI, and push Docker Images to ECR | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Amazon ECS (Cluster, Task Definition, Service, EC2 vs Fargate) <br> - **Practice:** Deploy a containerized app from ECR to ECS Fargate behind an Application Load Balancer | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Explore Kubernetes and Amazon EKS overview <br> - Troubleshoot common Docker Desktop daemon issues and inspect container logs in CloudWatch | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 6 Achievements:

- Wrote clean Dockerfiles and ran containerized applications reliably in a local Docker environment.
- Successfully pushed Docker Images to Amazon ECR using AWS CLI authentication.
- Deployed containerized workloads to Amazon ECS Fargate without managing underlying EC2 servers.
- Understood when to choose ECS Fargate versus Amazon EKS.