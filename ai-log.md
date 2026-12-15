# Nhật ký giao việc — Bài 03: Tiêu chí nghiệm thu bấm thử được

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "đọc và làm theo yêu cầu và đẩy git và xóa file dư thừa theo yêu cầu bài" (kèm đề bài S07 Bài 03 và gói `homework-session-07-bank.zip`) | Đọc `cancel-reason.md`, `team-messages.md`, `AGENTS.md`, `server/index.js`, `src/MyBookings.jsx`; viết lại mục "Trường hợp biên" và "Tiêu chí nghiệm thu" thành 14 tiêu chí theo mẫu Cho trước / Khi / Thì / Kết quả thử | Đối chiếu từng quy tắc trong `team-messages.md` (4 ý) có đủ một tiêu chí đúng và một tiêu chí sai: R1 → STT 2, 3, 4; R2 → STT 5–9; R3 → STT 10, 11; R4 → STT 1; thêm R5 (máy chủ) → STT 12–14 |
| 2 | (agent tự chạy, không cần lời giao mới) Chạy 14 tiêu chí trên **code chưa sửa** | 5/14 đạt (STT 1, 2, 6, 7, 11). Không đạt: 3, 4, 5, 8, 9, 10, 12, 13, 14 | Xem ảnh `evidence/truoc-tc*.png` và `evidence/truoc-show-bookings.txt` (dòng có `cancelled_at` dù lý do toàn dấu cách / 201 ký tự) |
| 3 | "Tiêu chí nào không đạt thì giao agent sửa, đưa kèm spec mới" — agent sửa `server/index.js` và `src/MyBookings.jsx` theo spec mới | Thêm hàm kiểm lý do ở máy chủ (`typeof`, `normalize('NFC')`, `trim`, 5–200 ký tự, lưu bản đã trim) và cùng quy tắc ở màn hình; xóa lời báo lỗi khi bấm Giữ lại hoặc gõ lại | Chạy lại đủ 14 tiêu chí: 14/14 đạt (`evidence/sau-*.png`, `evidence/sau-results.json`, `evidence/sau-show-bookings.txt`) |

Lưu ý trung thực: các bước "bấm thử" được chạy bằng kịch bản Playwright điều khiển trình duyệt thật tại http://localhost:5190 (bấm nút, gõ chữ, chụp ảnh), không phải bấm tay. Dữ liệu được đọc thẳng từ `server/data.db` (cùng nội dung với `npm run show:bookings`).

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đếm "5 ký tự thật" thế nào | Bỏ khoảng trắng đầu/cuối rồi đếm; ký tự có dấu tính 1 (chuẩn hóa NFC, đếm theo ký tự Unicode) | Chị Linh chỉ nói "mấy dấu cách là không tính"; cách này đơn giản và kiểm được. Dấu cách ở giữa vẫn tính, ghi vào spec để hỏi lại chị Linh |
| Máy chủ có phải kiểm lý do không | Có (R5, tự thêm) | Bản gốc chặn rỗng chỉ ở máy chủ bằng `length < 5`, không `trim`; chỉ chặn trên màn hình thì gọi API vẫn lọt |
| Lưu lý do có bỏ dấu cách đầu/cuối không | Có | Lý do lưu để lễ tân đọc, dấu cách thừa không có ích |
| Lời báo lỗi | Ghi sẵn câu chữ trong spec ("Vui lòng nhập lý do hủy.", "Lý do hủy cần ít nhất 5 ký tự.", "Lý do hủy tối đa 200 ký tự.") | Tiêu chí "báo rõ sai gì" phải so được bằng mắt |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Code gốc (do agent trước viết) kiểm lý do bằng `!reason || reason.length < 5`: nhận 6 dấu cách, nhận `"  abcd  "` (4 ký tự thật), không giới hạn 200 ký tự, và nhận cả số `12345` (vì `12345.length` là `undefined`). Giao diện không kiểm gì trước khi gửi. Spec cũ ghi "Xử lý hợp lý" nên không ai bắt được.
- Phát hiện bằng cách nào: Chạy tiêu chí STT 4, 5, 8, 12, 13, 14 trên code cũ: lịch biến mất và `cancelled_at` có giá trị dù lý do sai; `truoc-show-bookings.txt` có dòng `cancel_reason` là toàn dấu cách và dòng dài 201 ký tự.
- Đã xử lý và kiểm lại ra sao: Sửa theo spec mới, chạy lại cả 14 tiêu chí trên cơ sở dữ liệu mới: 14/14 đạt. Một lỗi ở chính kịch bản thử (không phải ở app): lần đầu STT 13 và 14 trả 404 vì dùng lại lịch đã bị STT 12 hủy; đã sửa kịch bản để mỗi ca API dùng lịch riêng rồi chạy lại cả hai lượt (trước và sau).
- Chưa kiểm: ba màn Phòng họp / Đặt phòng / Đổi giờ không nằm trong tiêu chí bài này nên không có ảnh riêng; chỉ thay đổi mã ở luồng hủy lịch.
