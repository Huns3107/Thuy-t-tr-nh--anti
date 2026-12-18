# Biên bản review bản thuyết trình Google Antigravity

- **Ngày review:** 18/12/2026
- **File được review:** `thuyet-trinh-google-antigravity.html` (13 slide, 1 file HTML tự chứa)
- **Nguồn đối chiếu nội dung:** `bao-cao-ai-agent-antigravity-v3.md`
- **Quy tắc áp dụng:** `AGENTS.md`
- **Môi trường kiểm thử:** Google Chrome (chế độ headless) qua DevTools Protocol, viewport 16:9 `1280×720`; kiểm tra thêm một số kích thước 16:9 khác (`1366×768`, `1440×810`, `1600×900`, `1920×1080`).
- **Trạng thái:** Đạt phần lớn yêu cầu, **cần xử lý 3 lỗi mức Cao trước khi trình chiếu**. Không có file nguồn nào bị chỉnh sửa trong quá trình review.

---

## 1. Tóm tắt điều hành

| Hạng mục | Kết quả |
| --- | --- |
| Đóng gói 1 file, chạy offline | Đạt — chỉ có 1 request `file:///...html`, không gọi CDN/ảnh/font ngoài |
| Bảng màu 3 màu cố định | Đạt ở mã nguồn (chỉ có 3 mã hex) nhưng **lỗi hiển thị emoji vàng** ở slide 10 |
| Khoảng trống tối thiểu 30–40% | Đạt — đo trên ảnh chụp khi mở hết bước: nền trống **71,1–94,4%** |
| Không tràn chữ / chồng lấp | Đạt phần nội dung; **thanh điều khiển dưới chồng lên nội dung slide 9 và 11** ở 1280×720 |
| Hiện ý chính từng nhịp | Đạt — đủ 40 nhịp `→` đi hết 13 slide, đúng thứ tự bước |
| Phím điều hướng | Đạt với `→`, `←`, `Home`, `End`, `G`, `Esc`; **`→` bị kẹt khi một nút HUD đang giữ focus** |
| Fullscreen (`F`) | Chưa xác nhận được trong môi trường headless (`requestFullscreen` trả `not granted`) — cần thử thủ công trên trình duyệt thật |
| Lỗi console / ID trùng | Không có |
| Đối chiếu nội dung với báo cáo | Khớp phần lớn; có 1 trích dẫn sai nguyên văn, 1 đường dẫn menu thiếu bước và 1 nhận định vượt quá nguồn |

**Số lượng phát hiện:** 3 mức Cao, 3 mức Trung bình, 7 mức Thấp/cải thiện/ghi chú.

| Mã | Mức | Nội dung ngắn |
| --- | --- | --- |
| R-01 | Cao | HUD che viền/nền cuối nội dung slide 9 và 11 ở 1280×720 |
| R-02 | Cao | `ArrowRight` bị bỏ qua khi nút điều hướng đang giữ focus |
| R-03 | Cao | Emoji thư mục vàng trên slide 10 vi phạm quy tắc 3 màu |
| R-04 | Trung bình | Trích dẫn slide 13 thiếu chữ “hỗ trợ” so với nguyên văn |
| R-05 | Trung bình | Slide 5 thiếu `Interface Layout` và `Next / Create` trong hướng dẫn |
| R-06 | Trung bình | Slide 10 ghi “Nạp tự động ✓” không có trong báo cáo nguồn |
| R-07 | Thấp | Vài diễn đạt thêm chưa bám sát nguồn (slide 2, slide 11) |
| R-08 | Thấp–cải thiện | Mục tương tác slide 6 chỉ dùng chuột, không truy cập được bằng bàn phím |
| R-09 | Thấp–cải thiện | Hộp thoại Tổng quan không giữ focus; `Tab` lọt ra nút HUD phía sau |
| R-10 | Thấp | 4 icon SVG trang trí slide 5 thiếu `aria-hidden`/nhãn |
| R-11 | Thấp–cải thiện | Chữ trong sơ đồ slide 6 (10–11px) và gợi ý slide 1 (11,7px) khá nhỏ khi chiếu |
| R-12 | Ghi chú | Chế độ Tổng quan (G) chỉ là lưới tiêu đề, không phải ảnh thu nhỏ slide |
| R-13 | Thấp | Một vài chi tiết trong báo cáo nguồn chưa được đưa lên slide (không sai, chỉ thiếu) |

---

## 2. Phát hiện chi tiết

### 2.1. Nhóm mức Cao (nên sửa trước khi trình chiếu)

#### R-01 — Thanh điều khiển dưới che nội dung slide 9 và 11

- **Vị trí:** `.slide` (padding dòng 78), `.hud` (dòng 483–493), nội dung slide 9 (dòng 1093–1127) và slide 11 (dòng 1189–1206).
- **Bằng chứng đo ở 1280×720:**
  - HUD bắt đầu từ `y = 665px` (cao 37px, đáy `702px`).
  - Vùng nội dung an toàn của slide kết thúc ở `720 − 76 = 644px`.
  - **Slide 9:** `.slide-body` kéo dài tới `y = 682,6px` (vượt đệm đáy **38,6px**); callout cuối có đáy `674,6px` → bị HUD che mất **~9,6px**.
  - **Slide 11:** `.slide-body` kéo dài tới `y = 681,5px` (vượt đệm đáy **37,5px**); thẻ thứ 4 có đáy `673,5px` → bị HUD che mất **~8,5px**.
- **Ảnh hưởng:** Hiện chưa che chữ nhưng HUD đè lên viền/nền callout (slide 9) và thẻ “Skills” (slide 11), phá vỡ khoảng đệm dưới và rất dễ che chữ nếu phông thay thế rộng hơn. Ở 1366×768 vẫn còn chồng lấn nhẹ; từ 1600×900 trở lên (scale ≥ 1,25) thì đáy callout ~843px nằm trên mép HUD 845px nên hết chồng.
- **Đề xuất:** giảm chiều cao nội dung slide 9/11 (padding thẻ, `gap`, cỡ chữ callout) để `.slide-body` kết thúc ≤ 644px; đồng thời tăng vùng chừa đáy hoặc đưa HUD vào trong `.deck-stage` để HUD co giãn cùng slide.

#### R-02 — Phím `→` bị bỏ qua khi nút điều hướng đang giữ focus

- **Vị trí:** dòng 1498 trong `keydown`:
  ```js
  if (e.target.closest('button, .zone-item, .svg-zone')) return;
  ```
- **Tái hiện thực tế:** dùng chuột thật bấm nút “Tiếp →” một lần → nút nhận focus, chuyển sang slide 2 bước 1 → nhấn `ArrowRight`: không có thay đổi (vẫn slide 2, bước 1). `Space`/`Enter` vẫn kích hoạt nút nên vẫn tiến được, nhưng người dùng quen bấm `→` sẽ tưởng bị lỗi.
- **Ảnh hưởng:** xảy ra sau khi bấm bất kỳ nút nào trong HUD (`Trước`, `Tiếp`, `Tổng quan`, `Toàn màn hình`). Phím `←` không bị chặn nên hành vi không đối xứng.
- **Đề xuất:** bỏ `button` khỏi điều kiện chặn phím mũi tên, hoặc gọi `blur()` sau khi xử lý click nút; chỉ chặn phím khi focus đang ở phần tử nhập liệu thực sự.

#### R-03 — Emoji thư mục vàng trên slide 10 phá bảng 3 màu

- **Vị trí:** dòng 1159: `<text ...>📁 my-project/</text>`.
- **Bằng chứng:** ảnh chụp slide 10 cho thấy emoji thư mục hiển thị màu vàng/cam — màu thứ 4 ngoài `#F8FAFC`, `#0F172A`, `#2563EB` (quét mã hex trong CSS/SVG chỉ thấy đúng 3 mã, nhưng màu phát sinh từ glyph emoji của hệ điều hành).
- **Ảnh hưởng:** vi phạm quy tắc “chỉ dùng 3 màu cố định” trong `AGENTS.md`.
- **Đề xuất:** thay bằng icon thư mục vẽ SVG nét `#0F172A`/`#2563EB`, hoặc bỏ emoji và chỉ giữ chữ `my-project/`.

---

### 2.2. Nhóm mức Trung bình (nội dung lệch nguồn)

#### R-04 — Trích dẫn slide 13 thiếu chữ “hỗ trợ”

- **Vị trí:** dòng 1300, đặt trong dấu ngoặc kép.
- **Slide ghi:** “Giá trị của Antigravity không nằm ở số dòng mã sinh ra, mà ở khả năng hoàn thành nhiệm vụ có thể kiểm chứng.”
- **Nguồn (`bao-cao-ai-agent-antigravity-v3.md`, dòng 99):** “Giá trị của Antigravity không nằm ở số dòng mã sinh ra, mà ở khả năng **hỗ trợ** hoàn thành nhiệm vụ có thể kiểm chứng.”
- **Đề xuất:** khôi phục đúng nguyên văn (thêm “hỗ trợ”) hoặc bỏ dấu ngoặc kép nếu muốn tóm tắt.

#### R-05 — Slide 5 thiếu bước trong hướng dẫn thao tác

- **Vị trí:** dòng 886–895 (bước 4) và dòng 863–871 (bước 2).
- **Bước 4:** slide ghi `Settings > General` rồi chọn `Software Engineering`; nguồn (dòng 27) là **`Settings > General > Interface Layout`** rồi chuyển sang `Software Engineering`.
- **Bước 2:** slide ghi “Chọn tạo Project → `Add Folder` trỏ tới thư mục làm việc hoặc repo”; nguồn (dòng 25) có thêm bước **`Next / Create`**.
- **Ảnh hưởng:** người mới bắt đầu có thể không tìm thấy mục `Software Engineering` hoặc dừng ở bước chọn thư mục.
- **Đề xuất:** sửa thành `Settings > General > Interface Layout → Software Engineering`; bổ sung `Next / Create` ở bước 2 (có thể rút gọn còn “Add Folder → Next / Create”).

#### R-06 — Nhãn “Nạp tự động ✓” không có trong nguồn

- **Vị trí:** dòng 1166, sơ đồ cây thư mục slide 10: `AGENTS.md (Nạp tự động ✓)`.
- **Nguồn (dòng 76):** chỉ nêu người dùng nên đặt `AGENTS.md` ở thư mục gốc trước khi giao nhiệm vụ, sau đó **kiểm tra mục Customizations của Project để xác nhận quy tắc đã được nạp**; không khẳng định cơ chế “nạp tự động”.
- **Đề xuất:** đổi nhãn thành `AGENTS.md (đặt ở gốc dự án)` hoặc `AGENTS.md (kiểm tra tại Customizations)` để tránh gây hiểu nhầm.

---

### 2.3. Nhóm mức Thấp / cải thiện / ghi chú

#### R-07 — Vài diễn đạt thêm chưa bám sát nguồn

- **Vị trí:** slide 2 dòng 691 ghi Agent “tự kiểm tra”, trong khi nguồn (dòng 9) là “tự điều chỉnh theo phản hồi”; sơ đồ cùng slide lại ghi “4. Điều chỉnh”.
- **Vị trí:** slide 11 dòng 1196 thêm “trên toàn bộ máy” (nguồn: “dùng xuyên suốt nhiều dự án”); dòng 1204 thêm “(nạp theo ngữ cảnh khi cần)” — chi tiết không có trong báo cáo nguồn.
- **Đề xuất:** đổi “tự kiểm tra” thành “tự điều chỉnh theo phản hồi”; cân nhắc bỏ/giữ các diễn đạt thêm ở slide 11 tùy mức độ bám sát nguồn mong muốn.

#### R-08 — Mục tương tác slide 6 không dùng được bằng bàn phím

- **Vị trí:** dòng 912–931 (5 `.zone-item`), dòng 939–983 (các vùng SVG), dòng 1478–1479 (chỉ gắn `click`).
- **Bằng chứng:** các `.zone-item` là `<div>` không có `tabindex`, `role`; không có xử lý `Enter`/`Space`; vùng SVG `<g class="svg-zone">` cũng chỉ click chuột.
- **Đề xuất:** dùng `<button type="button">` hoặc thêm `role="button"`, `tabindex="0"`, xử lý bàn phím; giữ đồng bộ trạng thái chọn với SVG.

#### R-09 — Hộp thoại Tổng quan không quản lý focus

- **Vị trí:** dòng 1426–1448 (mở/đóng, dựng thẻ), dòng 1490–1495 (xử lý phím khi mở).
- **Bằng chứng:** mở `G` khi focus đang ở `body`, bấm `Tab` lần lượt rơi vào `btnPrev → btnNext → btnOverview` (các nút HUD nằm phía sau overlay) thay vì nút “Đóng” hoặc thẻ slide. `aria-modal="true"` đã có nhưng chưa được thực thi bằng focus trap.
- **Đề xuất:** khi mở, chuyển focus vào nút Đóng hoặc thẻ slide hiện tại; bẫy `Tab` trong `.overview`; khi đóng, trả focus về phần tử mở trước đó.

#### R-10 — Icon SVG trang trí thiếu thông tin trợ năng

- **Vị trí:** 4 `<svg>` nhỏ trên slide 5 (dòng 855–892).
- **Bằng chứng:** tổng cộng 12 SVG; 8 hình minh họa có `role="img"` + `aria-label`, 4 icon trang trí còn lại không có `aria-hidden="true"` hay nhãn.
- **Đề xuất:** thêm `aria-hidden="true" focusable="false"` cho 4 icon trang trí.

#### R-11 — Chữ nhỏ trong sơ đồ và gợi ý

- **Vị trí:** sơ đồ slide 6 (dòng 941–982) dùng nhiều nhãn `font-size` 10–11px (“Gửi”, “Files · Terminal · Browser”, “Plan”, “Walkthrough”…); gợi ý slide 1 (dòng 672) hiển thị ~11,7px; nhãn “ANTIGRAVITY” slide 3 (dòng 757) là 11px.
- **Ảnh hưởng:** khi chiếu ở phòng học/máy chiếu, chữ 10–11px khó đọc; riêng sơ đồ slide 6 là nơi dày nhãn nhất.
- **Đề xuất:** tăng nhãn SVG slide 6 lên tối thiểu 13–14px hoặc giản lược bớt chữ trong wireframe; tăng gợi ý slide 1 lên 13–14px.

#### R-12 — Chế độ Tổng quan (G) chỉ hiển thị tiêu đề

- **Vị trí:** dòng 1437–1448 (`buildOverview` chỉ tạo số thứ tự + `data-title`).
- **Ghi chú:** lưới 13 thẻ hoạt động đúng, đánh dấu slide hiện tại đúng, nhưng không phải ảnh thu nhỏ thực tế của slide. Nếu chủ ý chỉ để nhảy nhanh thì ổn; nếu muốn “xem lưới tổng quan tất cả slide” theo nghĩa trực quan thì nên cân nhắc bổ sung.

#### R-13 — Một vài chi tiết nguồn chưa đưa lên slide (không bắt buộc)

- Slide 4: chưa nhắc “cửa hàng MCP tích hợp” và hỗ trợ trên `SDK` (nguồn dòng 17, 20).
- Slide 12, nguyên tắc 4: chưa nhắc ý “trước khi chấp nhận kết quả; không chỉ dựa vào thông báo hoàn thành của tác nhân” (nguồn dòng 94).
- Slide 12, nguyên tắc 5: chưa nhắc “hoặc tệp Markdown” (nguồn dòng 95).
- **Ghi chú:** đây là các lược bớt phù hợp với slide tóm tắt, không phải lỗi sai; chỉ cân nhắc bổ sung nếu muốn bám sát báo cáo hơn.

---

## 3. Kết quả đo 13 slide (trạng thái mở hết bước, 1280×720)

Quy ước: “Đáy nội dung” là tọa độ `y` lớn nhất của phần tử hiển thị (px, tính từ mép trên slide); vùng nội dung an toàn kết thúc ở `644px` (đã trừ padding đáy 76px). “Tỷ lệ nền trống” là tỷ lệ pixel gần màu nền `#F8FAFC` trên ảnh chụp (mức tối ưu ước lượng).

| # | Slide | Số bước hiện | Nền trống | Đáy nội dung | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Tổng quan về Google Antigravity | 0 | 93,7% | 644px | Không có `data-step` |
| 2 | 1. AI Agent & Tư duy Agent-First | 3 | 82,7% | 644px | |
| 3 | 2. Google Antigravity là gì? | 3 | 89,5% | 644px | |
| 4 | 2.1. agy CLI và Giao thức MCP | 2 | 84,6% | 644px | |
| 5 | 3. Cài đặt và khởi tạo dự án | 4 | 87,8% | 644px | |
| 6 | 4.1. 5 khu vực trên Antigravity App | 0 | 85,0% | 644px | Tương tác 5 vùng, không có `data-step` |
| 7 | 4.2. Thiết lập quyền an toàn | 3 | 78,8% | 644px | |
| 8 | 4.3. Điều khiển ngữ cảnh & Phím tắt | 3 | 87,2% | 644px | |
| 9 | 4.4. 6 nhóm Slash Commands quan trọng | 6 | 71,1% | **682,6px** | Vượt đệm 38,6px; HUD che callout ~9,6px (R-01) |
| 10 | 5.1. AGENTS.md là gì và đặt ở đâu? | 3 | 92,6% | 644px | Emoji vàng (R-03), nhãn “Nạp tự động” (R-06) |
| 11 | 5.2. Phân biệt 4 tầng chỉ dẫn | 4 | 84,7% | **681,5px** | Vượt đệm 37,5px; HUD che thẻ 4 ~8,5px (R-01) |
| 12 | 6. 5 nguyên tắc hiệu quả & an toàn | 5 | 94,4% | 644px | |
| 13 | 7. Kết luận & Quy trình 5 bước | 3 | 78,2% | 644px | Trích dẫn thiếu chữ “hỗ trợ” (R-04) |

Khoảng trống nền ở trạng thái mở hết bước vẫn đạt yêu cầu tối thiểu 30–40% ở tất cả slide. Hai slide 9 và 11 là dày nhất và cũng là hai slide duy nhất tràn khỏi vùng nội dung an toàn.

---

## 4. Nhật ký kiểm thử tương tác

| Hạng mục | Kết quả | Ghi chú |
| --- | --- | --- |
| Cấu trúc file đơn, offline | Đạt | Request mạng duy nhất: chính file `file:///...html` |
| Mã màu hex trong CSS/SVG | Đạt | Chỉ có `#F8FAFC` (40 lần), `#0F172A` (81 lần), `#2563EB` (51 lần) |
| Màu hiển thị thực tế trên ảnh | **Không đạt** | Emoji thư mục vàng ở slide 10 (R-03) |
| Không lỗi console / exception | Đạt | Không ghi nhận lỗi |
| Không trùng ID | Đạt | 0 ID trùng |
| Không tràn chữ, cắt chữ | Đạt | Không phần tử nào vượt biên slide hoặc bị cắt |
| Chồng lấp nội dung với HUD | **Không đạt** | Slide 9 và 11 tại 1280×720 (R-01) |
| Thứ tự hiện bước | Đạt | Đi hết 13 slide sau 40 lần `→`; mỗi bước hiện đúng nhóm `data-step` |
| Quay lại bằng `←` | Đạt | Lùi từng bước trong slide, về slide trước thì hiện đủ bước |
| `Home` / `End` | Đạt | Về slide 1 / nhảy slide 13 kèm hiện đủ bước |
| `G` mở/đóng Tổng quan, `Esc` đóng | Đạt | 13 thẻ, đánh dấu slide hiện tại đúng, click thẻ nhảy đúng slide |
| Focus sau khi bấm nút HUD + `ArrowRight` | **Không đạt** | Đã tái hiện bằng chuột thật (R-02) |
| Tương tác 5 vùng slide 6 (chuột) | Đạt | Chọn mục nào thì class `is-selected` và highlight SVG đồng bộ mục đó |
| Tương tác 5 vùng slide 6 (bàn phím) | **Không đạt** | Không thể focus tới các mục (R-08) |
| Focus trong hộp thoại Tổng quan | **Không đạt** | `Tab` lọt ra nút HUD phía sau (R-09) |
| Hiệu ứng chuyển động | Đạt | Slide fade + translate 420ms; có animation SVG nhẹ; tôn trọng `prefers-reduced-motion` |
| Fullscreen (`F`) | Chưa xác nhận | Headless từ chối `requestFullscreen` (`not granted`); cần bấm thử thủ công trên Chrome/Edge thật |

Ghi chú thêm về hiệu ứng: trong môi trường kiểm thử có bật `prefers-reduced-motion: reduce` để đo bố cục ổn định; khi tắt giảm chuyển động, CSS ghi nhận animation `floatSlow` (4,5s), `pulseSoft` (3,2s), `dashFlow` (1,8s) và chuyển slide 0,42s — đúng tinh thần “mượt, nhẹ nhàng” trong `AGENTS.md`.

---

## 5. Nội dung đã khớp với báo cáo nguồn

Các ý chính sau đã được đối chiếu và ghi nhận đúng:

- Mốc Google giới thiệu Antigravity tháng 11/2025; định nghĩa AI Agent và Agent-First; lưu ý đây là phương pháp quy trình, không phải chuẩn kỹ thuật bắt buộc.
- Lệnh `agy`, `agy -i`, `agy -p`; MCP là chuẩn mở, hỏi xác nhận mặc định trước khi chạy; CSDL ví dụ SQLite, Neon, Supabase; tệp `mcp_config.json`.
- 4 bước cài đặt/khởi tạo (phần thiếu chi tiết đã nêu ở R-05); đủ 5 khu vực giao diện và mô tả chức năng.
- Thiết lập quyền: Request Review, sandbox, không bật Turbo, 3 câu hỏi trước khi xác nhận, quyền tối thiểu, không thử trên dự án chứa bí mật.
- Phím tắt: `Cmd/Ctrl+K`, `Cmd/Ctrl+Shift+B`, `Cmd/Ctrl+Shift+M`, `Cmd/Ctrl+I`, `Cmd/Ctrl+L`.
- 6 nhóm slash commands và đầy đủ lệnh tiêu biểu; ghi chú `/codesearch` (`/cs`, `/search`) đã bị loại khỏi CLI.
- `AGENTS.md`: hỗ trợ `AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md`; kiểm tra tại Customizations; phân biệt 4 tầng AGENTS.md / Global Rules / Prompt / Skills.
- 5 nguyên tắc sử dụng hiệu quả và an toàn; quy trình làm việc 5 bước ở phần kết luận.

---

## 6. Checklist hành động đề xuất

### Ưu tiên P0 — trước khi trình chiếu

- [ ] **R-01:** xử lý chồng lấn HUD ở slide 9 và 11 tại 1280×720 (và kiểm tra lại 1366×768).
- [ ] **R-02:** sửa phím `ArrowRight` khi nút HUD đang giữ focus; kiểm tra lại `←`, `Space`, `Enter`.
- [ ] **R-03:** thay emoji `📁` ở slide 10 bằng SVG 2 màu hoặc bỏ emoji.

### Ưu tiên P1 — nội dung

- [ ] **R-04:** khôi phục nguyên văn “hỗ trợ” trong trích dẫn slide 13.
- [ ] **R-05:** bổ sung `Interface Layout` (bước 4) và `Next / Create` (bước 2) ở slide 5.
- [ ] **R-06:** đổi nhãn “Nạp tự động ✓” ở slide 10 cho đúng nguồn.
- [ ] **R-07:** chỉnh “tự kiểm tra” → “tự điều chỉnh theo phản hồi” và rà lại các diễn đạt thêm ở slide 11.

### Ưu tiên P2 — trải nghiệm và trợ năng

- [ ] **R-08:** thêm bàn phím (`role`, `tabindex`, `Enter`/`Space`) cho các mục tương tác slide 6.
- [ ] **R-09:** quản lý focus cho hộp thoại Tổng quan (focus trap, trả focus khi đóng).
- [ ] **R-10:** thêm `aria-hidden="true"` cho 4 icon SVG trang trí slide 5.
- [ ] **R-11:** tăng cỡ chữ nhãn sơ đồ slide 6 và gợi ý slide 1.
- [ ] **R-12 / R-13:** cân nhắc nâng cấp Tổng quan thành ảnh thu nhỏ thực tế và bổ sung các chi tiết nguồn còn thiếu nếu muốn bám sát báo cáo hơn.

### Kiểm tra lại sau khi sửa

- [ ] Đo lại 13 slide ở 1280×720 và 1366×768: không còn phần tử nào chạm HUD; đáy nội dung ≤ 644px.
- [ ] Thử `F` (Fullscreen) thật trên Chrome/Edge; xác nhận vào và thoát toàn màn hình.
- [ ] Chạy lại toàn bộ 40 nhịp `→`, `←`, `Home`, `End`, `G`, `Esc` và thao tác chuột/bàn phím trên slide 6.

---

*Biên bản này chỉ ghi nhận kết quả review; các file `thuyet-trinh-google-antigravity.html`, `bao-cao-ai-agent-antigravity-v3.md` và `.docx` không bị chỉnh sửa.*
