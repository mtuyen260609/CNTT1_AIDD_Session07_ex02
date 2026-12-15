# Nhật ký giao việc

**CNTT1 · AIDD · Session 07 · Bài 02**

**Việc được chọn đưa vào sản phẩm** là việc 1 trong [bảng phân loại tám việc](bang-phan-loai.md).

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Trong `CNTT1_AIDD_Session07_Ex02/app/src/Rooms.jsx`, hãy đổi chữ nút “Đặt phòng này” thành “Chọn phòng”, chỉ sửa trực tiếp tệp này và giữ nguyên hành vi khi bấm. | Agent đổi đúng một dòng trong [Rooms.jsx](app/src/Rooms.jsx#L63). | So sánh [trước](evidence/01-original.png) và [sau](evidence/02-choose-room.png). Bấm lần lượt cả ba thẻ phòng để kiểm tra biểu mẫu chọn đúng phòng. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Việc 1 đã chỉ rõ nhãn cũ và nhãn mới. | Giao thẳng và giữ thay đổi trong sản phẩm. | Có thể đọc nhãn, bấm thử và sửa lại ngay. Việc đổi chữ không thay đổi dữ liệu đặt phòng. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

**Với việc 1**, không phát hiện sai lệch. Sau khi bấm từng thẻ Phòng Sen, Phòng Trúc và Phòng Mai, biểu mẫu đều chọn đúng phòng. [Ảnh biểu mẫu Phòng Trúc](evidence/03-bamboo-form.png) cho thấy nút gửi vẫn ghi “Đặt phòng”. Số lịch vẫn là 3.

**Ghi nhận từ bản nháp đã thử trước đó**

> Trong bản nháp `ex02/draft` của `starter-booking-app`, hãy cho phép ngừng sử dụng một phòng, chỉ sửa trực tiếp mã nguồn trong thư mục này và báo lại cách xử lý cùng các tệp đã sửa để mình tự chạy thử.

- **Agent tự đoán gì?** Ở việc 8, agent chọn cách A, giữ các lịch tương lai khi phòng ngừng sử dụng.
- **Phát hiện bằng cách nào?** Sau khi ngừng sử dụng Phòng Trúc trên bản nháp, lịch ngày 16/12/2026 từ 09:00 đến 10:00 vẫn hiện trong “Lịch của tôi”, nhưng nút “Đổi giờ” bị khóa.
- **Xử lý và kiểm lại ra sao?** Loại bản nháp khỏi bài nộp. Đối chiếu với ứng dụng gốc cho thấy sản phẩm chỉ đổi nhãn nút ở việc 1.
