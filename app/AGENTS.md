# Quy ước dự án (AGENTS.md)
1. Mọi màn hình và API lấy lịch chỉ trả về lịch chưa hủy (`cancelled_at IS NULL`), xếp tăng dần theo `date`, rồi `start_time`.
2. Định dạng ngày giờ trên UI phải giống `MyBookings.jsx`: `Thứ ..., DD/MM · HH:MM–HH:MM` (tiếng Việt, dấu `–`).
3. Toàn bộ nhãn, tiêu đề, lời nhắn và thông báo lỗi hiển thị bằng tiếng Việt.
4. Dùng lại biến màu và class trong `src/styles.css` (`.booking-list`, `.booking-card`, `.empty-state`, `.nav-btn`); không cài thêm thư viện ngoài.
5. Không hardcode dữ liệu phòng hoặc lịch ở frontend; luôn tải từ `/api/rooms` và `/api/bookings`.
6. Màn "Lịch theo phòng" hiển thị đủ nội dung cuộc họp, người đặt (`owner`) và ngày giờ theo phòng đang chọn.
7. Màn "Lịch theo phòng" chỉ để xem: không có nút sửa, đổi giờ, hủy lịch hay đặt phòng trên danh sách lịch.
8. Khi phòng đang chọn không có lịch chưa hủy, hiển thị lời nhắn rõ ràng trong khung `.empty-state`.
9. Giữ nguyên hành vi 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) và không sửa phá vỡ API hay bảng SQLite hiện có.
10. Trước khi kết thúc, chạy `npm run build` không lỗi và kiểm tra màn mới cùng 3 màn cũ.
