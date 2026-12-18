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
- **Bảng màu cố định đúng 3 màu:**
  - Màu nền (`--bg`): `#F8FAFC`
  - Màu tiêu đề, khung & văn bản chính (`--ink`): `#0F172A`
  - Màu điểm nhấn (`--accent`): `#2563EB` (chỉ dùng `#F8FAFC` cho chữ nằm trên nền `#2563EB`).
  - Không thêm màu thứ 4 (kể cả vàng, trắng ngà trên nền nhạt gây mất tương phản).
- **Khoảng trống & Mật độ chữ:**
  - Giữ tối thiểu **30–40% diện tích trống** trên mỗi slide để người xem dễ theo dõi.
  - Chỉ trình bày tiêu đề, từ khóa và ý chính ngắn gọn; **không** chép nguyên đoạn văn dài từ báo cáo lên slide.
- **Hiệu ứng động:**
  - Dùng hiệu ứng chuyển slide và hiện ý chính mượt, nhẹ nhàng (`fade` + dịch chuyển ngắn), kết hợp hoạt họa tinh tế cho sơ đồ minh họa; tránh hiệu ứng xoay/nảy phức tạp gây rối mắt.

## 4. Quản lý Skills & An toàn thao tác

- Khi đề xuất hoặc cài thêm skill từ `skills.sh` / GitHub vào `.agents/skills/`, bắt buộc chạy kiểm duyệt `StageAudit` (xem `SKILL.md` của `skill-manager`) và hỏi xác nhận người dùng trước khi ghi vào thư mục dự án.
- Không lưu thông tin nhạy cảm (API key, token, `.env`, thông tin tài khoản) vào các tệp Markdown, HTML hoặc lịch sử Git.

## 5. Kiểm chứng sau khi chỉnh sửa

- Sau bất kỳ thay đổi nào trên `thuyet-trinh-google-antigravity.html`, phải kiểm tra hiển thị thực tế trên trình duyệt (qua subagent `browser`) ở tỷ lệ `16:9` để xác nhận:
  1. Không tràn chữ, không chồng lấp phần tử, giữ đủ khoảng trống 30–40%.
  2. Toàn bộ ảnh minh họa và sơ đồ SVG hiển thị đầy đủ, đúng bảng 3 màu.
  3. Phím điều hướng, hiện ý chính từng nhịp, Fullscreen (`F`) và Overview (`G`) hoạt động chính xác.
