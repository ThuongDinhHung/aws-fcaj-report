---
title: "Sự kiện 4"
date: "2026-07-25"
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Báo cáo về “First Cloud AI Journey Meetup: Sự nghiệp, DevOps và Văn hóa MNC”

### Mục đích của sự kiện

- Tổng kết và chia sẻ kết quả, sản phẩm nổi bật từ cuộc thi Hackathon thuộc chuỗi sự kiện Agentic AI Buildweek.
- Cập nhật định hướng công nghệ, tư duy phát triển Agentic AI và hạ tầng AWS từ các chuyên gia hàng đầu.
- Kết nối cộng đồng builder, tạo không gian học hỏi, trao đổi kinh nghiệm thực thi bài toán thực tế và tối ưu hóa hệ thống AI.

### Danh Sách Diễn Giả

- **Joseph Marazota** – Head of Technology, AWS Asia.
- **Nguyễn Gia Hưng** – Kỹ sư DevOps tại Endava Việt Nam.
- **Hackathon Prize Winners** – Các đội thi xuất sắc từ Agentic AI Build Week

### Nội Dung Nổi Bật

1. **Phát biểu mở màn của Mr. Joseph**
   - Tốc độ phát hành phần mềm ngày càng tăng với Agentic AI, tính năng có thể được cập nhật liên tục.
   - Thế hệ trẻ và các builder hiện tại cần phá bỏ các giới hạn công nghệ.
   - Dù tự động hóa hay AI phát triển đến đâu, con người vẫn là yếu tố quan trọng nhất để điều hướng và đưa ra quyết định cuối cùng.


2. **Giải Nhất: KFC Force Agent**
   - **Bài toán**: Giải quyết hạn chế của AI đơn thuần (dễ bị lặp, hallucination) và trải nghiệm đặt hàng phức tạp khi phải tải app, xem menu rườm rà.
   - **Giải pháp**: Cho phép đặt hàng đa kênh (Zalo, WhatsApp) tích hợp Agent Core có bộ nhớ (Memory). Tự động cào dữ liệu menu bằng Tiny Fish, thay thế các lớp Lambda truyền thống giúp tiết kiệm 60% chi phí hạ tầng.

3. **Giải Nhì: Signal Scout**
   - **Bài toán**: Tổng hợp và phân tích thông tin chiến lược, đối thủ cạnh tranh đang bị rải rác ở nhiều nguồn.
   - **Giải pháp**: Hệ thống Multi-Agent (Supervisor - Subagents) trên AWS Bedrock/Amplify. Kết hợp Tiny Fish, Apify để thu thập dữ liệu, LangFuse để chấm điểm và tự động retry hoặc gửi Human Review nếu điểm thấp.
   - Đề xuất chuyển sang các công cụ AWS Native để giảm phụ thuộc vào bên thứ 3 và giảm chi phí hạ tầng xuống mức tối ưu.

4. **Các dự án xuất sắc: Plan, 3K, Six Pillar**
   - Team Plan: Tự động hóa công việc của Solution Architect từ nhận yêu cầu natural text để vẽ sơ đồ Draw.io, tính giá, gen mã Infrastructure as Code (Terraform/CloudFormation) và tự động deploy trên AWS.
   - Team 3K: Giám sát và điều phối đám đông real-time qua camera bằng Amazon Kinesis Video Streams, YOLO v26 Small (chạy trên AWS Fargate), ByteTrack và Amazon Bedrock.
   - Team Six Pillar (Anti-Money Laundering): Giảm tỷ lệ cảnh báo sai nhờ kiến trúc 3 lớp.

### Những Bài học Quan trọng

- **Tư duy Thiết kế & Vận hành**
  - thành công của sản phẩm nằm ở việc xác định chính xác "Pain Point" và Giải quyết vấn đề gì cho ai, thay vì chỉ tập trung vào Tech Stack.
  - Thiết kế Agentic AI luôn cần tính đến các trường hợp để con người can thiệp khi độ tin cậy thấp.

- **Kiến trúc Kỹ thuật**
  - Thay thế các kiến trúc truyền thống hoặc công cụ bên thứ ba bằng AWS Native tools có thể giúp giảm chi phí hạ tầng đáng kể.
  - Áp dụng mô hình Supervisor - Subagents kết hợp với các cơ chế kiểm thử tự động giúp tăng độ chính xác và giảm thiểu rủi ro cho hệ thống Enterprise.

### Ứng dụng vào Công việc

- **Tối ưu hóa quy trình với Multi-Agent**:
  - Nghiên cứu đưa các Agent tự động có khả năng lưu trữ memory và tự điều hướng vào các tác vụ nội bộ như hỗ trợ kỹ thuật, trích xuất dữ liệu báo cáo..
  - Áp dụng tư duy hệ thống để nhìn vào bức tranh toàn cảnh, dự đoán các rủi ro vận hành và tối ưu hóa hệ thống lâu dài thay vì chỉ sửa các lỗi vặt.

- **Rà soát & Chuyển dịch Hạ tầng**:
  - Đánh giá lại các tác vụ AI/Lambda hiện tại để chuyển sang dùng các giải pháp Native (như Bedrock Agent Core) nhằm giảm chi phí vận hành và độ trễ.

- **Thiết lập Luồng Human-in-the-loop**:
  - Xây dựng màn hình quản trị (Dashboard) và cơ chế chấm điểm tin cậy cho các mô hình AI đang vận hành để nhân sự chuyên môn kịp thời can thiệp khi có sai sót.

### Trải nghiệm trong event
- Buổi sự kiện mang lại cho em góc nhìn thực chiến sâu sắc về việc đưa Agentic AI từ lý thuyết vào giải quyết các bài toán lớn của doanh nghiệp trên hạ tầng Cloud.

#### Học hỏi từ các Case Study thực tế
- Hiểu rõ cách các đội thi giải quyết bài toán thực tế từ F&B (KFC), Tài chính (AML), Giám sát an ninh (SHEPER) cho đến công cụ hỗ trợ kĩ thuật (SA Assistant).
- Nắm bắt được các con số chi tiết về latency, chi phí vận hành (cost per transaction) và cách tối ưu hóa thực tế.

#### Tư duy phát triển sản phẩm hiện đại
- Hiểu thêm về sự thay đổi về tốc độ phát triển phần mềm trong kỷ nguyên AI.
- Rút ra các bài học đắt giá về quản trị nhóm, quản lý phạm vi dự án và tinh thần chủ động học hỏi trọn đời (Lifelong Learning).

#### Hình ảnh Sự kiện

<img src="/images/4-EventParticipated/event_4.png" alt="Event 3" width="600"/>