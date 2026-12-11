# AI Log — starter-booking-app

## 1. Bối cảnh & Yêu cầu
Thêm bộ chọn ngày (mặc định `2026-12-14`) và nhãn số lịch chưa hủy trong ngày (`N lịch hôm nay`) trên màn **Phòng họp**.

## 2. Thay đổi đã thực hiện
- `src/Rooms.jsx`:
  - Thêm state `selectedDate` mặc định `'2026-12-14'` và ô `<input type="date" />`.
  - Gọi song song `/api/rooms` và `/api/bookings` (endpoint đã lọc `cancelled_at IS NULL`).
  - Đếm số lịch theo `roomId` khớp `selectedDate` và hiển thị `<p className="room-bookings-count">{bookingCounts[room.id] || 0} lịch hôm nay</p>` trên mỗi thẻ phòng (kể cả `0`).

## 3. Kiểm tra & Đối chiếu
- `npm run show:bookings`:
  - `2026-12-14`: Phòng 1 = `1`, Phòng 2 = `1`, Phòng 3 = `0`.
  - `2026-12-15`: Phòng 1 = `0`, Phòng 2 = `0`, Phòng 3 = `1`.
- Thử nghiệm hủy lịch `id = 1` (Phòng 1, `2026-12-14`) → Phòng 1 giảm về `0`.
- Thử nghiệm đặt thêm 1 lịch cho Phòng 3 ngày `2026-12-14` → Phòng 3 tăng lên `1`.
- Đã khôi phục lại dữ liệu mẫu ban đầu trong `server/data.db`.
