---
title: "Nhật ký công việc"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

**Trang này** ghi lại toàn bộ nhật ký công việc trong **10 tuần** thực tập AWS tại **First Cloud AI Journey (FCAJ) - AWS Study Group**. Chương trình thực tập tập trung kết hợp học tập lý thuyết với thực hành các bài lab và phát triển dự án thực tế, bao quát các dịch vụ AWS thiết yếu cùng các phương pháp DevOps hiện đại.

Quá trình thực tập hướng đến việc xây dựng và triển khai **Ứng dụng Web Cloud-Native** trên nền tảng AWS, áp dụng các best practices về bảo mật, khả năng mở rộng, tự động hóa và tối ưu hóa chi phí.

### Tổng quan các tuần

**Tuần 1:** [Nền tảng AWS, Bảo mật IAM & Mạng VPC](1.1-week1/)
- Tổng quan nền tảng AWS, phân quyền bảo mật IAM và quản lý chi phí với AWS Budgets
- Thiết lập mạng VPC, Public/Private Subnets, Security Groups và Route Tables cơ bản

**Tuần 2:** [Dịch vụ Compute, Cân bằng tải & Giám sát](1.2-week2/)
- Khởi tạo, kết nối SSH và quản trị Amazon EC2 instances, EBS và IAM Roles
- Triển khai Elastic Load Balancing (ALB/NLB) kết hợp Auto Scaling Groups
- Giám sát hệ thống, đọc log và cấu hình cảnh báo tự động với Amazon CloudWatch

**Tuần 3:** [Dịch vụ Lưu trữ & Phân phối Nội dung](1.3-week3/)
- Lưu trữ đối tượng Amazon S3, các lớp lưu trữ, Versioning và Lifecycle Policies
- Triển khai website tĩnh trên S3 kết hợp tăng tốc và bảo mật qua Amazon CloudFront (OAC)
- Tìm hiểu quản lý tên miền và chính sách định tuyến với Amazon Route 53

**Tuần 4:** [Cơ sở dữ liệu Quản lý trên AWS](1.4-week4/)
- Triển khai cơ sở dữ liệu quan hệ Amazon RDS (PostgreSQL/MySQL) trong Private Subnet
- Thiết kế và thao tác dữ liệu NoSQL trên Amazon DynamoDB
- Tìm hiểu chiến lược sao lưu, phục hồi (Snapshot) và tăng tốc truy vấn với Amazon ElastiCache

**Tuần 5:** [Kiến trúc Serverless & Xử lý Bất đồng bộ](1.5-week5/)
- Xây dựng hàm xử lý sự kiện với AWS Lambda tích hợp S3 Trigger
- Phát triển REST API Serverless hoàn chỉnh kết hợp API Gateway, Lambda và DynamoDB
- Tách rời hệ thống (Decoupling) với hàng đợi Amazon SQS, SNS và EventBridge

**Tuần 6:** [Container hóa với Docker & Amazon ECS](1.6-week6/)
- Viết Dockerfile tối ưu, đóng gói ứng dụng và kiểm thử cục bộ bằng Docker Compose
- Quản lý và đẩy Docker Image lên kho lưu trữ Amazon ECR
- Triển khai container lên Amazon ECS Fargate và tìm hiểu tổng quan Amazon EKS

**Tuần 7:** [Hạ tầng dưới dạng mã (Infrastructure as Code)](1.7-week7/)
- Tìm hiểu tư duy IaC và cấu trúc template của AWS CloudFormation (YAML)
- Tự động khởi tạo hạ tầng mạng (VPC, Subnet) và máy chủ EC2 bằng CloudFormation Stack
- Quản lý thay đổi với Change Sets và so sánh với AWS CDK, Terraform

**Tuần 8:** [Quy trình CI/CD & Triển khai Tự động](1.8-week8/)
- Xây dựng pipeline CI/CD với AWS CodeBuild, CodeDeploy và CodePipeline
- Xử lý sự cố triển khai thực tế trên EC2 (Security Group, SSH, biến môi trường DB)
- Tự động hóa build và triển khai trang tài liệu Hugo lên GitHub Pages bằng GitHub Actions

**Tuần 9:** [Bảo mật Đám mây & AWS Well-Architected](1.9-week9/)
- Nắm vững Shared Responsibility Model, mã hóa dữ liệu với KMS và quản lý bí mật với Secrets Manager
- Bảo vệ ứng dụng với WAF/Shield và kiểm toán lịch sử thao tác qua AWS CloudTrail
- Áp dụng 6 trụ cột của AWS Well-Architected Framework và rà soát tối ưu chi phí

**Tuần 10:** [Hoàn thiện Dự án & Xuất bản Báo cáo](1.10-week10/)
- Rà soát kiến trúc tổng thể, hoàn thiện sơ đồ hệ thống chuẩn icon AWS (Draw.io)
- Kiểm thử tích hợp toàn diện, đo lường hiệu năng và dọn dẹp tài nguyên AWS
- Tổng hợp báo cáo thực tập song ngữ (Worklog 10 tuần) và xuất bản lên GitHub Pages