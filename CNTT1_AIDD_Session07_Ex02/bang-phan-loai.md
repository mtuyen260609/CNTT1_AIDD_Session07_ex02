# Bảng phân loại 8 việc có cần viết spec hay không

| Việc | Cần spec? | Hai cách làm hợp lý (nếu cần) | Chọn sai thì hỏng gì |
|---|---|---|---|
| 1. Đổi chữ nút “Đặt phòng này” thành “Chọn phòng” | Không | Không có. Nhãn mới đã được chỉ rõ. | Sửa lại chữ là xong. |
| 2. Cho đặt phòng hộ đồng nghiệp | Có | Nam đặt hộ Hà. **A.** Hà là chủ lịch và được đổi, hủy. **B.** Nam là chủ lịch và quản lý lịch cho Hà. | Người cần đổi lịch có thể không có quyền. Nếu chỉ lưu tên chủ lịch, khó xác định lại ai đã đặt hộ ai. |
| 3. Hiện “Đang lưu...” khi bấm Đặt phòng | Không | Chỉ thêm lời nhắn trong lúc chờ kết quả. | Lời nhắn có thể vẫn hiện khi lưu xong. Sửa thời điểm ẩn thông báo là được. |
| 4. Chặn đặt phòng cuối tuần, trừ trường hợp đặc biệt | Có | Với cuộc họp khẩn ngày thứ Bảy, **A.** nhân viên trực được đặt ngay. **B.** quản lý phải duyệt từng yêu cầu. | Một lịch chưa được phép có thể chiếm chỗ, hoặc nhóm họp khẩn bị từ chối. Đổi quy tắc sau đó không lấy lại được khung giờ đã mất. |
| 5. Sắp xếp phòng theo sức chứa tăng dần ở màn Phòng họp | Không | Đã rõ tiêu chí sắp xếp. Phòng bằng sức chứa có thể giữ thứ tự cũ. | Danh sách hiển thị sai thứ tự. Sắp xếp lại là được, dữ liệu lịch vẫn nguyên vẹn. |
| 6. Tự hủy lịch nếu không ai đến | Có | Lịch bắt đầu lúc 09:00 và chưa ai xác nhận có mặt. **A.** Trả phòng lúc 09:10. **B.** Đợi đến 09:30 mới trả phòng. | Nhóm đến lúc 09:15 có thể mất phòng vì người khác đã đặt lại. Chờ quá lâu cũng khiến nhóm khác bỏ lỡ phòng trống. |
| 7. Thay “Thông tin chưa hợp lệ” bằng lời báo rõ ô còn thiếu | Không | Giữ nguyên các ô bắt buộc. Nếu thiếu nội dung thì báo “Vui lòng nhập nội dung cuộc họp”. | Báo nhầm ô khiến người dùng mất thời gian. Sửa câu báo và thử lại từng ô trống là được. |
| 8. Ngừng sử dụng một phòng | Có | Phòng còn lịch ngày mai. **A.** Chặn đặt mới và giữ lịch đã có. **B.** Chỉ cho ngừng sử dụng sau khi chuyển phòng hoặc xác nhận hủy các lịch sắp tới. | Người đặt có thể đến phòng đã đóng. Nếu chờ xử lý hết lịch mới khóa phòng, người khác có thể tiếp tục đặt trong lúc đó. |

**Cần spec** gồm các việc 2, 4, 6, 8. **Giao thẳng** gồm các việc 1, 3, 5, 7.

**Chỉ chọn việc 1 để thực hiện** trong [sản phẩm](app/src/Rooms.jsx#L63).
