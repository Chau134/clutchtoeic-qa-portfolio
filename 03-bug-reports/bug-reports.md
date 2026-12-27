# Nhật ký Báo cáo Lỗi (Bug Reports)

> **Quy tắc ghi nhận:** Không đính kèm nội dung câu hỏi/đáp án bản quyền hoặc thông tin cá nhân người dùng thật. Nếu cần ảnh chụp màn hình, hãy che phần nội dung nhạy cảm.

---

### [BUG-001] `tools/qa/check.py` fail do route `POST /api/visit` chưa khai báo trong `docs/openapi.yaml`
- **Mức độ (Severity)**: `Major` | **Ưu tiên**: `P1` | **Phân loại**: `Backend / CI`
- **Môi trường**: Local repo (`main` @ `cd4c1d1`) | CI (`check.yml`)
- **Các bước tái hiện**:
  1. Pull nhánh `main` mới nhất (`cd4c1d1`).
  2. Chạy `python tools/qa/check.py` tại thư mục gốc.
- **Kết quả thực tế**: Lệnh thất bại với `AssertionError: ({('POST', '/api/visit')}, set())`.
- **Kết quả mong đợi**: Tất cả route trong `backend/*.go` khớp 100% với `docs/openapi.yaml` để `check.py` và GitHub Actions CI pass.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #5 — Closed; `python tools/qa/check.py` pass: `51 routes and 76 destinations`)
- **Bằng chứng**: Log terminal `AssertionError: ({('POST', '/api/visit')}, set())` tại `tools/qa/check.py:15`.

---

### [BUG-002] Câu 138, 139, 142, 146 (Part 6) hiển thị prompt `"<N>. <N>"` thay vì `"<N>. Điền vào chỗ trống"`
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Data / ETL`
- **Môi trường**: Production (`https://www.clutchtoeic.io.vn/ets-2027-test-1`) | Desktop `1280x800` & Mobile `390x844`
- **Các bước tái hiện**:
  1. Mở `https://www.clutchtoeic.io.vn/ets-2027-test-1`.
  2. Cuộn xuống Part 6 (câu 131–146).
- **Kết quả thực tế**: Các câu 138, 139, 142, 146 hiển thị `"138. 138"`, `"139. 139"`, `"142. 142"`, `"146. 146"`.
- **Nguyên nhân gốc**: Trong `ets-2027-test-1.json`, `prompt_text` của 4 câu này bị gán chuỗi số câu thay vì `null`.
- **Kết quả mong đợi**: Chuẩn hóa `prompt_text` về `null` để hiển thị `"<N>. Điền vào chỗ trống"` đồng nhất.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #7 — Closed; câu 138, 139, 142, 146 đã hiển thị `<N>. Điền vào chỗ trống`)
- **Bằng chứng**: `evidence/BUG-002-p6-q146.png`

---

### [BUG-003] Trang `/login` hiển thị thanh điều hướng của tài khoản đã đăng nhập
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Frontend / Navigation`
- **Môi trường**: Production (`https://www.clutchtoeic.io.vn/login`) | Desktop `1280x800` & Mobile `390x844`
- **Các bước tái hiện**:
  1. Mở trình duyệt ở trạng thái chưa đăng nhập.
  2. Truy cập `https://www.clutchtoeic.io.vn/login` (hoặc truy cập `/exams`, `/history` để tự chuyển hướng về `/login`).
- **Kết quả thực tế**: Header vẫn hiển thị menu của người dùng đã đăng nhập (`Luyện đề`, `Thi thử`, `Điền từ`, `Học`, `Tổng quan`, `Hộ chiếu`, `Ôn sai`, `Tiến độ`, `Đề đã lưu 0`), bấm vào các mục này lại bị chuyển hướng ngược về `/login`.
- **Kết quả mong đợi**: Trang `/login` khi chưa đăng nhập nên hiển thị menu công khai (`Trang chủ`, `Giới thiệu`, `Chính sách bảo mật`, `Điều khoản`) giống trang `/`.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #6 — Closed; `/login` đã dùng menu công khai trên Desktop & Mobile)
- **Bằng chứng**: `evidence/BUG-003-login-header.png`

---

### [BUG-004] Lỗi nhỏ về Accessibility (thiếu `id/name` input) và `alt` text ảnh câu 1
- **Mức độ (Severity)**: `Trivial/Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Frontend / Accessibility`
- **Môi trường**: Production (`clutchtoeic.io.vn`) | Chrome Desktop
- **Chi tiết**:
  1. Tại `/tu-vung-toeic-list-2`: Ô tìm kiếm `Tìm từ` thiếu thuộc tính `id` hoặc `name` (Chrome DevTools Issues cảnh báo 2 lỗi form field).
  2. Tại `/ets-2027-test-1` (Part 1, câu 1): Thuộc tính `alt` của ảnh câu 1 đang ghi `"Tư liệu 2 cho nhóm câu bắt đầu từ câu 1. Mở ảnh lớn"`.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #8 — Closed; hết cảnh báo DevTools & `alt` ảnh câu 1 thành `"Tư liệu 1..."`)

---

### [BUG-005] Chưa có trang 404 tùy chỉnh — trả về trang lỗi 404 thô của trình duyệt
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Frontend / Routing`
- **Môi trường**: Production (`clutchtoeic.io.vn`) | Desktop `1280x800` & Mobile `390x844`
- **Các bước tái hiện**:
  1. Truy cập trực tiếp các đường dẫn chưa hỗ trợ hoặc sai URL như `/khong-ton-tai`, `/tu-vung-toeic`, `/tu-vung-toeic-list-3`..`list-9`, `/ybm-toeic-2025-test-2`.
- **Kết quả thực tế**: Máy chủ trả về HTTP 404 kèm màn hình lỗi thô của trình duyệt (`HTTP ERROR 404`), không có nút quay về trang chủ.
- **Kết quả mong đợi**: Hiển thị trang 404 thân thiện của Clutch TOEIC (có nút quay về `/`), hoặc chuyển hướng về `/login` nếu đường dẫn yêu cầu đăng nhập.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #9 — Closed; `/404.html` hiển thị "Không tìm thấy trang" + "Về trang chủ →")

---

### [BUG-006] Độ tương phản màu chữ mô tả mục Ngữ pháp chưa đạt chuẩn WCAG AA (`4.4:1`)
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Frontend / Accessibility`
- **Môi trường**: Production (`https://www.clutchtoeic.io.vn/learn?view=hub`) | Desktop `1280x800` & Mobile `390x844`
- **Các bước tái hiện**:
  1. Mở `https://www.clutchtoeic.io.vn/learn?view=hub`.
  2. Kiểm tra đoạn mô tả ở mục Ngữ pháp (`"Học theo chuyên đề với lý thuyết, video và bài tập..."`) bằng Lighthouse Accessibility.
- **Kết quả thực tế**: Màu chữ `#66715f` trên nền `#f5eddc` (cỡ `14px`) có độ tương phản `4.4:1` (fail `color-contrast`, điểm Accessibility 96).
- **Kết quả mong đợi**: Độ tương phản >= `4.5:1` theo chuẩn WCAG AA cho chữ thường.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #10 — Closed; Lighthouse Accessibility 100/100)

---

### [BUG-007] Vùng chạm (touch target) của radio đáp án trên Mobile nhỏ hơn chuẩn (`22.4px` < `24px`)
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Frontend / Mobile UX`
- **Môi trường**: Production (`https://www.clutchtoeic.io.vn/ets-2027-test-1#part-7`) | Mobile `390x844`
- **Các bước tái hiện**:
  1. Mở `/ets-2027-test-1#part-7` trên màn hình Mobile `390x844`.
  2. Chạy Lighthouse Accessibility.
- **Kết quả thực tế**: Ô `<input type="radio">` kích thước `13px x 13px` và vùng chạm an toàn `22.4px` (fail `target-size`).
- **Kết quả mong đợi**: Vùng chạm an toàn >= `24px x 24px` để người dùng điện thoại bấm chọn đáp án thoải mái, không bấm nhầm.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #11 — Closed; Lighthouse Accessibility 100/100 trên Mobile 390x844)

---

### [BUG-008] Lỗi chính tả `"digitial"` trong câu ví dụ từ `upgrade` (Vocabulary List 2)
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Data / Content`
- **Môi trường**: Production (`https://www.clutchtoeic.io.vn/tu-vung-toeic-list-2`) | Mọi thiết bị
- **Các bước tái hiện**:
  1. Mở `/tu-vung-toeic-list-2`, tìm từ `upgrade`.
  2. Đọc câu ví dụ số 3.
- **Kết quả thực tế**: *"They have not yet upgraded to fully **digitial** technology."*
- **Kết quả mong đợi**: *"They have not yet upgraded to fully **digital** technology."*
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #12 — Closed; đã sửa thành `"digital"`)

---

### [BUG-009] Đáp án đang chọn trên trang làm thử công khai `/ets-2027-test-1` bị mất sạch khi F5
- **Mức độ (Severity)**: `Minor` | **Ưu tiên**: `P2` | **Phân loại**: `Frontend / State (Trang làm thử công khai)`
- **Môi trường**: Production — **Trang làm thử công khai** (`https://www.clutchtoeic.io.vn/ets-2027-test-1`, **chưa đăng nhập**) | Desktop `1280x800` & Mobile `390x844`
- **Lưu ý phạm vi**: Phòng luyện thi sau khi đăng nhập (`/practice/...`) đã lưu server nên không bị lỗi này; lỗi này chỉ xảy ra trên trang làm thử công khai `/ets-2027-test-1`.
- **Các bước tái hiện**:
  1. Mở trang làm thử công khai `https://www.clutchtoeic.io.vn/ets-2027-test-1`.
  2. Chọn đáp án một số câu.
  3. Nhấn F5 (tải lại trang).
- **Kết quả thực tế**: Toàn bộ đáp án đang chọn bị xóa trắng (chỉ giữ trong RAM). Với trang làm thử 200 câu, lỡ tay F5 hoặc bị trình duyệt mobile reload tab là mất hết bài.
- **Kết quả mong đợi**: Lưu tạm đáp án vào `sessionStorage` hoặc `localStorage` kèm nút **"Xóa lựa chọn"** rõ ràng.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #13 — Closed; giữ đáp án qua F5 + nút "Xóa lựa chọn")
- **Bằng chứng**: `evidence/UX-002-sticky-bar-mobile-a.png`, `evidence/UX-002-sticky-bar-mobile-b.png` *(nếu dùng chung minh họa trước/sau F5)*.
