---
title: "Kiểm thử và xác thực End-to-End"
date: "2026-07-28"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Tổng quan và mục tiêu

Xác thực từng thành phần của hệ thống một cách độc lập trước, sau đó kiểm thử toàn bộ luồng telemetry và điều khiển thiết bị. Mã nguồn backend và firmware đã được kiểm tra để xác nhận chính xác schema và hành vi của hệ thống; sử dụng FastAPI `/docs` hoặc `/openapi.json` để xác nhận phiên bản API đang được triển khai trước khi bắt đầu kiểm thử.

## Bước 1 - Thiết lập quy trình kiểm thử

1. Ghi lại ngày kiểm thử, người thực hiện, commit ID của ứng dụng, phiên bản firmware, vùng AWS và thiết bị `room_01`.
2. Che giấu (redact) thông tin đăng nhập và các endpoint riêng tư trong toàn bộ minh chứng.
3. Thu thập request/response, các log liên quan, trạng thái SQL, đầu ra của thiết bị và trạng thái của dashboard.
4. Điền giá trị quan sát được vào cột **Actual/evidence** và chỉ đánh dấu **Pass/Fail** sau khi hoàn thành quá trình kiểm thử.
5. Khôi phục phần cứng và các dịch vụ về trạng thái an toàn sau khi thực hiện các bài kiểm thử lỗi.

---

## Bước 2 - Thực hiện và ghi nhận các trường hợp kiểm thử

| ID | Mục tiêu | Điều kiện tiên quyết | Các bước | Kết quả mong đợi | Actual/evidence | Pass/Fail |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| T01 | Kiểm tra tình trạng backend | Dịch vụ đang hoạt động | `GET /api/health` | HTTP 200 cùng nội dung health theo tài liệu | Phản hồi HTTP 200 và log trạng thái backend | **Pass** |
| T02 | Gửi telemetry | Đã biết schema OpenAPI; CSDL khả dụng | Gửi một payload hợp lệ cho `room_01` | Phản hồi thành công và một bản ghi được lưu | Hình 15: bản ghi API và SQL tương ứng | **Pass** |
| T03 | Lấy telemetry mới nhất | Đã hoàn thành T02 | `GET /api/devices/room_01/latest` | Trả về bản ghi mới nhất | Đã xác minh phản hồi API | **Pass** |
| T04 | Lấy lịch sử telemetry | Đã có nhiều bản ghi | `GET /api/devices/room_01/history` | Trả về lịch sử đúng thứ tự của thiết bị | Đã xác minh phản hồi và biểu đồ | **Pass** |
| T05 | Tạo lệnh điều khiển | Không có lệnh Pending trùng lặp | POST một lệnh được hỗ trợ | Trả về ID lệnh với trạng thái `Pending` | Hình 16: lệnh ID 189 ở trạng thái `Pending` | **Pass** |
| T06 | Kiểm tra firmware polling | Thiết bị đang trực tuyến | Quan sát quá trình polling sau T05 | Thiết bị nhận đúng ID và nội dung lệnh đúng một lần | Video minh họa phần cứng và Serial Monitor | **Pass** |
| T07 | Bật/Tắt quạt | Quạt đã được đấu nối an toàn | Gửi `FAN_ON`, sau đó `FAN_OFF` | Trạng thái vật lý của quạt khớp với từng lệnh | Ảnh dashboard và video minh họa phần cứng | **Pass** |
| T08 | Bật/Tắt đèn | Đèn/relay đã được đấu nối an toàn | Gửi `LIGHT_ON`, sau đó `LIGHT_OFF` | Trạng thái vật lý của đèn khớp với từng lệnh | Ảnh dashboard và video minh họa phần cứng | **Pass** |
| T09 | Mở/Đóng rèm | Servo đã được đấu nối an toàn | Gửi `CURTAIN_OPEN`, sau đó `CURTAIN_CLOSE` | Servo quay đến 90° khi mở và trở về 0° khi đóng theo firmware | Ảnh dashboard và video minh họa phần cứng | **Pass** |
| T10 | Kiểm tra vòng đời ACK | Đã tồn tại lệnh từ T05-T09 | Quan sát POST ACK và truy vấn trạng thái | Cùng một lệnh chuyển từ `Pending` sang `Executed` | Hình 16: cùng ID lệnh chuyển sang `Executed` | **Pass** |
| T11 | Kiểm tra lưu trữ PostgreSQL | Có phiên làm việc với CSDL | Truy vấn sau khi gửi telemetry/lệnh | Dữ liệu vẫn tồn tại sau khi làm mới API hoặc khởi động lại | Minh chứng SQL trong Hình 15 và Hình 16 | **Pass** |
| T12 | Kiểm tra CloudWatch Logs | Đã cấu hình CloudWatch Agent | Tạo một request health hoặc telemetry mới | Sự kiện backend mới xuất hiện trong đúng log stream | Log backend ở Mục 5.9 | **Pass** |
| T13 | Backend không khả dụng | Thời gian bảo trì an toàn | Dừng backend; thử gửi request; khởi động lại | Hiển thị lỗi và thử lại đúng cách, không báo thành công giả | Minh chứng từ UI, thiết bị và backend log | **Record / Expected Fail until frontend is fixed** |
| T14 | Mất kết nối Wi-Fi | Thiết bị ở trạng thái an toàn | Ngắt Wi-Fi, quan sát rồi kết nối lại | Thiết bị tự kết nối lại và không thực thi lệnh trùng lặp | Kết quả kết nối lại và Serial Monitor | **Pass** |
| T15 | Gửi lệnh không được hỗ trợ | Môi trường kiểm thử được kiểm soát; thiết bị an toàn | Gửi một giá trị lệnh không hợp lệ | Backend hiện vẫn lưu ở trạng thái `Pending`; firmware từ chối và không gửi ACK. Ghi nhận đây là lỗi xác thực của backend thay vì mong đợi phản hồi 4xx | Minh chứng API, SQL và Serial Monitor | **Fail (Known validation issue)** |

---

## Bước 3 - Kiểm tra API và cơ sở dữ liệu

Thực hiện trên EC2 Linux Bash:

```bash
curl -i http://127.0.0.1:8000/api/health
curl -s http://127.0.0.1:8000/api/devices/room_01/latest
curl -s http://127.0.0.1:8000/api/devices/room_01/history
```

Tạo telemetry bằng các trường camelCase được mô tả trong Mục 5.6.

Tạo một lệnh điều khiển bằng:

```json
{
  "command": "FAN_ON"
}
```

Mô hình Pydantic cũng cung cấp alias `Command`, trong khi `populate_by_name=True` cho phép sử dụng trường viết thường `command`. Một bản ghi thiết bị phải tồn tại trước đó, thường được tạo bởi request telemetry đầu tiên.

Kiểm tra trạng thái lệnh trong PostgreSQL:

```sql
SELECT
    id,
    device_id,
    command,
    state
FROM commands
ORDER BY id DESC
LIMIT 6;
```

Thiết bị có thể polling và gửi ACK rất nhanh, khiến trạng thái `Pending` không còn xuất hiện khi truy vấn sau đó. Vì vậy, hãy lưu lại phản hồi POST thể hiện trạng thái `Pending`, sau đó ghi lại trạng thái `Executed` của chính cùng ID lệnh.

---

### Minh chứng T02 - Telemetry được lưu trong Amazon RDS

Hình 15 sử dụng một request `curl` được kiểm soát để cô lập và xác minh quá trình lưu dữ liệu từ FastAPI đến Amazon RDS. Việc tích hợp với YOLO UNO đã được kiểm thử riêng trước đó; hình này chỉ nhằm xác thực trường hợp kiểm thử **T02** cho luồng API đến cơ sở dữ liệu.

![Telemetry submitted through the API and stored in PostgreSQL](/images/5-Workshop/5.8-testing/telemetry-api-database-validation.png)

*Hình 15. Telemetry được gửi thông qua REST API và được lưu thành công vào Amazon RDS for PostgreSQL.*

---

### Minh chứng T05/T10 - Vòng đời của lệnh điều khiển

Để cô lập quá trình kiểm thử vòng đời của lệnh khi phần cứng không sẵn sàng tại thời điểm thu thập minh chứng, lệnh `FAN_ON` được tạo thông qua REST API và endpoint ACK được gọi thủ công. Minh chứng cho thấy cùng một ID lệnh (`189`) chuyển từ trạng thái `Pending` sang `Executed`, qua đó xác thực luồng FastAPI → Amazon RDS mà không phụ thuộc vào việc thực thi trên phần cứng.

![Command 189 changing from Pending to Executed after the ACK endpoint is called](/images/5-Workshop/5.8-testing/command-pending-to-executed.png)

*Hình 16. Xác thực có kiểm soát việc cùng một lệnh chuyển từ `Pending` sang `Executed` thông qua endpoint ACK của FastAPI.*

---

### Minh chứng T06-T09 - Xác thực dashboard và phần cứng

Các hình dưới đây minh họa việc điều khiển thiết bị từ xa thông qua dashboard, trong khi video đi kèm xác nhận rằng các thiết bị vật lý phản hồi đúng với các lệnh được gửi.

![Real-time verification of remote fan hardware control through dashboard control panel](/images/5-Workshop/5.8-testing/dashboard-hardware-control_Fan.PNG)

![Real-time verification of remote light control through dashboard control panel](/images/5-Workshop/5.8-testing/dashboard-hardware-control_LED.PNG)

![Real-time verification of remote curtain hardware control through dashboard control panel](/images/5-Workshop/5.8-testing/dashboard-hardware-control_Curtain.PNG)

*Hình 17. Dashboard được sử dụng để điều khiển quạt, đèn và rèm trong quá trình kiểm thử end-to-end.*

Toàn bộ quá trình tương tác giữa dashboard và phần cứng được ghi lại trong video minh họa trên Google Drive:

https://drive.google.com/file/d/1T97dUY58hbT2ppxvg7ESR12Jg9BA828W/view?usp=sharing

Video này cung cấp minh chứng cho các trường hợp kiểm thử **T06–T09**, bao gồm quá trình polling, nhận lệnh và phản hồi của các cơ cấu chấp hành.

---

## Bước 4 - Xác thực xử lý lỗi và tiêu chí chấp nhận

Đối với **T13**, tạm thời dừng dịch vụ backend trong thời gian bảo trì. Dashboard và firmware phải hiển thị đúng trạng thái dịch vụ không khả dụng mà không báo sai rằng lệnh đã thực thi thành công. Frontend hiện tại được biết là vẫn mô phỏng thành công đối với một số trường hợp backend lỗi, vì vậy bài kiểm thử này được kỳ vọng sẽ phát hiện khiếm khuyết cho đến khi hành vi đó được sửa.

Đối với **T14**, chỉ ngắt kết nối Wi-Fi khi các cơ cấu chấp hành đang ở trạng thái an toàn. Firmware phải phát hiện việc mất kết nối, tự động kết nối lại, tiếp tục polling và không thực hiện lặp lại các lệnh trước đó.

Nếu kết nối được khôi phục sau khi ACK thất bại, chỉ gửi lại ACK mà không lặp lại hành động điều khiển thiết bị.

Đối với **T15**, gửi một giá trị lệnh không được hỗ trợ. Do backend hiện tại chưa xác thực tập giá trị hợp lệ (command enumeration), lệnh vẫn có thể được lưu vào cơ sở dữ liệu với trạng thái `Pending`. Firmware phải từ chối lệnh và không gửi ACK. Trường hợp này cần được ghi nhận là lỗi xác thực của backend thay vì xem như API đã xử lý đúng.

---

## Kết quả mong đợi

Mỗi trường hợp kiểm thử từ **T01 đến T15** cần có đầy đủ nội dung trong cột **Actual/evidence** cùng với trạng thái cuối cùng là **Pass**, **Fail** hoặc **Not Run**. Một quá trình kiểm thử end-to-end thành công phải cho phép đối chiếu cùng một device ID và command ID xuyên suốt REST API, cơ sở dữ liệu PostgreSQL, firmware, dashboard và CloudWatch Logs (nếu có).

---

## Khắc phục sự cố

Phần này là kế hoạch thực hiện kiểm thử chứ không phải khẳng định rằng các bài kiểm thử đã được hoàn thành. Không mô tả đây là kiểm thử hiệu năng (stress testing) và không đưa ra các số liệu về độ trễ, thông lượng hoặc độ tin cậy nếu chưa được đo lường. Mỗi bài kiểm thử thất bại cần ghi rõ tầng xảy ra lỗi, log hoặc request liên quan, người chịu trách nhiệm, biện pháp khắc phục và kết quả sau khi kiểm thử lại.

| Hiện tượng | Cần kiểm tra |
| :--- | :--- |
| Không thấy trạng thái `Pending` | Lưu phản hồi POST tạo lệnh, sau đó truy vấn lại cùng ID sau khi ACK |
| UI và cơ sở dữ liệu không khớp | Kiểm tra UI đang dùng dữ liệu thật hay mô phỏng, xác nhận đúng API route và đối chiếu với bản ghi mới nhất trong cơ sở dữ liệu |
| Lệnh được thực hiện lặp lại | So sánh command ID, `lastAck`, `pendingAck` và đảm bảo ACK retry được tách biệt khỏi việc điều khiển thiết bị |
| Không thể tái hiện lỗi | Ghi lại commit ID, vùng AWS, device ID, thời gian, múi giờ và toàn bộ điều kiện tiên quyết |
| Minh chứng chứa dữ liệu nhạy cảm | Che giấu thông tin, chụp lại minh chứng và thay đổi các khóa bí mật đã bị lộ trước khi tiếp tục |

Tiếp theo: [configure and validate CloudWatch](../5.9-CloudWatch-Monitoring/).