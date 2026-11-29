---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Hiểu rõ dịch vụ lưu trữ đối tượng Amazon S3, các lớp lưu trữ (Storage Classes) và cơ chế bảo mật.
- Triển khai website tĩnh trên S3 kết hợp phân phối nội dung toàn cầu qua Amazon CloudFront.
- Tìm hiểu dịch vụ quản lý tên miền Amazon Route 53.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon S3: <br>&emsp; + Bucket, Object, Key <br>&emsp; + Storage Classes (Standard, IA, Glacier) <br>&emsp; + Versioning & Lifecycle Rules | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu bảo mật S3: Bucket Policies, Block Public Access, Encryption (SSE-S3, SSE-KMS) <br> - **Thực hành:** Tạo S3 Bucket, bật Versioning và viết Bucket Policy giới hạn quyền truy cập | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu S3 Static Website Hosting <br> - **Thực hành:** Triển khai một trang web tĩnh (HTML/CSS/JS) lên Amazon S3 và cấu hình quyền truy cập | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Amazon CloudFront (CDN, Edge Locations, Origin Access Control - OAC) <br> - **Thực hành:** Tích hợp CloudFront với S3 để tăng tốc tải trang và bảo vệ Bucket không cần mở Public | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu Amazon Route 53 (Hosted Zones, Record Types, Routing Policies) <br> - Ôn tập và hệ thống hóa kiến thức lưu trữ & phân phối nội dung | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 3:

- Nắm vững cách lựa chọn S3 Storage Class phù hợp để tối ưu chi phí lưu trữ và thiết lập Lifecycle Rules tự động.
- Biết cách bảo mật dữ liệu trên S3 bằng Bucket Policy và Origin Access Control (OAC).
- Triển khai thành công website tĩnh trên S3 kết hợp CloudFront giúp tăng tốc độ truy cập và hỗ trợ HTTPS.
- Hiểu cách hoạt động của DNS và các chính sách định tuyến trên Amazon Route 53.