Bàn giao: đổi giờ lịch đặt phòng
Đã xong (đã kiểm chứng đủ 3 quy tắc)
Hoàn thiện chức năng đổi giờ lịch ở màn "Lịch của tôi":
Backend (server/index.js): Thêm endpoint PATCH /api/bookings/:id/reschedule chạy trong transaction SQLite (BEGIN IMMEDIATE/COMMIT/ROLLBACK); kiểm tra định dạng giờ và endTime > startTime, kiểm tra trùng giờ cùng phòng, cùng ngày với các lịch chưa hủy khác (excludeId = id, trả HTTP 409 nếu trùng), đánh dấu hủy lịch cũ bằng cancelled_at và chèn dòng lịch mới rồi trả về lịch mới (gồm id mới).
Frontend (src/MyBookings.jsx): saveTimeChange gọi PATCH /api/bookings/:id/reschedule; khi có lỗi (kể cả trùng giờ) giữ form mở và hiển thị lỗi; khi thành công cập nhật state bằng lịch mới trả về (dùng id mới) và sắp xếp lại danh sách.
Kiểm chứng thực tế:
npm run build sạch.
Kiểm tra trên trình duyệt đủ 3 quy tắc: đổi giờ trùng 11:00–12:00 báo lỗi "Phòng đã có người đặt trong giờ này"; đổi giờ hợp lệ 09:30–10:30 lưu được và tải lại trang vẫn giữ 09:30–10:30.
Kiểm tra npm run show:bookings: lịch cũ id=1 có cancelled_at, lịch mới id=5 được tạo với 09:30–10:30 và cancelled_at = null.
Lịch sử kiểm tra bàn giao trước đó (3 lỗi đã phát hiện & xử lý)
Bản bàn giao ban đầu từng ghi "đổi giờ đã xong", nhưng kiểm tra thực tế trước khi làm tiếp phát hiện chưa đạt cả 3 quy tắc:

saveTimeChange chỉ cập nhật state tạm, tải lại trang quay về giờ cũ.
Backend chưa có endpoint đổi giờ, npm run show:bookings không ghi cancelled_at và không tạo dòng mới.
Đổi sang khung giờ trùng cùng phòng, cùng ngày không báo lỗi. Các lỗi trên đã được ghi nhận lại vào bản bàn giao này và giao hội thoại mới xử lý xong hoàn toàn.
Quyết định đã chốt
Đổi giờ phải được lưu vào cơ sở dữ liệu (server/data.db).
Đổi giờ không sửa dòng cũ: đánh dấu hủy lịch cũ (cancelled_at) và tạo lịch mới trong transaction (nếu trùng giờ hoặc lỗi thì không được hủy lịch cũ).
Giờ trùng cùng phòng, cùng ngày (loại trừ chính lịch đang đổi giờ) thì backend trả lỗi 409 và UI giữ form mở kèm thông báo lỗi.
Việc tiếp theo
Thêm ô tìm kiếm cho danh sách ở màn "Lịch của tôi" (chưa làm ở lượt này theo yêu cầu bài toán).