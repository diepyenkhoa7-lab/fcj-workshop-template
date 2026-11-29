---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Nắm vững tư duy và kiến trúc Serverless trên AWS.
- Xây dựng REST API không cần quản lý máy chủ bằng AWS Lambda, API Gateway và DynamoDB.
- Hiểu cách tách rời (Decoupling) các thành phần hệ thống bằng SQS và SNS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc Serverless và AWS Lambda: <br>&emsp; + Event-driven architecture <br>&emsp; + Execution Role, Timeout, Memory <br>&emsp; + Cold Start | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** Viết hàm Lambda (Python/Node.js) xử lý sự kiện tự động khi có file tải lên S3 Bucket | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Amazon API Gateway (REST API vs HTTP API, CORS, Stages) <br> - **Thực hành:** Kết nối API Gateway với AWS Lambda và DynamoDB tạo bộ API CRUD hoàn chỉnh | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu dịch vụ hàng đợi và thông báo: <br>&emsp; + Amazon SQS (Standard & FIFO Queues) <br>&emsp; + Amazon SNS (Pub/Sub) <br>&emsp; + Amazon EventBridge | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - **Thực hành:** Xây dựng luồng xử lý bất đồng bộ với SQS kích hoạt Lambda và gửi thông báo qua SNS | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 5:

- Hiểu rõ ưu điểm của mô hình Serverless về khả năng tự động mở rộng và tối ưu chi phí theo lượt thực thi.
- Xây dựng thành công hệ thống Backend Serverless hoàn chỉnh kết hợp API Gateway + Lambda + DynamoDB.
- Biết cách cấu hình Trigger tự động từ S3 và kiểm tra log lỗi của hàm Lambda trên CloudWatch Logs.
- Hiểu cách áp dụng SQS và SNS để giảm tải và tăng độ tin cậy cho hệ thống phân tán.