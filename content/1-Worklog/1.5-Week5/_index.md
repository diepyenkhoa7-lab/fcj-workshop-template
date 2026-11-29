---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Grasp Serverless architecture principles on AWS.
- Build a serverless REST API using AWS Lambda, API Gateway, and DynamoDB.
- Understand system decoupling using Amazon SQS and SNS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Serverless architecture and AWS Lambda: <br>&emsp; + Event-driven architecture <br>&emsp; + Execution Role, Timeout, Memory <br>&emsp; + Cold Start | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Practice:** Write a Lambda function (Python/Node.js) triggered automatically when files are uploaded to an S3 Bucket | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon API Gateway (REST API vs HTTP API, CORS, Stages) <br> - **Practice:** Connect API Gateway with AWS Lambda and DynamoDB to build a complete CRUD API | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn messaging and notification services: <br>&emsp; + Amazon SQS (Standard & FIFO Queues) <br>&emsp; + Amazon SNS (Pub/Sub) <br>&emsp; + Amazon EventBridge | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - **Practice:** Build an asynchronous workflow where SQS triggers Lambda and sends notifications via SNS | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements:

- Understood the scalability and pay-per-execution cost benefits of the Serverless model.
- Successfully built a complete Serverless Backend combining API Gateway, AWS Lambda, and DynamoDB.
- Configured automated S3 event triggers and debugged Lambda execution logs in CloudWatch Logs.
- Learned how to apply SQS and SNS to decouple workloads and increase reliability in distributed systems.