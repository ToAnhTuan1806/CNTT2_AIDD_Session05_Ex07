# Nhật ký giao việc – Session 05 – Exercise 07

- **Bài tập:** [Nâng cao] Quy ước cho màn Lịch theo phòng
- **Lớp / Thư mục nộp:** `CNTT2_AIDD_Session05_Ex07`
- **Ngày thực hiện:** 2026-12-11
- **Tệp quy ước:** `app/AGENTS.md` (11 dòng — gồm 1 tiêu đề và 10 quy ước kiểm được, đã bỏ các chi tiết code đã thể hiện rõ như stack React/Vite, cổng 5190/5191 hay cấu trúc bảng SQLite).

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc mã nguồn `starter-booking-app` và nhu cầu màn "Lịch theo phòng" cho lễ tân, soạn `app/AGENTS.md` tối đa 15 dòng, mỗi dòng kiểm được, bỏ các dòng code đã kể rõ. | Tạo `app/AGENTS.md` dài 11 dòng (1 tiêu đề + 10 quy ước về lọc lịch chưa hủy, sắp xếp ngày/giờ, định dạng ngày giờ giống `MyBookings.jsx`, tiếng Việt, dùng lại CSS hiện có, không hardcode, chế độ chỉ xem, trạng thái rỗng, giữ nguyên 3 màn cũ và chạy build kiểm tra). | Đếm tổng số dòng (11 ≤ 15), rà từng dòng xem có thể kiểm chứng trên UI/API/code hay không và loại bỏ thông tin lặp lại từ `package.json`, `vite.config.js`, `db.js`. |
| 2 | *(Hội thoại / ngữ cảnh agent mới)* Đọc `CNTT2_AIDD_Session05_Ex07/app/AGENTS.md` và tuân thủ toàn bộ quy ước trong đó. Dựng thêm màn "Lịch theo phòng" cho dự án tại `CNTT2_AIDD_Session05_Ex07/app` để lễ tân chọn một phòng và xem ai đặt giờ nào cho nhanh: Thêm nút điều hướng "Lịch theo phòng" vào thanh nav trong `src/main.jsx`; Khi mở màn, tải danh sách phòng từ `GET /api/rooms`, cho chọn một phòng (mặc định chọn phòng đầu tiên) và hiển thị các lịch chưa hủy của phòng đó, xếp theo ngày rồi giờ bắt đầu; Có thể bổ sung hỗ trợ lọc `?roomId=` cho `GET /api/bookings` ở `server/index.js` nếu cần, giữ nguyên hành vi cũ khi không truyền `roomId`; Giữ đúng định dạng ngày giờ, giao diện, trạng thái rỗng và nguyên tắc chỉ xem (không sửa, không hủy) như trong `AGENTS.md`; Chạy `npm run build` trong `CNTT2_AIDD_Session05_Ex07/app` để xác nhận không lỗi, không commit git. | Tạo `src/RoomSchedule.jsx`, thêm tab `"Lịch theo phòng"` trong `src/main.jsx`, bổ sung lọc `?roomId=` trong `server/index.js`, thêm `.room-selector` và `flex-wrap: wrap` trong `src/styles.css`. Chạy `npm run build` thành công (`dist/` sinh ra không lỗi) và kiểm tra API `/api/rooms`, `/api/bookings`. | Đọc lại từng file vừa tạo/sửa, chạy server (`5191`) và Vite (`5190`), mở trình duyệt thực tế thao tác đầy đủ cả 4 màn hình, đối chiếu từng dòng trong `AGENTS.md` và chụp 6 ảnh vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở Lần 2, agent dựng code đúng quy ước và chạy `npm run build` + kiểm tra API, nhưng **chưa mở trình duyệt kiểm tra trực quan giao diện** 4 màn hình (tự ghi nhận trong báo cáo trả về), chưa kiểm tra thực tế trạng thái rỗng sau khi hủy lịch trên UI (quy ước dòng 1, 8 và 10).
- **Phát hiện bằng cách nào:** Đọc báo cáo kết quả của agent Lần 2 và đối chiếu với quy ước dòng 10 trong `app/AGENTS.md` ("kiểm tra màn mới cùng 3 màn cũ").
- **Đã xử lý và kiểm lại ra sao:** Khởi chạy `npm run server` và `npm run dev`, chạy kiểm thử trình duyệt thực tế qua toàn bộ luồng: mở **Phòng họp**, đặt thêm lịch mới `"Review sprint"` cho **Phòng Sen** ở **Đặt phòng**, mở **Lịch theo phòng** xem **Phòng Sen** (2 lịch đúng thứ tự) và **Phòng Trúc** (lịch của Hà), vào **Lịch của tôi** hủy lịch `"Demo cho khách"` của **Phòng Mai**, rồi quay lại **Lịch theo phòng** chọn **Phòng Mai** để xác nhận lịch đã hủy biến mất và hiện đúng lời nhắn trạng thái rỗng. Không có lỗi console nào phát sinh.

## 3. Bảng đối chiếu từng dòng quy ước trong `app/AGENTS.md`

| Dòng | Quy ước trong `app/AGENTS.md` | Kết quả | Đã bấm / kiểm tra gì | Minh chứng |
|---|---|---|---|---|
| 1 | Chỉ trả về lịch chưa hủy (`cancelled_at IS NULL`), xếp tăng dần theo `date`, rồi `start_time`. | Đạt | Đặt thêm lịch `"Review sprint"` (`2026-12-14`, `10:30–11:30`) ở Phòng Sen; mở **Lịch theo phòng** thấy `09:00–10:00` xếp trước `10:30–11:30`. Vào **Lịch của tôi** bấm **Hủy lịch** → **Chắc chắn hủy** lịch `"Demo cho khách"` (Phòng Mai), quay lại **Lịch theo phòng** chọn **Phòng Mai** thấy lịch đã hủy không còn xuất hiện. | `evidence/03-lich-theo-phong-sen.png`, `evidence/05-lich-cua-toi.png`, `evidence/06-lich-theo-phong-rong.png` |
| 2 | Định dạng ngày giờ giống `MyBookings.jsx`: `Thứ ..., DD/MM · HH:MM–HH:MM` (tiếng Việt, dấu `–`). | Đạt | Mở **Lịch theo phòng**, xem thẻ lịch ở **Phòng Sen** (`Thứ Hai, 14/12 · 09:00–10:00`, `Thứ Hai, 14/12 · 10:30–11:30`) và **Phòng Trúc** (`Thứ Hai, 14/12 · 13:30–14:30`). | `evidence/03-lich-theo-phong-sen.png`, `evidence/04-lich-theo-phong-truc.png` |
| 3 | Toàn bộ nhãn, tiêu đề, lời nhắn và thông báo lỗi bằng tiếng Việt. | Đạt | Kiểm tra tiêu đề `"Lịch theo phòng"`, nút nav, nhãn `"Người đặt: ..."`, lời nhắn `"Phòng Mai hiện chưa có lịch đặt nào."` và thông báo tải/lỗi trong `src/RoomSchedule.jsx`. | `evidence/03-lich-theo-phong-sen.png`, `evidence/06-lich-theo-phong-rong.png` |
| 4 | Dùng lại biến màu và class trong `src/styles.css`; không cài thêm thư viện ngoài. | Đạt | Kiểm tra `package.json` (chỉ có `react`, `react-dom`, `vite`, `@vitejs/plugin-react`), xem `RoomSchedule.jsx` dùng `.nav-btn`, `.booking-list`, `.booking-card`, `.empty-state` đồng nhất giao diện với 3 màn cũ. | `app/package.json`, `evidence/03-lich-theo-phong-sen.png` |
| 5 | Không hardcode phòng hoặc lịch ở frontend; luôn tải từ `/api/rooms` và `/api/bookings`. | Đạt | Kiểm tra `src/RoomSchedule.jsx` gọi `fetch('/api/rooms')` và `fetch('/api/bookings?roomId=...')`; sau khi tạo/hủy lịch trên UI, dữ liệu cập nhật ngay theo DB thật. | `app/src/RoomSchedule.jsx`, `evidence/02-dat-phong.png`, `evidence/03-lich-theo-phong-sen.png` |
| 6 | Màn "Lịch theo phòng" hiển thị đủ nội dung cuộc họp, người đặt (`owner`) và ngày giờ theo phòng đang chọn. | Đạt | Bấm lần lượt **Phòng Sen** (thấy `Họp nhóm tuần` / `Người đặt: Nam`, `Review sprint` / `Người đặt: Nam`) và **Phòng Trúc** (thấy `Phỏng vấn` / `Người đặt: Hà`). | `evidence/03-lich-theo-phong-sen.png`, `evidence/04-lich-theo-phong-truc.png` |
| 7 | Màn "Lịch theo phòng" chỉ để xem: không có nút sửa, đổi giờ, hủy lịch hay đặt phòng trên danh sách lịch. | Đạt | Kiểm tra DOM trong `.booking-list` và `.empty-state` trên màn **Lịch theo phòng**: `0` nút hành động (chỉ có thanh chọn phòng ở trên). | `evidence/03-lich-theo-phong-sen.png`, `evidence/04-lich-theo-phong-truc.png`, `evidence/06-lich-theo-phong-rong.png` |
| 8 | Khi phòng đang chọn không có lịch chưa hủy, hiển thị lời nhắn rõ ràng trong khung `.empty-state`. | Đạt | Sau khi hủy lịch duy nhất của **Phòng Mai**, bấm chọn **Phòng Mai** ở màn **Lịch theo phòng** → hiện khung `.empty-state` với lời nhắn `"Phòng Mai hiện chưa có lịch đặt nào."`. | `evidence/06-lich-theo-phong-rong.png` |
| 9 | Giữ nguyên hành vi 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) và không sửa phá vỡ API/SQLite. | Đạt | Mở lại cả 3 màn cũ: **Phòng họp** hiện đủ 3 phòng và bấm **Đặt phòng này** chọn sẵn phòng; **Đặt phòng** tạo lịch thành công; **Lịch của tôi** hiện đủ lịch của Nam và hủy lịch thành công. | `evidence/01-phong-hop.png`, `evidence/02-dat-phong.png`, `evidence/05-lich-cua-toi.png` |
| 10 | Chạy `npm run build` không lỗi và kiểm tra màn mới cùng 3 màn cũ. | Đạt | Chạy `npm run build` trả về exit code `0`; kiểm thử trình duyệt cả 4 màn với `0` lỗi console. | `evidence/01-phong-hop.png` đến `evidence/06-lich-theo-phong-rong.png` |

## 4. Kiểm tra 3 màn cũ & Danh sách ảnh minh chứng (`evidence/`)

- **Phòng họp:** Hiện đủ 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`) cùng sức chứa, bấm **Đặt phòng này** chuyển đúng sang màn đặt phòng → ![Phòng họp](evidence/01-phong-hop.png)
- **Đặt phòng:** Chọn sẵn `Phòng Sen`, nhập `"Review sprint"` (`2026-12-14`, `10:30–11:30`), bấm **Đặt phòng** hiện `"Đã đặt phòng"` → ![Đặt phòng](evidence/02-dat-phong.png)
- **Lịch theo phòng (Phòng Sen – nhiều lịch xếp theo giờ):** Hiện 2 lịch chưa hủy, chỉ xem → ![Lịch theo phòng Sen](evidence/03-lich-theo-phong-sen.png)
- **Lịch theo phòng (Phòng Trúc – lịch người đặt khác):** Hiện lịch `"Phỏng vấn"` của `Hà`, chỉ xem → ![Lịch theo phòng Trúc](evidence/04-lich-theo-phong-truc.png)
- **Lịch của tôi:** Hiện lịch của `Nam`, bấm **Hủy lịch** → **Chắc chắn hủy** lịch `"Demo cho khách"` thành công → ![Lịch của tôi](evidence/05-lich-cua-toi.png)
- **Lịch theo phòng (Phòng Mai – trạng thái rỗng sau khi hủy):** Không hiện lịch đã hủy, hiển thị lời nhắn rõ ràng trong `.empty-state` → ![Lịch theo phòng rỗng](evidence/06-lich-theo-phong-rong.png)
