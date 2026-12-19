# AGENTS.md — Quy tắc làm việc cho AI Agent trong dự án

Tài liệu này định nghĩa các quy ước, giới hạn và tiêu chuẩn kiểm chứng dành cho mọi AI Agent làm việc tại thư mục gốc của dự án báo cáo & thuyết trình Google Antigravity.

## 1. Nguồn sự thật & Bảo toàn tài liệu gốc

- **Nguồn chuẩn nội dung:** Mọi số liệu, khái niệm, tên lệnh và quy trình trong bài thuyết trình phải bám sát [bao-cao-ai-agent-antigravity-v3.md](./bao-cao-ai-agent-antigravity-v3.md) (được trích xuất từ [bao-cao-ai-agent-antigravity-v3.docx](./bao-cao-ai-agent-antigravity-v3.docx)).
- **Không tự ý sửa file `.docx` gốc:** Tuyệt đối không chỉnh sửa, ghi đè hoặc xóa `bao-cao-ai-agent-antigravity-v3.docx` trừ khi người dùng yêu cầu trực tiếp.
- **Đồng bộ tài liệu:** Khi người dùng cập nhật bản báo cáo mới, phải đối chiếu lại đầy đủ nội dung Markdown trước khi cập nhật các slide trong `thuyet-trinh-google-antigravity.html`.

## 2. Ngôn ngữ & Kỷ luật thuật ngữ

- Sử dụng **tiếng Việt** tự nhiên, rõ ràng, dễ tiếp cận với người mới bắt đầu.
- Bảo toàn nguyên văn các thuật ngữ kỹ thuật chuyên ngành của Antigravity: `Google Antigravity`, `AI Agent`, `Agent-First`, `Artifacts`, `Implementation Plan`, `Walkthrough`, `MCP (Model Context Protocol)`, `agy`, `AGENTS.md`, `Request Review`, `/plan`, `/grill-me`, `/diff`, `/learn`, `/plugin`, `/browser`.
- Không bịa đặt tính năng, phím tắt hoặc slash command không có trong tài liệu nguồn hoặc tài liệu chính thức đã kiểm chứng.

## 3. Chuẩn bắt buộc cho bài thuyết trình HTML (`thuyet-trinh-google-antigravity.html`)

- **Đầu ra 1 file duy nhất:** Toàn bộ CSS, JavaScript, sơ đồ SVG và ảnh minh họa (dạng `data:image/...;base64,...` hoặc inline SVG) phải được đóng gói trong `thuyet-trinh-google-antigravity.html`, mở được trực tiếp offline qua `file://`. Không phụ thuộc CDN hoặc ảnh rời bên ngoài.
- **Bảng màu & Phong cách thị giác:**
  - Mở toàn quyền sáng tạo bảng màu, sắc độ, gradient, typography và bố cục hiện đại phù hợp chủ đề công nghệ/AI (tận dụng các skill `.agents/skills/` đã cài).
  - Giữ hệ thống màu sắc và font chữ nhất quán xuyên suốt toàn bộ bộ slide; đảm bảo độ tương phản rõ ràng, dễ đọc khi trình chiếu.
- **Khoảng trống & Mật độ chữ:**
  - Giữ tối thiểu **30–40% diện tích trống** trên mỗi slide để người xem dễ theo dõi.
  - Chỉ trình bày tiêu đề, từ khóa và ý chính ngắn gọn; **không** chép nguyên đoạn văn dài từ báo cáo lên slide.
- **Hiệu ứng động & Trực quan hóa:**
  - Dùng hiệu ứng chuyển slide, hiện ý chính từng nhịp và hoạt họa SVG mượt mà, có chủ đích phục vụ mạch kể chuyện; tránh hiệu ứng rối mắt gây phân tâm.

## 4. Quản lý Skills & An toàn thao tác

- **Skills cục bộ đã cài trong dự án (`.agents/skills/`):**
  - `frontend-slides` (`zarazhangrui/frontend-slides`) — Kiến trúc slide HTML 1 file độc lập, sân khấu 16:9 cố định, chuyển cảnh & khám phá phong cách.
  - `frontend-design` (`anthropics/skills`) — Định hướng thẩm mỹ, typography và bố cục độc bản, tránh phong cách đại trà.
  - `data-storytelling` (`wshobson/agents`) — Cấu trúc mạch kể chuyện (`Setup → Conflict → Resolution`) cho nội dung kỹ thuật.
  - `svg-animations` (`supermemoryai/skills`) — Hoạt họa SVG thuần (CSS/SMIL, path drawing, sơ đồ tương tác) chạy offline.
- Khi đề xuất hoặc cài thêm skill từ `skills.sh` / GitHub vào `.agents/skills/`, bắt buộc chạy kiểm duyệt an toàn (`StageAudit` / `--audit`) và hỏi xác nhận người dùng trước khi ghi vào thư mục dự án, đồng thời cập nhật lại danh sách tại đây và `README.md`.
- Không lưu thông tin nhạy cảm (API key, token, `.env`, thông tin tài khoản) vào các tệp Markdown, HTML hoặc lịch sử Git.

## 5. Kiểm chứng sau khi chỉnh sửa

- Sau bất kỳ thay đổi nào trên `thuyet-trinh-google-antigravity.html`, phải kiểm tra hiển thị thực tế trên trình duyệt (qua subagent `browser`) ở tỷ lệ `16:9` để xác nhận:
  1. Không tràn chữ, không chồng lấp phần tử, giữ đủ khoảng trống 30–40%.
  2. Toàn bộ ảnh minh họa và sơ đồ SVG hoạt họa hiển thị đầy đủ, tương phản tốt và nhất quán theo hệ thống thiết kế của bộ slide.
  3. Phím điều hướng, hiện ý chính từng nhịp, Fullscreen (`F`) và Overview (`G`) hoạt động chính xác.
