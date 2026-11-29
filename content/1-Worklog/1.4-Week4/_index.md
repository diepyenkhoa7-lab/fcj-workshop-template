---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Differentiate and use AWS managed database services (RDS and DynamoDB).
- Connect applications on EC2 securely to databases hosted in a Private Subnet.
- Understand backup, restore, and query caching mechanisms.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon RDS (MySQL, PostgreSQL): <br>&emsp; + Multi-AZ Deployment <br>&emsp; + Read Replicas <br>&emsp; + Automated Backups & Snapshots | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Practice:** <br>&emsp; + Launch an RDS PostgreSQL/MySQL instance in a Private Subnet <br>&emsp; + Configure Security Groups to allow DB port access only from EC2 | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon DynamoDB (NoSQL): <br>&emsp; + Partition Key, Sort Key <br>&emsp; + Secondary Indexes (GSI, LSI) <br>&emsp; + On-Demand vs Provisioned Capacity | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - **Practice:** Create a DynamoDB table, perform CRUD operations, and query data via AWS CLI / SDK | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Amazon ElastiCache (Redis/Memcached) and caching strategies <br> - **Practice:** Connect a web app on EC2 to RDS and test Snapshot backup/restore | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 4 Achievements:

- Clearly distinguished between relational databases (Amazon RDS) and NoSQL databases (Amazon DynamoDB) for different use cases.
- Successfully deployed RDS in a Private Subnet and established secure connectivity from an EC2 application server via Security Groups.
- Performed CRUD operations on DynamoDB and understood effective Partition Key design.
- Understood the roles of Multi-AZ, Read Replicas, and ElastiCache in improving database performance and availability.