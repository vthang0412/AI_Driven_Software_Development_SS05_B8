# AGENTS.md — starter-booking-app

## Phạm vi & Quy tắc làm việc
- **Mục tiêu:** Hiển thị số lịch chưa hủy trong ngày trên màn **Phòng họp** (`src/Rooms.jsx`).
- **Quy tắc nghiệp vụ:**
  - Có ô chọn ngày trên màn Phòng họp, mặc định `2026-12-14`.
  - Mỗi thẻ phòng hiển thị số lịch chưa hủy (`cancelled_at IS NULL`) của ngày đã chọn, kể cả `0` (`N lịch hôm nay`).
  - Dữ liệu lấy từ API thật (`/api/rooms` và `/api/bookings`), không hardcode.
- **Phần không được đụng:**
  - Không thêm ảnh, bộ lọc khác hay tính năng mới ngoài yêu cầu.
  - Không sửa `src/BookingForm.jsx` và `src/MyBookings.jsx`.
