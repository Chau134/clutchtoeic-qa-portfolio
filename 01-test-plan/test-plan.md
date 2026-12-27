# Test Plan — ClutchTOEIC (`https://www.clutchtoeic.io.vn/`)

## 1. Mục tiêu kiểm thử
Đảm bảo các luồng nghiệp vụ cốt lõi trên môi trường Production (`clutchtoeic.io.vn`) và môi trường QA Local hoạt động chính xác, ổn định trên cả Desktop và Mobile (Chrome, Safari/WebKit).

## 2. Phạm vi kiểm thử (Scope)
### In-Scope (Ưu tiên kiểm thử)
1. **Luyện đề tự do (Practice Mode)**: Chọn đề `PUBLIC`, chọn từng Part (1–7) hoặc cả đề, lưu đáp án từng câu, xử lý xung đột khi mở 2 tab (`409` revision), nộp bài và xem kết quả thô.
2. **Thi thử tính giờ (Timed Mode — 120 phút)**: Kiểm tra loa trước khi thi, đếm ngược 45p Listening / 75p Reading, đánh dấu câu (flag 101–200), tự động nộp bài khi hết giờ, khôi phục trạng thái sau khi mất mạng/tải lại trang.
3. **Chữa đề & Sổ ôn (Review & Notes)**: Chữa nghe (tua lùi 5s, tốc độ, mốc A–B), lọc câu sai/trống/đã đánh dấu, hẹn ngày ôn, báo lỗi câu hỏi.
4. **Hộ chiếu & Tiến độ (Passport & History)**: Quy tắc đóng dấu (đủ 200 câu + thời gian làm bài > 60 phút), hiển thị lịch sử theo phiên/tài khoản.
5. **Tài khoản & Phân quyền (Auth)**: Đăng ký, đăng nhập, đăng xuất, Google OAuth.

### Out-of-Scope (Không nằm trong đợt này)
- Chấm điểm quy đổi thang 990 (chưa mở tính năng).
- Nội dung các đề đang khóa (chỉ kiểm tra UI hiển thị trạng thái khóa).

## 3. Môi trường & Trình duyệt
- **Desktop**: Chrome (mới nhất), WebKit/Safari.
- **Mobile**: iOS Safari (kiểm tra phát audio & layout phòng thi), Android Chrome.
- **Mạng**: Wi-Fi ổn định + mô phỏng mất mạng / mạng chậm (Offline / Slow 3G).

## 4. Tiêu chí hoàn thành (Exit Criteria)
- 100% Test Case mức ưu tiên **P0** (Critical) đều `Pass`.
- Không còn lỗi mức `Blocker` hoặc `Critical` chưa được xử lý trước khi phát hành.
