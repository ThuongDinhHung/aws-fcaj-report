---
title: "Sự kiện 5"
date: "2026-08-01"
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Báo cáo về “AWS FCAJ Agent Forge - Tìm hiểu chuyên sâu - Ngày 1”

### Mục đích của sự kiện

- **Khái niệm Agentic AI**: Nắm rõ kiến trúc, các cấp độ tự chủ (autonomy), mô hình đa giao thức (MCP, A2A) và việc chọn lựa AI Model chuyên biệt cho từng tác vụ.
- Khám phá **Amazon Bedrock AgentCore**: Phân tích sâu kiến trúc AgentCore Runtime, AgentCore Gateway, AgentCore Identity, cơ chế quản lý phiên bản (versioning), session isolation và bảo mật authentication.
- Xây dựng Refund Agent kết nối công cụ ngoài, xác thực Cognito và tự động hóa quy trình phát triển/deploy bằng Kiro AI với file steering thông qua Hands-on Lab.

### Danh Sách Diễn Giả

- **Nghia Tran** – Agentic SA.
- **Anh Pham** – Cloud Sonsultant G-AsiaPacific Vietnam.

### Nội Dung Nổi Bật

1. **Khái niệm & Cấp độ Tự chủ của Agentic AI**
   - Agentic AI là hệ thống phần mềm có khả năng tự chủ một phần hoặc toàn bộ, tận dụng AI để suy luận, lập kế hoạch và thực thi chuỗi tác vụ phức tạp nhằm đạt mục tiêu đề ra mà không cần con người can thiệp từng bước.
   - Các mức độ Autonomy từ Simple Assistant, Chatbot, đến **Autonomous Virtual Workers**
   - **Giao thức kết nối**: MCP và A2A (Agent-to-Agent Protocol).


2. **Lựa chọn AI Model theo tác vụ**
   - **Claude 3.5 Sonnet**: Tối ưu tuyệt đối cho Code Engineering, lập trình phức tạp.
   - **ChatGPT / OpenAI**: Tối ưu cho lập luận nâng cao (Reasoning) và xử lý ngôn ngữ tự nhiên đa dạng.
   - **Gemini**: các tác vụ thị giác và phân tích đa phương thức.

3. **Kiến trúc Amazon Bedrock AgentCore**
   - **Đa giao thức**: Hỗ trợ linh hoạt các chuẩn kết nối phổ biến gồm HTTP, MCP, A2A.
   - **AgentCore Runtime**: Môi trường thực thi agent chính, tương tác chặt chẽ với Gateway và Identity.
   - **Endpoint & Versioning**: Cho phép quản lý phiên bản agent (Version control), tạo staging/production endpoint độc lập để thử nghiệm và rollback an toàn.
   - **Session Isolation**: Đảm bảo phân lập tuyệt đối ngữ cảnh và dữ liệu phiên làm việc giữa các người dùng, tăng cường tính riêng tư và bảo mật.

4. **AgentCore Identity & Gateway**
   - Inbound Authentication: Xác thực đầu vào bằng IAM hoặc JWT token; hỗ trợ AWS Cognito.
   - Outbound Authentication: Quản lý và cung cấp credential an toàn để Agent truy cập các tài nguyên/hệ thống bên ngoài.
   - AgentCore Gateway: Cho phép khởi tạo công cụ và tìm kiếm công cụ; phân quyền truy cập công cụ và tích hợp điểm can thiệp của con người (Human-in-the-Loop) đối với các hành động nhạy cảm (ví dụ: duyệt hoàn tiền).

5. **Hands-on Lab**
   - Xây dựng Agent xử lý nghiệp vụ hoàn tiền (Refund) cho khách hàng bằng AgentCore, kết nối Agent với các công cụ thời gian thực
   - Sử dụng Kiro để phát triển giao diện Web UI người dùng và cấu hình Amazon Cognito để xác thực phân quyền người dùng đăng nhập.
   - Sử dụng Kiro AI kết hợp file steering để tự động generate code, đóng gói, deploy hệ thống và duy trì kết nối session an toàn với AWS.

### Những Bài học Quan trọng

- **Tư duy Thiết kế & Vận hành**
  - Chuyển đổi tư duy từ viết script cố định sang thiết kế môi trường cho Agent tự suy luận và chọn công cụ phù hợp.
  - Không dùng một model duy nhất cho mọi tác vụ; cần phối hợp đa model (AWS Agentcore, Gemini, OpenAI...) để tối ưu chi phí và hiệu năng.

- **Kiến trúc Kỹ thuật**
  - Việc áp dụng MCP và A2A giúp đơn giản hóa khả năng mở rộng công cụ và khả năng giao tiếp giữa nhiều Agent.
  - Kiến trúc Session Isolation kết hợp chặt chẽ Inbound/Outbound Authentication giúp ngăn chặn nguy cơ rò rỉ dữ liệu giữa các người dùng.

### Ứng dụng vào Công việc
- Chuẩn hóa việc tích hợp công cụ nội bộ sang chuẩn MCP (Model Context Protocol) để dễ dàng chia sẻ giữa các AI Agent trong doanh nghiệp
- Áp dụng mô hình Hybrid Model Selection - cấu hình Claude Sonnet cho hệ thống CI/CD code generator và dùng Gemini cho hệ thống OCR/Xử lý tài liệu ảnh.
- Xây dựng khung kiểm soát an toàn cho Agent bằng Bedrock AgentCore Gateway, thiết lập luồng phê duyệt thủ công đối với các giao dịch có giá trị lớn.


### Trải nghiệm trong event
- Sự kiện mang lại cái nhìn toàn diện và thực tiễn từ lý thuyết kiến trúc Agentic AI hiện đại đến việc triển khai cụ thể trên hạ tầng AWS Bedrock AgentCore:

#### Kiến trúc AgentCore & Security
- Hiểu rõ cách phân tách rõ ràng giữa Runtime, Gateway và Identity giúp hệ thống Agent vừa linh hoạt mở rộng vừa đảm bảo chuẩn bảo mật doanh nghiệp.
- Trải nghiệm khả năng phân lập session (Session isolation) giúp giải quyết triệt để bài toán rò rỉ ngữ cảnh người dùng trong các ứng dụng thực tế.

#### Trải nghiệm Thực hành Hands-on & Kiro AI
- Trực tiếp làm chủ quy trình tạo Refund Agent kết nối công cụ thời gian và bảo mật bằng Amazon Cognito.
- Thấy rõ sức mạnh của Kiro AI khi kết hợp với Steering File trong việc tự động tạo cấu trúc dự án, sinh mã nguồn chính xác và tự động hóa deployment lên AWS.

#### Hình ảnh Sự kiện

<img src="/images/4-EventParticipated/event_5.png" alt="Event 3" width="450"/>