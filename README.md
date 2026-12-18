# Báo cáo & Thuyết trình: Tổng quan về Google Antigravity

Dự án tổng hợp báo cáo chuyên đề và bài thuyết trình HTML giúp người mới bắt đầu làm quen với **Google Antigravity**, hiểu tư duy **Agent-First**, nắm các thao tác cốt lõi trên Antigravity App / CLI (`agy`) / MCP và cách sử dụng tệp `AGENTS.md`.

## Cấu trúc thư mục

- `bao-cao-ai-agent-antigravity-v3.docx` — Báo cáo chuyên đề bản Word hoàn chỉnh (nguồn chuẩn gốc).
- `bao-cao-ai-agent-antigravity-v3.md` — Bản Markdown trích xuất đầy đủ cấu trúc và nội dung từ tệp `.docx` để dễ đọc, đối chiếu và kiểm soát phiên bản.
- `thuyet-trinh-google-antigravity.html` — Bộ slide thuyết trình HTML **1 tệp duy nhất** (self-contained, nhúng sẵn ảnh minh họa và sơ đồ SVG hoạt họa, chạy offline trên mọi trình duyệt).
- `AGENTS.md` — Quy tắc làm việc bắt buộc dành cho AI Agent trong repository này.
- `README.md` — Tài liệu mô tả dự án, hướng dẫn trình chiếu và danh sách skills đề xuất.

## Hướng dẫn trình chiếu slide HTML

Mở trực tiếp tệp `thuyet-trinh-google-antigravity.html` bằng trình duyệt bất kỳ (Chrome, Edge, Firefox) — không cần cài thêm thư viện hay kết nối mạng.

### Phím tắt điều khiển

| Phím / Thao tác | Chức năng |
| --- | --- |
| `→` / `Space` / `Enter` / Click nút Tiếp | Hiện ý chính tiếp theo hoặc chuyển sang slide kế |
| `←` / `Backspace` / Click nút Trước | Quay lại nhịp trước hoặc slide trước |
| `F` | Bật / tắt chế độ toàn màn hình (Fullscreen) |
| `G` | Bật / tắt chế độ xem lưới tổng quan tất cả slide (Overview) |
| `Home` / `End` | Nhảy về slide đầu tiên / slide cuối cùng |

## Quy chuẩn thiết kế của bộ slide

- **Độc lập 1 file HTML**: Toàn bộ CSS, JavaScript, sơ đồ SVG và hình minh họa được nhúng trực tiếp.
- **Chỉ dùng 3 màu cố định**:
  - Nền: `#F8FAFC`
  - Tiêu đề, khung và văn bản chính: `#0F172A`
  - Điểm nhấn (highlight): `#2563EB`
- **Tương phản & Thoáng mắt**: Dành tối thiểu **30–40% khoảng trống** trên mỗi slide; chỉ hiển thị từ khóa và ý chính ngắn gọn; chuyển cảnh mượt, nhẹ nhàng.

## Đề xuất Skills có thể dùng trong dự án

### 1. Skills trên `skills.sh` (kiểm duyệt bảo mật trước khi cài vào `.agents/skills/`)

Sử dụng Global Skill `skill-manager` để chạy `StageAudit` kiểm tra nội dung trước khi xác nhận cài đặt cho dự án:

| Skill (`owner/repo@skill`) | Mục đích sử dụng trong dự án | Lệnh cài đề xuất (sau khi audit) |
| --- | --- | --- |
| `lewislulu/html-ppt-skill@html-ppt` | Thiết kế, bổ sung layout hoặc tinh chỉnh cấu trúc slide HTML | `npx skills add lewislulu/html-ppt-skill -s html-ppt -a antigravity -p --copy` |
| `nextlevelbuilder/ui-ux-pro-max-skill@slides` | Tối ưu hệ thống lưới, tỷ lệ khoảng trống và phân cấp thị giác cho slide | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill -s slides -a antigravity -p --copy` |
| `wshobson/agents@data-storytelling` | Chuyển hóa nội dung báo cáo kỹ thuật thành mạch trình bày dễ hiểu | `npx skills add wshobson/agents -s data-storytelling -a antigravity -p --copy` |
| `firecrawl/anydoc@convert-documents-to-markdown` | Chuẩn hóa thêm tài liệu nguồn hoặc phụ lục sang Markdown | `npx skills add firecrawl/anydoc -s convert-documents-to-markdown -a antigravity -p --copy` |

### 2. Skills & Subagents có sẵn trong Antigravity

- **`skill-manager`** *(Global Skill)*: Tìm kiếm trên `skills.sh` / Marketplace, chạy `StageAudit` kiểm tra an toàn trước khi cài, liệt kê và phát hiện xung đột skills.
- **`antigravity-guide`** *(Built-in Skill)*: Tra cứu tài liệu chính thức mới nhất về Antigravity App, `agy`, MCP, slash commands và chính sách quyền.
- **`agy-customizations`** *(Built-in Skill)*: Tham chiếu chuẩn cấu trúc `AGENTS.md`, `.agents/rules/` và `.agents/skills/`.
- **`generative_ui`** *(Built-in Skill)*: Tạo nhanh sơ đồ hoặc widget trực quan phục vụ trình bày.
- **`image-generator`** & **`browser`** *(Subagents)*: Sinh hình minh họa đúng bảng 3 màu và kiểm tra hiển thị thực tế của slide HTML trên Chrome.

### 3. Gợi ý Workspace Skill tự tạo (nếu mở rộng nhiều phiên bản slide)

Nếu dự án tiếp tục phát triển các phiên bản slide mới (`v4`, bản tiếng Anh...), có thể tạo một Workspace Skill tại `.agents/skills/slide-3color-guard/SKILL.md` để tự động kiểm tra: đúng 3 mã màu `#F8FAFC` / `#0F172A` / `#2563EB`, tỷ lệ khoảng trống ≥ 30–40%, không tràn khung ở kích thước 16:9 và đồng bộ nội dung với `bao-cao-ai-agent-antigravity-v3.md`.
