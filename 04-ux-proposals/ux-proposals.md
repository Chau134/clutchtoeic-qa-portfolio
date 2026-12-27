# Đề xuất Cải tiến Sản phẩm & UX (UX Proposals)

> Tài liệu ghi nhận các đề xuất cải tiến trải nghiệm người dùng trên `https://www.clutchtoeic.io.vn/` từ góc độ người học thật và kiểm thử viên (QA).

---

### [UX-001] Hiển thị trạng thái đã làm & nút "Xem lại đáp án" ngay tại trang chọn Part của từng đề
- **Mức độ ưu tiên**: `High`
- **Vấn đề người dùng gặp phải (Pain point)**:
  Sau khi làm và nộp một số Part của đề, qua ngày hôm sau người học vào lại kho đề để xem lại bài nhưng chỉ thấy giao diện chọn làm bài mới. Muốn xem lại đáp án cũ, người dùng phải tự nhớ đi ra mục **Tiến độ (`/history`)** rồi dò lại tên đề trong danh sách dài — dễ gây hiểu nhầm là hệ thống không lưu đáp án.
- **Đề xuất giải pháp (Proposal)**:
  Ngay tại giao diện chọn Part của mỗi đề, hiển thị trạng thái từng Part:
  - **Đã làm**: hiện điểm thô gần nhất + nút **`Xem lại / Đáp án`** và **`Làm lại`**.
  - **Đang làm dở**: hiện nút **`Làm tiếp`**.
  - **Chưa làm**: hiện nút **`Bắt đầu`**.
- **Giá trị mang lại (Impact)**:
  Giúp người học dễ dàng ôn lại bài cũ ngay đúng ngữ cảnh của đề, giảm sự bối rối cho người dùng mới.
- **Trạng thái**: `Fail Retest / Cần Reopen (2026-12-27)` (GitHub Issue #14 — Đã kiểm tra sau đăng nhập trên `/exams` và modal `Chọn bài luyện` của `ETS 2027 · Test 01` & `Test 02`: mới chỉ có nút `Tiếp tục` cho phần đang làm dở, chưa hiện trạng thái các Part đã nộp và chưa có nút `Xem lại đáp án` / `Xem kết quả` tại chỗ).
- **Bằng chứng**: *(Có thể chụp ảnh màn hình chọn đề hiện tại để minh họa việc thiếu nút xem lại lịch sử của đề đó)*.

---

### [UX-002] Nâng cấp thanh điều hướng Part cố định (`sticky`) trên trang làm thử công khai `/ets-2027-test-1`
- **Mức độ ưu tiên**: `High`
- **Phạm vi**: Trang làm thử công khai (`https://www.clutchtoeic.io.vn/ets-2027-test-1`). *(Phòng luyện thi sau khi đăng nhập đã có giao diện gọn đẹp).*
- **Vấn đề người dùng gặp phải (Pain point)**:
  Khi cuộn qua 200 câu trên `/ets-2027-test-1`, cả 7 nút `Part 1`–`Part 7` trông giống hệt nhau (không biết đang đứng ở Part nào), thiếu bộ đếm tiến độ (`0/200`) và nút `Lên đầu trang`; trên Mobile `390x844`, thanh header + thanh Part sticky chiếm khá nhiều chiều cao màn hình.
- **Đề xuất giải pháp (Proposal — Yêu cầu cụ thể cho Dev)**:
  - **Tô sáng / gạch chân tự động** nút Part đang đứng khi người dùng cuộn trang (`IntersectionObserver`).
  - **Thêm bộ đếm tiến độ** (VD: `12/200 đã chọn`) và nút **`Lên đầu`** ngay trên thanh sticky.
  - **Thu gọn chiều cao trên Mobile (`390x844`)**: Cho thanh `Part 1..7` thành 1 hàng cuộn ngang mỏng (chiều cao ~`36–40px`) hoặc tự ẩn thanh Header chính khi cuộn xuống đọc đề, để chừa diện tích hiển thị câu hỏi.
- **Giá trị mang lại (Impact)**: Tăng định hướng và diện tích đọc đề trên điện thoại khi làm trang 200 câu.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #15 — Đã có gạch chân Part theo cuộn, bộ đếm `0/200`, `Lên đầu`, `Xóa lựa chọn`, bản Mobile 1 hàng `1`–`7`)
- **Bằng chứng**: `evidence/UX-002-sticky-bar-mobile-a.png`, `evidence/UX-002-sticky-bar-mobile-b.png`

---

### [UX-003] Nâng cấp trình phát Audio & Transcript cho Part 3 & Part 4 trên `/ets-2027-test-1`
- **Mức độ ưu tiên**: `High`
- **Phạm vi**: Trang làm thử công khai (`https://www.clutchtoeic.io.vn/ets-2027-test-1`) — Part 3 & Part 4.
- **Vấn đề người dùng gặp phải (Pain point)**:
  Part 3 & Part 4 đang dùng `<audio controls>` mặc định của trình duyệt: nút chỉnh tốc độ phát bị giấu trong menu `⋮`, không có nút lùi `-5s` (kéo thanh tua trên Mobile rất khó chính xác), và chưa có transcript thu gọn để tự đối chiếu sau khi nghe.
- **Đề xuất giải pháp (Proposal — Yêu cầu cụ thể cho Dev)**:
  - Thêm nút **`-5s`** (tua lùi 5 giây) cạnh thanh phát audio.
  - Thêm nút chọn **tốc độ phát nhanh** (`1x` / `1.25x` / `1.5x`) hiển thị trực tiếp bên ngoài (không giấu trong menu `⋮`).
  - Thêm mục thu gọn **`Xem transcript`** (`<details>`) ngay dưới audio của từng đoạn hội thoại/bài nói.
- **Giá trị mang lại (Impact)**: Hỗ trợ tự học Listening và luyện nghe chép chính tả thuận tiện hơn hẳn trên cả Desktop và Mobile.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #16 — Đã có nút `-5s`, tốc độ `0.5x–2x` và `Xem transcript`)

---

### [UX-004] Đồng bộ nút `Ẩn/Hiện đáp án` với `Transcript` & `Bản dịch` cho tất cả Part 1–7
- **Mức độ ưu tiên**: `High`
- **Phạm vi**: Màn hình **Chữa bài** sau khi nộp bài (áp dụng cho **tất cả Part 1–7**).
- **Vấn đề người dùng gặp phải (Pain point)**:
  Hiện tại đã có nút `Ẩn đáp án` / `Hiện đáp án` và đã đưa `Văn bản` / `Bản dịch` sang cột trái cho Part 7, nhưng **hai phần này chưa đồng bộ với nhau**:
  - Khi bấm **tắt đáp án** (trạng thái hiện chữ `Hiện đáp án`), cột phải chỉ giữ lại đáp án đã chọn/bỏ trống, nhưng cột trái vẫn mở sẵn **`▼ Bản dịch` tiếng Việt** (Part 6–7) hoặc **`Transcript`** (Part 1–4), làm lộ nội dung khi người học muốn tự nghe/tự đọc lại từ đầu.
- **Đề xuất giải pháp (Proposal — Yêu cầu cụ thể cho Dev)**:
  - **Khi ở chế độ Ẩn đáp án**: Ẩn đồng bộ cả màu đáp án đúng/sai, **`Transcript` (Part 1–4)**, **`Bản dịch` (Part 6–7)** và **`Giải thích`** — chỉ giữ nguyên đề gốc + lựa chọn đã chọn (hoặc bỏ trống).
  - **Khi bấm Hiện đáp án**: Mở đồng thời cả đáp án đúng/sai + `Transcript` + `Bản dịch` + `Giải thích`.
- **Giá trị mang lại (Impact)**: Giúp người học thực sự tự kiểm tra lại được cả Listening và Reading trước khi xem lời giải.
- **Trạng thái**: `Fail Retest / Cần Reopen (2026-12-27)` (GitHub Issue #17)
- **Bằng chứng**: *(3 ảnh chụp màn hình Chữa bài ở chế độ Ẩn/Hiện đáp án)*.

---

### [UX-005] Cho phép gom nhóm lịch sử theo từng Đề thi trên trang Tiến độ (`/history`)
- **Mức độ ưu tiên**: `High`
- **Phạm vi**: Trang **Tiến độ (`/history`)**.
- **Vấn đề người dùng gặp phải (Pain point)**:
  Hiện tại `/history` chỉ liệt kê phẳng theo từng ngày (`Hôm nay`, `25/12/2026`...), mỗi lượt làm 1 Part là 1 dòng riêng. Khi người học luyện nhiều Part lẻ của nhiều đề khác nhau (VD: `ETS 2027 · Test 01` làm Part 2, Part 6, Part 7 ở nhiều ngày khác nhau), danh sách bị kéo rất dài, lặp đi lặp lại ảnh bìa và khó theo dõi xem mình đã hoàn thành bao nhiêu phần của từng bộ đề.
- **Đề xuất giải pháp (Proposal — Yêu cầu cụ thể cho Dev)**:
  1. **Thêm nút chuyển chế độ xem `Theo ngày` | `Theo đề`** ở đầu trang `/history`:
     - Ở chế độ **`Theo đề`**: Gom tất cả các lượt làm của cùng 1 đề (VD: `ETS 2027 · Test 01`) vào **1 nhóm/thẻ thu gọn** (hiển thị tóm tắt số Part đã làm, ngày gần nhất; bấm mở ra để xem từng lượt Part 2, Part 6, Part 7 bên trong).
  2. **Thêm bộ lọc theo tên đề / Part** bên cạnh bộ lọc `Mọi hình thức` và ngày hiện có để tìm nhanh lại bài cũ.
- **Giá trị mang lại (Impact)**: Giúp trang `/history` gọn gàng hơn hẳn khi học dài ngày, dễ theo dõi tiến độ phủ từng bộ đề.
- **Trạng thái**: `Verified (2026-12-27)` (GitHub Issue #18 — Trang `/history` đã có nút chuyển `Theo ngày` | `Theo đề`, gom số Part đã nộp theo từng đề và thêm bộ lọc tên đề, lọc Part 1–7, loại lượt, ngày).
- **Bằng chứng**: *(Ảnh chụp màn hình `/history` bạn vừa gửi — lưu vào `evidence/UX-005-history-grouping.png`)*.

---

### [UX-006] Giảm rối màn hình Chữa bài (thu gọn thanh công cụ, thu gọn lời giải phụ, sửa cột trái trống ở Part 2 & nút `← Tiến độ`)
- **Mức độ ưu tiên**: `High`
- **Phạm vi**: Màn hình **Chữa bài** (`/practice/:id` & `/exam/:id` sau khi nộp bài, Part 1–7).
- **Vấn đề người dùng gặp phải (Pain point)**:
  1. **Thanh công cụ trên đầu cột phải quá dày (~140–150px)**: Có tới 3 hàng (`Chữa bài / Nhóm có lỗi` + thanh `Tiêu chuẩn | Vintage` + thanh `Mở sổ ôn → | Thử lại`), đẩy câu hỏi xuống sát mép dưới.
  2. **Quá tải thông tin khi hiện đáp án**: Cả `Lời giải AI`, `Vì sao chọn...`, `Cách giải và từng lựa chọn`, và `Dịch nghĩa và từ vựng` đều tự bung mở sẵn cùng lúc, khiến người học bị rối mắt khi lướt nhanh.
  3. **Part 2 bị trống 90% cột trái**: Cột trái vẫn hiện tiêu đề `Hỏi đáp · Câu 7` nhưng trống trơn hoàn toàn, trong khi mọi nội dung (cả `Transcript`) lại dồn hết sang cột phải.
  4. **Nút `← Kho đề` ở góc trên trái chưa hợp lý**: Khi mở bài từ trang **Tiến độ (`/history`)**, bấm quay lại vẫn bị nhảy về `/` (`Kho đề`) thay vì quay lại `/history`.
- **Đề xuất giải pháp (Proposal — Yêu cầu cụ thể cho Dev)**:
  1. **Thu gọn đầu cột phải**: Gộp các nút điều khiển (`Tiêu chuẩn | Vintage`, `Ẩn/Hiện đáp án`, `Nhóm có lỗi`, `Mở sổ ôn`, `Thử lại`) thành **1–2 hàng gọn nhẹ** để nhường chỗ cho câu hỏi.
  2. **Thu gọn mặc định phần giải thích phụ**: Khi hiện đáp án, mặc định chỉ mở **Đáp án đúng/sai + tóm tắt `Vì sao chọn...`**; còn `Cách giải từng lựa chọn`, `Dịch nghĩa và từ vựng`, `Ghi chú`, `Báo lỗi` nên **đóng gọn (`▶`)** để ai cần mới bấm mở.
  3. **Sửa bố cục Part 2**: Chuyển Part 2 sang **1 cột giữa** gọn gàng như Part 5, hoặc đưa `Transcript + Dịch nghĩa` sang cột trái cho cân xứng.
  4. **Sửa nút quay lại trên Header**: Nếu người dùng mở bài từ `/history` thì hiển thị **`← Tiến độ`** (quay về `/history`) tương tự như cách đã làm cho `← Sổ ôn`.
- **Giá trị mang lại (Impact)**: Màn hình Chữa bài thoáng, tập trung đúng vào câu hỏi và sửa dứt điểm lỗi trống cột trái ở Part 2.
- **Trạng thái**: `Proposed (GitHub Issue #19)`
- **Bằng chứng**: *(2 ảnh chụp màn hình Chữa bài Part 2 vừa gửi)*.
