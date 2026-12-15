# Spec: Ghi lý do khi hủy lịch

## Vấn đề
Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi
- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi
Bấm "Hủy lịch", nhập lý do, bấm "Chắc chắn hủy". Bấm "Giữ lại" thì thoát, không đổi gì.

## Quy tắc (nguồn: docs/team-messages.md)
- R1. Bắt buộc có lý do. Chỉ gồm dấu cách (hoặc để trống) thì không tính.
- R2. Lý do dài từ 5 đến 200 ký tự thật, đếm sau khi bỏ khoảng trắng ở đầu và cuối. Ký tự có dấu tiếng Việt tính là 1 ký tự.
- R3. Nhập sai thì lịch giữ nguyên (còn hiện, `cancelled_at` rỗng) và báo rõ sai gì.
- R4. Bấm "Giữ lại" thì không có gì thay đổi.
- R5 (tự chốt). Máy chủ cũng phải kiểm R1 và R2, không chỉ kiểm trên màn hình; lý do được lưu đã bỏ khoảng trắng đầu và cuối.

## Trường hợp biên
| Tình huống | Kết quả mong muốn |
|---|---|
| Để trống ô lý do | Từ chối, báo thiếu lý do |
| Chỉ gồm dấu cách (kể cả nhiều dấu cách) | Từ chối như để trống |
| Có 4 ký tự thật, thêm dấu cách hai đầu cho đủ 5 | Từ chối vì chỉ có 4 ký tự thật |
| Đúng 5 ký tự thật | Chấp nhận |
| Đúng 200 ký tự | Chấp nhận |
| 201 ký tự | Từ chối, báo tối đa 200 ký tự |
| Dấu cách thừa hai đầu lý do hợp lệ | Chấp nhận, lưu bản đã bỏ dấu cách thừa |
| Bị từ chối rồi sửa lại lý do hợp lệ | Hủy được bình thường; lời báo lỗi cũ biến mất |
| Bị từ chối ở lịch A, mở hủy lịch B | Lịch B không dính lời báo lỗi cũ |
| Gọi API trực tiếp với lý do sai (rỗng, toàn dấu cách, quá dài, không phải chữ) | Máy chủ từ chối (400), lịch giữ nguyên |

Ghi chú để hỏi lại chị Linh: dấu cách ở giữa (ví dụ `a     b`) hiện vẫn được tính vào 5 ký tự. Tạm giữ cách đếm đơn giản nhất vì chị chỉ nói "mấy dấu cách"; chưa có lệnh chặn thêm.

## Tiêu chí nghiệm thu
Dữ liệu thử: lịch "Họp nhóm tuần" (Phòng Sen) thuộc Nam. Mỗi lần thử dùng một lịch đang đặt. Xem dữ liệu bằng `npm run show:bookings`.

| STT | Quy tắc | Cho trước | Khi | Thì | Kết quả thử |
|---|---|---|---|---|---|
| 1 | R4 | Lịch "Họp nhóm tuần" đang đặt | Bấm Hủy lịch, gõ "Trùng lịch bận", bấm Giữ lại | Lịch còn nguyên trên màn hình; `cancelled_at` và `cancel_reason` vẫn rỗng | Trước sửa: **ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc01-*.png |
| 2 | R1 (đúng) | Lịch đang đặt | Bấm Hủy lịch, gõ "Trùng lịch bận", bấm Chắc chắn hủy | Lịch biến khỏi "Lịch của tôi"; `show:bookings` có `cancelled_at` và `cancel_reason` = "Trùng lịch bận" | Trước sửa: **ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc02-*.png |
| 3 | R1 (sai) | Lịch đang đặt | Bấm Hủy lịch, để trống, bấm Chắc chắn hủy | Hiện "Vui lòng nhập lý do hủy."; lịch còn; `cancelled_at` rỗng | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc03-*.png |
| 4 | R1 (sai) | Lịch đang đặt | Bấm Hủy lịch, gõ 6 dấu cách, bấm Chắc chắn hủy | Hiện "Vui lòng nhập lý do hủy."; lịch còn; `cancelled_at` rỗng | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc04-*.png |
| 5 | R2 (sai, ngắn) | Lịch đang đặt | Gõ "  abcd  " (4 ký tự thật) rồi Chắc chắn hủy | Hiện "Lý do hủy cần ít nhất 5 ký tự."; lịch còn; `cancelled_at` rỗng | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc05-*.png |
| 6 | R2 (đúng, đúng 5) | Lịch đang đặt | Gõ "Trùng" (5 ký tự) rồi Chắc chắn hủy | Lịch biến mất; `cancel_reason` = "Trùng" | Trước sửa: **ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc06-*.png |
| 7 | R2 (đúng, đúng 200) | Lịch đang đặt | Gõ đúng 200 ký tự rồi Chắc chắn hủy | Lịch biến mất; `cancel_reason` dài 200 ký tự | Trước sửa: **ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc07-*.png |
| 8 | R2 (sai, dài) | Lịch đang đặt | Gõ 201 ký tự rồi Chắc chắn hủy | Hiện "Lý do hủy tối đa 200 ký tự."; lịch còn; `cancelled_at` rỗng | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc08-*.png |
| 9 | R2 (đúng, dấu cách thừa) | Lịch đang đặt | Gõ "   Trùng lịch   " rồi Chắc chắn hủy | Lịch biến mất; `cancel_reason` = "Trùng lịch" (không còn dấu cách hai đầu) | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc09-*.png |
| 10 | R3 | Lịch bị từ chối ở STT 3 | Gõ "Đổi kế hoạch" rồi Chắc chắn hủy | Lời báo lỗi cũ biến mất; lịch biến khỏi danh sách; `cancel_reason` = "Đổi kế hoạch" | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc10-*.png |
| 11 | R3 | Hai lịch đang đặt, lịch A vừa bị từ chối vì lý do rỗng | Bấm Giữ lại ở A, bấm Hủy lịch ở lịch B | Không còn lời báo lỗi cũ; cả hai lịch còn | Trước sửa: **ĐẠT**. Sau sửa: **ĐẠT**. Ảnh/dữ liệu: evidence/*-tc11-*.png |
| 12 | R5 | Lịch đang đặt | Gọi `PATCH /api/bookings/<id>/cancel` với `{"reason":"      "}` | Trả 400; lịch còn; `cancelled_at` rỗng | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Xem evidence/sau-results.json |
| 13 | R5 | Lịch đang đặt | Gọi API với `{"reason":"<201 ký tự>"}` | Trả 400; lịch còn; `cancelled_at` rỗng | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Xem evidence/sau-results.json |
| 14 | R5 | Lịch đang đặt | Gọi API với `{"reason":12345}` (không phải chữ) | Trả 400, không lỗi máy chủ; lịch còn | Trước sửa: **KHÔNG ĐẠT**. Sau sửa: **ĐẠT**. Xem evidence/sau-results.json |
