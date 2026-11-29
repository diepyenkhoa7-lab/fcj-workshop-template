---
title: "Worklog"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

**This page** documents my complete **10-week** AWS internship worklog at **First Cloud AI Journey (FCAJ) - AWS Study Group**. The program focuses on combining cloud theory with hands-on labs and real-world project development, covering essential AWS services and modern DevOps practices.

The internship centers on building and deploying **Cloud-Native Web Applications** on AWS while applying best practices for security, scalability, automation, and cost optimization.

### Weekly Overview

**Week 1:** [AWS Fundamentals, IAM Security & VPC Networking](1.1-week1/)
- AWS platform overview, IAM security management, and cost control with AWS Budgets
- VPC networking, Public/Private Subnets, Security Groups, and basic Route Tables

**Week 2:** [Compute Services, Load Balancing & Monitoring](1.2-week2/)
- Provisioning, SSH access, and managing Amazon EC2 instances, EBS, and IAM Roles
- Deploying Elastic Load Balancing (ALB/NLB) with Auto Scaling Groups
- System monitoring, log inspection, and automated alerts with Amazon CloudWatch

**Week 3:** [Storage & Content Delivery Services](1.3-week3/)
- Amazon S3 object storage, storage classes, Versioning, and Lifecycle Policies
- Hosting static websites on S3 accelerated and secured by Amazon CloudFront (OAC)
- Domain management and DNS routing policies with Amazon Route 53

**Week 4:** [Managed Database Services on AWS](1.4-week4/)
- Deploying relational databases with Amazon RDS (PostgreSQL/MySQL) in Private Subnets
- Designing and operating NoSQL data on Amazon DynamoDB
- Backup/restore strategies (Snapshots) and query caching with Amazon ElastiCache

**Week 5:** [Serverless Architecture & Asynchronous Processing](1.5-week5/)
- Building event-driven functions with AWS Lambda integrated with S3 Triggers
- Developing a complete Serverless REST API using API Gateway, Lambda, and DynamoDB
- System decoupling with Amazon SQS, SNS, and EventBridge

**Week 6:** [Containerization with Docker & Amazon ECS](1.6-week6/)
- Writing optimized Dockerfiles and testing applications locally with Docker Compose
- Managing and pushing Docker Images to Amazon ECR
- Deploying containers to Amazon ECS Fargate and exploring Amazon EKS overview

**Week 7:** [Infrastructure as Code (IaC)](1.7-week7/)
- Understanding IaC principles and AWS CloudFormation (YAML) template structure
- Automating network (VPC, Subnet) and EC2 provisioning via CloudFormation Stacks
- Managing updates with Change Sets and comparing with AWS CDK and Terraform

**Week 8:** [CI/CD Pipelines & Automated Deployment](1.8-week8/)
- Building CI/CD pipelines with AWS CodeBuild, CodeDeploy, and CodePipeline
- Troubleshooting real-world EC2 deployments (Security Groups, SSH, DB environment variables)
- Automating Hugo static site builds and deployments to GitHub Pages via GitHub Actions

**Week 9:** [Cloud Security & AWS Well-Architected Framework](1.9-week9/)
- Mastering the Shared Responsibility Model, encryption with KMS, and Secrets Manager
- Protecting applications with WAF/Shield and auditing account activity via AWS CloudTrail
- Applying the 6 pillars of the AWS Well-Architected Framework and cost optimization

**Week 10:** [Project Finalization & Report Publication](1.10-week10/)
- Reviewing overall architecture and finalizing AWS architecture diagrams (Draw.io)
- Conducting end-to-end integration testing, performance checks, and AWS resource cleanup
- Compiling the bilingual 10-week Worklog report and publishing it to GitHub Pages