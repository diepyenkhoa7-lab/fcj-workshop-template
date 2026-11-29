---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Master Amazon EC2 virtual servers and related components (AMI, EBS, Key Pair, Elastic IP).
- Understand and implement Load Balancing and Auto Scaling.
- Monitor system performance and configure alerts using Amazon CloudWatch.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon EC2 fundamentals: <br>&emsp; + Instance Types & Pricing Models <br>&emsp; + AMI & EBS Volume <br>&emsp; + Key Pair & Elastic IP | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Practice:** <br>&emsp; + Launch an EC2 Instance (Amazon Linux / Ubuntu) <br>&emsp; + Connect via SSH using Terminal / MobaXTerm <br>&emsp; + Attach an additional EBS Volume and assign an IAM Role to EC2 | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Elastic Load Balancing (ALB, NLB) <br> - Learn Target Groups and Health Checks <br> - **Practice:** Configure an Application Load Balancer to distribute traffic across multiple EC2 instances | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Auto Scaling Groups (ASG) and Launch Templates <br> - **Practice:** Combine ALB + ASG to automatically scale EC2 instances based on CPU utilization | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Amazon CloudWatch (Metrics, Logs, Alarms) <br> - **Practice:** Create a CloudWatch Alarm to send email notifications when CPU exceeds 70% | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 2 Achievements:

- Successfully launched EC2 instances, connected via SSH, attached EBS volumes, and assigned IAM Roles.
- Deployed a High Availability architecture combining Application Load Balancer and Auto Scaling Group.
- Monitored system metrics, inspected logs, and configured automated alerts on Amazon CloudWatch.
- Practiced proper resource cleanup (terminating EC2/ALB) after labs to avoid unexpected charges.