---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Hiểu khái niệm Hạ tầng dưới dạng mã (Infrastructure as Code - IaC) và lợi ích trong thực tế.
- Biết cách viết template AWS CloudFormation (YAML) để tự động khởi tạo hạ tầng.
- Làm quen với AWS CDK / Terraform để quản lý tài nguyên nhất quán.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu khái niệm Infrastructure as Code (IaC) <br> - Tìm hiểu cấu trúc AWS CloudFormation Template (Parameters, Resources, Outputs, Mappings) | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** Viết file YAML CloudFormation để tự động tạo VPC, Public Subnet và Internet Gateway | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - **Thực hành:** Mở rộng template CloudFormation để triển khai thêm Security Group và máy chủ EC2 tự động cài web server (User Data) | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Change Sets, Drift Detection và cách xóa sạch Stack trên CloudFormation | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu tổng quan về AWS CDK và Terraform (so sánh ưu/nhược điểm với CloudFormation) | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 7:

- Nắm vững tư duy IaC, giúp tái tạo hạ tầng nhanh chóng, đồng nhất và hạn chế lỗi thao tác thủ công.
- Tự viết và triển khai thành công CloudFormation Stack tạo đồng thời VPC, Subnet, Security Group và EC2.
- Biết cách kiểm tra thay đổi trước khi áp dụng bằng Change Sets và dọn dẹp toàn bộ tài nguyên chỉ với một thao tác Delete Stack.
- Hiểu sự khác biệt giữa CloudFormation, AWS CDK và Terraform.