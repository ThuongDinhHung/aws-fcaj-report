---
title: "Sự kiện 1"
date: "2026-06-27"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Báo cáo về “FCAJ Community Day - June 2026”

### Mục đích của sự kiện

- Chia sẻ kinh nghiệm thực tế về ứng dụng AI trong vận hành hạ tầng Cloud.
- Phân tích kiến trúc Single Agent vs Multi-Agent trong hệ thống doanh nghiệp.
- Giới thiệu giải pháp Voice AI và mô hình triển khai trên hạ tầng AWS.

### Danh Sách Diễn Giả

- **Steve Trần** – Founder, Cloud Thinker
- **Hiếu Nghị** – Renova Cloud / AWS Community
- **Anh Kiệt** – AWS Student Community Group / Rei AI
- **Anh Trung** – AWS Study Builder / CEO, Rei AI

### Nội Dung Nổi Bật

1. **Thực trạng vận hành Cloud Infrastructure & Microservices**
   - Tăng độ phức tạp (Complexity) và nợ công nghệ (Technical debt) khi scale hệ thống.
   - Chi phí vận hành, công cụ Observability và nhân sự cao.
   - Giải pháp Agentic AI: Hỗ trợ kỹ sư giải quyết incident, giảm bớt tác vụ thủ công nhưng giữ người điều khiển (Human-in-the-loop) ở môi trường Production.

2. **Nền tảng Cloud Agentic (Cloud Thinker)**
   - **Incident Investigation**: Đọc log và phân tích sự cố theo phút thay vì giờ..
   - **Code & Infra Review**: Tự động hóa khâu QC/Review trước khi deploy, khắc phục nghẽn trong chuỗi SDLC.
   - **FinOps**: Dùng AI chuyên biệt về AWS/Tài chính để tự động hóa tối ưu chi phí 100%..

3. **Kiến trúc Single Agent vs. Multi-Agent**
   - Single Agent: Phù hợp tác vụ đơn giản; dễ bị tràn Context Window đối với luồng công việc phức tạp.
   - Multi-Agent: Tối ưu chi phí và hiệu năng (dùng model nhỏ cho tác vụ đơn giản, model lớn cho Reasoning); Hỗ trợ phân quyền truy cập (RBAC - Role-Based Access Control) trên hạ tầng.

4. **Kiến trúc Voice AI & Thực thi trên AWS**
   - 2 Kiến trúc Voice AI chính: End-to-End và Pipeline 3 bước.
   - **Demo triển khai**: Trợ lý tư vấn sản phẩm sử dụng AWS Bedrock Agent Core kết hợp Bedrock Knowledge Base (RAG).

### Những Bài học Quan trọng

- **Tư duy Thiết kế & Vận hành**
  - AI tác động vào Production phải qua các lớp phê duyệt nghiêm ngặt để tránh lỗi mất dữ liệu/schema.
  - Phát triển Agent phải gắn liền với quy trình thực tế của doanh nghiệp thay vì dựng mô hình lý thuyết.

- **Kiến trúc Kỹ thuật**
  - Tận dụng Multi-Agent để kiểm soát Context Window, hạ latency và áp dụng RBAC.
  - Kết hợp RAG (Knowledge Base) với Bedrock Agent để giảm thiểu halluciantion cho Voice AI.

- **Chiến lược Dữ liệu & AI**
  - Tốc độ viết code tăng nhờ AI sẽ tạo điểm nghẽn tại khâu Quality Control (QC) nếu không tự động hóa khâu Review/Testing.

### Ứng dụng vào Công việc

  - **Áp dụng Multi-Agent**: Phân chia tác vụ rõ ràng giữa các Agent chuyên biệt để tối ưu token và chi phí.
  - **Tự động hóa CI/CD Review**: Triển khai AI Agent quét lỗi bảo mật và hạ tầng trước khi merge code.
  - **Thử nghiệm Voice RAG**: Triển khai Pipeline STT, Bedrock Agent, TTS cho các bài toán tra cứu dữ liệu doanh nghiệp.

  ### Trải nghiệm trong event

Em cảm thấy buổi workshop **“FCAJ Community Day - June 2026”** là một trải nghiệm rất bổ ích, không chỉ giúp em có những góc nhìn chuyên sâu về các quy trình làm việc chuyên nghiệp mà còn cung cấp nhiều thông tin bổ ích trong thực tiễn công việc.

#### Học hỏi từ các diễn giả có chuyên môn cao
- Lắng nghe những chia sẻ truyền cảm hứng về con đường sự nghiệp của anh Steve Trần và hành trình khởi nghiệp với Cloud Thinker.
- Định hướng thực tế về xu hướng tuyển dụng ngành CNTT trong thời đại AI.

#### Trải nghiệm kỹ thuật thực tế
- Hiểu rõ sự đánh đổi giữa kiến trúc Single Agent và Multi-Agent trong các bài toán thực tế.
- Nắm bắt được tư duy thiết kế các hệ thống AI vận hành an toàn trên môi trường Production.

#### Ứng dụng công cụ hiện đại
- Tiếp cận giải pháp Agentic AI Platform chuyên biệt cho Cloud (Incident Management, FinOps, Pen-testing).
- Tìm hiểu các công cụ xây dựng Voice AI tiên tiến trên hạ tầng AWS (AWS Bedrock, Knowledge Base).

#### Kết nối và trao đổi
- Mở rộng cơ hội giao lưu, kết nối với các diễn giả và cộng đồng sinh viên/kỹ sư công nghệ, đặc biệt qua trang LinkedIn.

#### Bài học rút ra
- Cần bắt tay vào làm ngay lập tức, quan trọng hơn việc dành quá nhiều thời gian chỉ để suy nghĩ ý tưởng.
- Học cách kết hợp công cụ AI vào công việc hàng ngày để nâng cao hiệu suất thay vì lo sợ bị thay thế.

#### Hình ảnh Sự kiện

<img src="/images/4-EventParticipated/event_1.png" alt="Event 1" width="600"/>