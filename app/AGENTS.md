# Quy ước dự án

## Hủy lịch đặt phòng

- Hủy lịch dùng `PATCH /api/bookings/:id/cancel`; không dùng `DELETE`.
- Hủy lịch không xóa dòng khỏi `bookings`. Ghi thời điểm hủy theo ISO 8601 vào `cancelled_at`.
- `GET /api/bookings` chỉ trả lịch chưa hủy (`cancelled_at IS NULL`), dù có lọc theo `owner` hay không.
- Lịch đã hủy không chiếm khung giờ; một lịch mới được phép đặt trùng giờ đó.
- Hủy một ID không tồn tại trả về `404`; hủy một lịch đã hủy không được tạo thêm lịch sử hoặc làm hỏng dữ liệu.

## Cách kiểm

- Chạy `npm run show:bookings` sau khi hủy: dòng vẫn còn và `cancelled_at` có thời điểm.
- Gọi `GET /api/bookings` sau khi hủy: dòng đó không xuất hiện.
- Tạo lịch trùng phòng, ngày, giờ với lịch đã hủy: yêu cầu thành công.

## Quy ước chung

- Giao diện đồng nhất, dễ dùng.
- Không làm mất thông tin quan trọng.
- API xử lý lỗi rõ ràng.
- Code sạch, dễ bảo trì.
