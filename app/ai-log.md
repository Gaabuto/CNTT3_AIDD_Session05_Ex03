# Bàn giao: đổi giờ lịch đặt phòng

## Trạng thái đã kiểm

Lời bàn giao trước rằng chức năng đổi giờ đã xong là không đúng: nút “Lưu giờ” chỉ cập nhật state trong trình duyệt, không gửi yêu cầu tới API hay lưu vào cơ sở dữ liệu. Đã bổ sung API đổi giờ và nối giao diện với API. API kiểm tra trùng lịch rồi, trong cùng một giao dịch, đánh dấu lịch cũ `cancelled_at` và tạo lịch mới. Giao diện chỉ cập nhật sau khi lưu thành công.

| STT | Điều cần kiểm             | Đã thấy trước sửa                                                       | Kết quả                                                                                                            | Bằng chứng                                                                                     |
|-----|---------------------------|-------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| 1   | Đổi giờ rồi tải lại trang | Giờ mới chỉ nằm trong state trình duyệt nên tải lại sẽ lấy giờ cũ từ DB | Đổi từ 09:00–10:00 sang 10:00–11:00; tải lại vẫn thấy giờ mới                                                      | [Trước](evildence/handoff-reschedule-before.png), [sau khi tải lại](evildence/handoff-reschedule-after-reload.png) |
| 2   | Không sửa dòng lịch cũ    | Chưa có thao tác ghi DB                                                 | ID 1 giữ giờ 09:00–10:00 và có `cancelled_at`; ID 4 là dòng mới 10:00–11:00, `cancelled_at` là `NULL`              | `npm run show:bookings` hiển thị cả dòng cũ đã hủy và dòng mới                                 |
| 3   | Trùng phòng, cùng ngày    | Chưa được kiểm tra khi đổi giờ                                          | Thử đổi sang khoảng thời gian đang được đặt cùng phòng/ngày: API trả HTTP 409 và lịch hiện tại vẫn giữ 10:00–11:00 | Kiểm tra API `PATCH /api/bookings/4/reschedule`; lịch xung đột thử nghiệm đã được dọn          |
