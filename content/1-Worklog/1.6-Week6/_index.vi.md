---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Thành thạo đóng gói ứng dụng bằng Docker (Dockerfile, Docker Compose).
- Biết cách lưu trữ Docker Image trên Amazon ECR và triển khai container lên Amazon ECS (Fargate).
- Nắm được khái niệm cơ bản về điều phối container với Amazon EKS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn tập Docker: <br>&emsp; + Image, Container, Volume, Network <br>&emsp; + Viết Dockerfile tối ưu (Multi-stage build) | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** Đóng gói ứng dụng web Frontend/Backend thành Docker Image và chạy kiểm thử cục bộ bằng Docker Compose | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Amazon Elastic Container Registry (ECR) <br> - **Thực hành:** Tạo ECR Repository, đăng nhập qua AWS CLI và đẩy (push) Docker Image lên ECR | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Amazon ECS (Cluster, Task Definition, Service, EC2 vs Fargate) <br> - **Thực hành:** Triển khai ứng dụng từ ECR lên ECS Fargate kết hợp Application Load Balancer | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu tổng quan về Kubernetes và Amazon EKS <br> - Xử lý lỗi thường gặp khi chạy Docker Desktop và kiểm tra log container trên CloudWatch | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 6:

- Viết được Dockerfile chuẩn, đóng gói và chạy ứng dụng ổn định trên môi trường Docker cục bộ.
- Đẩy thành công Docker Image lên Amazon ECR thông qua xác thực AWS CLI.
- Triển khai thành công ứng dụng dạng container lên Amazon ECS Fargate mà không cần quản lý máy chủ EC2 bên dưới.
- Phân biệt được khi nào nên dùng ECS Fargate và khi nào cần đến Amazon EKS.