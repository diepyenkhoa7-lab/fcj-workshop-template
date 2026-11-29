---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Phân biệt và sử dụng các dịch vụ cơ sở dữ liệu được quản lý trên AWS (RDS và DynamoDB).
- Biết cách kết nối ứng dụng trên EC2 với cơ sở dữ liệu nằm trong Private Subnet.
- Hiểu cơ chế sao lưu (Backup), phục hồi (Restore) và tăng tốc truy vấn (Caching).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon RDS (MySQL, PostgreSQL): <br>&emsp; + Multi-AZ Deployment <br>&emsp; + Read Replicas <br>&emsp; + Automated Backups & Snapshots | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** <br>&emsp; + Khởi tạo RDS PostgreSQL/MySQL trong Private Subnet <br>&emsp; + Cấu hình Security Group chỉ cho phép EC2 kết nối tới cổng DB | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Amazon DynamoDB (NoSQL): <br>&emsp; + Partition Key, Sort Key <br>&emsp; + Secondary Indexes (GSI, LSI) <br>&emsp; + On-Demand vs Provisioned Capacity | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - **Thực hành:** Tạo bảng DynamoDB, thêm/sửa/xóa dữ liệu (CRUD) và truy vấn bằng AWS CLI / SDK | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu Amazon ElastiCache (Redis/Memcached) và mô hình Caching <br> - **Thực hành:** Kết nối ứng dụng web trên EC2 với RDS và kiểm thử sao lưu Snapshot | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 4:

- Hiểu rõ sự khác biệt giữa cơ sở dữ liệu quan hệ (Amazon RDS) và phi quan hệ (Amazon DynamoDB) để chọn đúng giải pháp cho từng bài toán.
- Khởi tạo thành công RDS trong Private Subnet và kết nối an toàn từ máy chủ ứng dụng EC2 thông qua Security Group.
- Thực hiện thành thạo thao tác CRUD trên DynamoDB và hiểu cách thiết kế Partition Key hiệu quả.
- Nắm được vai trò của Multi-AZ, Read Replica và ElastiCache trong việc nâng cao hiệu năng và độ sẵn sàng dữ liệu.