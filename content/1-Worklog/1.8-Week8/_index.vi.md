---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Hiểu quy trình tích hợp và triển khai liên tục (CI/CD) theo chuẩn DevOps.
- Thực hành xây dựng đường ống tự động hóa với AWS CodeBuild, CodeDeploy, CodePipeline và GitHub Actions.
- Triển khai ứng dụng thực tế lên EC2 và xử lý các lỗi cấu hình môi trường.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu quy trình CI/CD và bộ công cụ AWS Developer Tools: <br>&emsp; + CodeBuild (buildspec.yml) <br>&emsp; + CodeDeploy (appspec.yml) <br>&emsp; + CodePipeline | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** Clone dự án mẫu lên EC2, cấu hình biến môi trường kết nối Database và mở các cổng Security Group (22, 80, 443, 5000) | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - **Thực hành:** Xử lý sự cố kết nối SSH timeout, phân quyền thực thi script trên Linux và kiểm thử ứng dụng chạy trên EC2 | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - **Thực hành:** Thiết lập AWS CodePipeline kết nối trực tiếp với GitHub Repository để tự động build và deploy khi có commit mới | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu GitHub Actions và cách tự động build/deploy trang tài liệu tĩnh (Hugo) lên GitHub Pages | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 8:

- Nắm vững quy trình CI/CD từ khâu đẩy mã nguồn lên GitHub đến lúc build và triển khai tự động.
- Xử lý thành công các lỗi thực tế khi triển khai ứng dụng trên EC2 (cấu hình Security Group, biến môi trường DB, quyền thực thi script).
- Thiết lập được pipeline tự động hóa với AWS CodePipeline và GitHub Actions.
- Tiết kiệm thời gian triển khai và giảm thiểu rủi ro sai sót khi cập nhật phiên bản mới.