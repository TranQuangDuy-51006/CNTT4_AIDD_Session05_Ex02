# Nhật ký giao việc — Ex02

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy đọc AGENTS.md trong workspace này và sửa chức năng hủy lịch đặt phòng để tuân thủ hướng dẫn. Giữ thay đổi trong phạm vi cần thiết, chạy các kiểm tra phù hợp và báo lại file đã đổi cùng kết quả kiểm thử. | Phiên mới đã sửa chức năng. Chưa nhận được phản hồi cuối của agent; kết quả dưới đây do mình kiểm tra trực tiếp. | Đối chiếu với `AGENTS.md`; chạy build, gọi API, kiểm tra thao tác trên giao diện và xem dữ liệu bằng `npm run show:bookings`. |

## 2. Bảng quy tắc cần kiểm

| STT | Điều cần kiểm | Đang thấy trước sửa | Phải là | Bằng chứng |
|---:|---|---|---|---|
| 1 | Hủy lịch có giữ dữ liệu không? | `DELETE` xóa dòng khỏi `bookings`. | Giữ dòng và ghi thời điểm vào `cancelled_at`. | `npm run show:bookings`: booking `id=1` và `id=2` vẫn còn, cả hai có `cancelled_at` dạng ISO 8601. |
| 2 | Endpoint hủy là gì? | Chỉ có `DELETE /api/bookings/:id`; chưa có endpoint `PATCH .../cancel`. | `PATCH /api/bookings/:id/cancel`. | Gọi PATCH cho `id=1` nhận HTTP 200; ID không tồn tại nhận HTTP 404. Hủy `id=2` trên giao diện cũng được lưu. |
| 3 | Lịch đã hủy có hiện trong danh sách? | Truy vấn GET chưa lọc lịch hủy. | Không hiện trong GET `/api/bookings`, kể cả khi lọc theo chủ lịch. | Sau hủy, GET toàn bộ và GET `?owner=Nam` đều không có `id=1`; giao diện sau khi hủy lịch còn lại ở [evidence/my-bookings-after-cancel.png](./evidence/my-bookings-after-cancel.png). |
| 4 | Giờ của lịch đã hủy có đặt lại được? | Kiểm tra trùng giờ không loại lịch đã hủy. | Lịch đã hủy không chặn đặt trùng giờ. | POST đặt lại Phòng Sen ngày `2026-12-14`, `09:00–10:00` nhận HTTP 201. |

Build: `npm run build` thành công với Node 22.21.1. Dữ liệu sau khi hủy và đặt lại đã được xác nhận bằng `npm run show:bookings`.

## 3. Một chỗ agent làm lệch hoặc làm thiếu

- Phản hồi cuối của agent trong hội thoại mới chưa xuất hiện khi ghi nhật ký.
- Phát hiện bằng cách nào: gọi trực tiếp API PATCH/GET/POST, kiểm tra status code, chạy build và xem bảng dữ liệu.
- Đã xử lý và kiểm lại ra sao: các kết quả API đều đúng; `show:bookings` xác nhận dòng đã hủy còn nguyên với `cancelled_at`, và build thành công.
