---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Buổi Talkshow về AI Agent”

### Thông Tin Sự Kiện

- **Thời gian:** 26 tháng 09 năm 2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Giới thiệu tổng quan về xu hướng **AI Agent** và sự chuyển dịch từ Chatbot truyền thống sang hệ thống AI có khả năng tự hành.
- Chia sẻ kiến trúc thiết kế, cách tích hợp công cụ (Tools/Function Calling) và bộ nhớ (Memory) cho AI Agent.
- Hướng dẫn cách ứng dụng các dịch vụ AWS (như Amazon Bedrock) để xây dựng và triển khai AI Agent vào bài toán thực tế.
- Tạo không gian giao lưu, kết nối giữa các bạn thực tập sinh FCAJ với các anh chị mentor và chuyên gia trong ngành.

### Nội Dung Nổi Bật

#### Từ Chatbot truyền thống đến AI Agent

- **Chatbot truyền thống:** Chỉ phản hồi dựa trên prompt tĩnh, không tự lập kế hoạch hay tương tác trực tiếp với hệ thống bên ngoài.
- **AI Agent:** Có khả năng suy luận (Reasoning), tự chia nhỏ mục tiêu thành từng bước, gọi API/công cụ bên ngoài để thực thi tác vụ và tự đánh giá kết quả.

#### Kiến Trúc Cốt Lõi Của Một AI Agent

Một AI Agent hoàn chỉnh vận hành dựa trên 4 thành phần chính:

- **LLM Core (Bộ não):** Đóng vai trò suy luận, lập kế hoạch và ra quyết định.
- **Planning (Lập kế hoạch):** Chia nhỏ yêu cầu phức tạp thành chuỗi hành động cụ thể (Chain-of-Thought, ReAct).
- **Memory (Bộ nhớ):** Lưu trữ ngữ cảnh hội thoại ngắn hạn và tri thức dài hạn (kết hợp Vector Database / RAG).
- **Tools (Công cụ):** Khả năng gọi API, truy vấn cơ sở dữ liệu hoặc thực thi mã nguồn để hoàn thành công việc.

#### Triển Khai AI Agent Trên Nền Tảng AWS

- **Amazon Bedrock & Agents for Amazon Bedrock:** Giúp xây dựng nhanh AI Agent kết nối trực tiếp với Knowledge Bases và AWS Lambda.
- **Kiểm soát và Bảo mật (Guardrails):** Thiết lập ranh giới an toàn, ngăn chặn ảo giác (Hallucination) và bảo vệ dữ liệu nhạy cảm.

### Những Gì Học Được

#### Tư Duy Thiết Kế Hệ Thống AI

- **Problem-first approach:** Không chạy theo công nghệ mà cần xác định rõ tác vụ nào thực sự cần AI Agent tự hành, tác vụ nào chỉ cần workflow cố định.
- **Human-in-the-loop:** Với các hành động nhạy cảm, luôn cần cơ chế xác nhận từ con người trước khi Agent thực thi.

#### Kiến Trúc Kỹ Thuật

- Hiểu rõ cơ chế hoạt động của **RAG (Retrieval-Augmented Generation)** kết hợp với **Function Calling**.
- Biết cách phân rã bài toán thành các Agent chuyên biệt (Multi-Agent System) để tăng độ chính xác và dễ bảo trì.

### Ứng Dụng Vào Công Việc

- **Tích hợp AI vào dự án thực tế:** Nghiên cứu ứng dụng AI gợi ý thông minh và tự động hóa quy trình chăm sóc người dùng trong các ứng dụng web.
- **Thử nghiệm Amazon Bedrock:** Tìm hiểu cách gọi API Foundation Models và kết nối với AWS Lambda trong các bài lab sắp tới.
- **Thiết kế Prompt & Guardrails:** Áp dụng kỹ thuật viết prompt có cấu trúc để kiểm soát đầu ra ổn định hơn.

### Trải Nghiệm Trong Event

Tham gia **“Buổi Talkshow về AI Agent”** tại văn phòng AWS (tầng 26 Bitexco) là một trải nghiệm vô cùng đáng nhớ, giúp mình mở rộng góc nhìn về cách trí tuệ nhân tạo đang thay đổi quy trình phát triển phần mềm hiện đại.

#### Học hỏi từ các diễn giả và mentor
- Các anh chị diễn giả chia sẻ kiến thức rất gần gũi, dễ hiểu và gắn liền với các ví dụ thực tế đang triển khai tại doanh nghiệp.
- Phần Q&A sôi nổi giúp giải đáp nhiều thắc mắc về giới hạn của AI Agent và cách tối ưu chi phí token khi vận hành.

#### Kết nối và giao lưu
- Có cơ hội làm quen với nhiều bạn thực tập sinh mới cùng đam mê Cloud & AI, cũng như được các anh chị dẫn dắt định hướng thêm về lộ trình nghề nghiệp.
- Không khí buổi talkshow rất năng động, cởi mở và nhận được những phần quà lưu niệm ý nghĩa từ chương trình.

#### Một số hình ảnh khi tham gia sự kiện
- *![alt text](image.png)*

> Tổng thể, buổi talkshow không chỉ mang lại kiến thức mới mẻ về AI Agent mà còn truyền thêm động lực để mình chủ động nghiên cứu và ứng dụng AI kết hợp với AWS vào các dự án thực tế.