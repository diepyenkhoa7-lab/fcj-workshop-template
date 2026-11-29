---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Làm chủ dịch vụ máy chủ ảo Amazon EC2 và các thành phần liên quan (AMI, EBS, Key Pair, Elastic IP).
- Hiểu và triển khai khả năng chịu tải (Load Balancing) và tự động mở rộng (Auto Scaling).
- Giám sát hiệu năng hệ thống và thiết lập cảnh báo với Amazon CloudWatch.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon EC2 cơ bản: <br>&emsp; + Instance Types & Pricing Models <br>&emsp; + AMI & EBS Volume <br>&emsp; + Key Pair & Elastic IP | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** <br>&emsp; + Khởi tạo EC2 Instance (Amazon Linux / Ubuntu) <br>&emsp; + Kết nối SSH qua Terminal / MobaXTerm <br>&emsp; + Gắn thêm EBS Volume và cấu hình IAM Role cho EC2 | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Elastic Load Balancing (ALB, NLB) <br> - Tìm hiểu Target Groups và Health Checks <br> - **Thực hành:** Cấu hình Application Load Balancer phân phối tải cho nhiều EC2 | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Auto Scaling Groups (ASG) và Launch Templates <br> - **Thực hành:** Kết hợp ALB + ASG để tự động tăng/giảm số lượng EC2 theo tải CPU | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu Amazon CloudWatch (Metrics, Logs, Alarms) <br> - **Thực hành:** Tạo CloudWatch Alarm cảnh báo khi CPU vượt ngưỡng 70% gửi qua email | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 2:

- Khởi tạo, kết nối SSH, gắn ổ đĩa EBS và gán IAM Role thành công cho máy chủ EC2.
- Triển khai được kiến trúc High Availability gồm Application Load Balancer kết hợp Auto Scaling Group.
- Biết cách theo dõi thông số hệ thống, đọc log và cấu hình cảnh báo tự động trên Amazon CloudWatch.
- Thành thạo việc dọn dẹp (Terminate) tài nguyên EC2/ALB sau khi thực hành để tránh phát sinh chi phí.