# Báo cáo & Thuyết trình: Tổng quan về Google Antigravity

Dự án tổng hợp báo cáo chuyên đề và bài thuyết trình HTML giúp người mới bắt đầu làm quen với **Google Antigravity**, hiểu tư duy **Agent-First**, nắm các thao tác cốt lõi trên Antigravity App / CLI (`agy`) / MCP và cách sử dụng tệp `AGENTS.md`.

## Cấu trúc thư mục

- `bao-cao-ai-agent-antigravity-v3.docx` — Báo cáo chuyên đề bản Word hoàn chỉnh (nguồn chuẩn gốc).
- `bao-cao-ai-agent-antigravity-v3.md` — Bản Markdown trích xuất đầy đủ cấu trúc và nội dung từ tệp `.docx` để dễ đọc, đối chiếu và kiểm soát phiên bản.
- `thuyet-trinh-google-antigravity.html` — Bản slide gốc (13 slide, phong cách 3 màu ban đầu).
- `thuyet-trinh-electric-studio.html` — Bộ slide mới 13 slide · 4 hồi, phong cách **Electric Studio** (sáng hiện đại, tách mảng trắng & xanh điện cobalt, cực rõ máy chiếu phòng sáng).
- `thuyet-trinh-cobalt-grid.html` — Bộ slide mới 13 slide · 4 hồi, phong cách **Cobalt Grid** (giấy kem kẻ lưới kỹ thuật & mực xanh cobalt risograph).
- `thuyet-trinh-orbital-telemetry.html` — Bộ slide mới 13 slide · 4 hồi, phong cách **Orbital Telemetry** (nền tối obsidian, cyan quỹ đạo & hổ phách, cụm SVG quỹ đạo Antigravity).
- `review-thuyet-trinh-google-antigravity.md` — Biên bản kiểm thử & rà soát hiển thị, tương tác và đối chiếu nội dung slide.
- `.agents/skills/` — Bộ 4 skill cục bộ phục vụ thiết kế slide HTML, thẩm mỹ UI/UX, storytelling và hoạt họa SVG.
- `AGENTS.md` — Quy tắc làm việc bắt buộc dành cho AI Agent trong repository này.
- `README.md` — Tài liệu mô tả dự án, hướng dẫn trình chiếu và danh sách skills đã cài đặt.

## Hướng dẫn trình chiếu slide HTML

Mở trực tiếp tệp `thuyet-trinh-google-antigravity.html` bằng trình duyệt bất kỳ (Chrome, Edge, Firefox) — không cần cài thêm thư viện hay kết nối mạng.

### Phím tắt điều khiển

| Phím / Thao tác | Chức năng |
| --- | --- |
| `→` / `Space` / `Enter` / Click nút Tiếp | Hiện ý chính tiếp theo hoặc chuyển sang slide kế |
| `←` / `Backspace` / Click nút Trước | Quay lại nhịp trước hoặc slide trước |
| `F` | Bật / tắt chế độ toàn màn hình (Fullscreen) |
| `G` | Bật / tắt chế độ xem lưới tổng quan tất cả slide (Overview) |
| `N` | Bật / tắt bảng ghi chú người thuyết trình & thời lượng từng slide *(3 bộ slide mới)* |
| `Home` / `End` | Nhảy về slide đầu tiên / slide cuối cùng |

## Quy chuẩn thiết kế của bộ slide

- **Độc lập 1 file HTML**: Toàn bộ CSS, JavaScript, sơ đồ SVG và hình minh họa được nhúng trực tiếp, mở được offline qua `file://`.
- **Phong cách sáng tạo, nhất quán & dễ đọc**: Tự do sáng tạo bảng màu, typography, sắc độ và bố cục hiện đại phù hợp chủ đề AI/công nghệ; giữ độ tương phản cao và hệ thống thiết kế đồng bộ xuyên suốt bộ slide.
- **Thoáng mắt & Trực quan**: Dành tối thiểu **30–40% khoảng trống** trên mỗi slide; trình bày tiêu đề, từ khóa, mạch storytelling cô đọng cùng sơ đồ SVG hoạt họa và chuyển cảnh mượt mà.

## Skills đã cài đặt & Công cụ hỗ trợ trong dự án

### 1. Skills cục bộ đã cài trong `.agents/skills/` (đã qua kiểm duyệt an toàn)

| Skill | Nguồn (`skills.sh`) | Vai trò trong dự án |
| --- | --- | --- |
| `frontend-slides` | `zarazhangrui/frontend-slides` | Kiến trúc slide HTML 1 file độc lập, sân khấu 16:9 cố định, chuyển cảnh & quy trình chọn phong cách trực quan |
| `frontend-design` | `anthropics/skills` | Định hướng thẩm mỹ, typography và bố cục độc bản, tránh giao diện đại trà |
| `data-storytelling` | `wshobson/agents` | Chuyển hóa nội dung báo cáo kỹ thuật thành mạch kể chuyện rõ ràng (`Setup → Conflict → Resolution`) |
| `svg-animations` | `supermemoryai/skills` | Thiết kế và tạo hoạt họa cho sơ đồ, biểu tượng và minh họa SVG thuần chạy offline |

Lệnh khôi phục / cài lại cục bộ (không cài toàn cục):

```bash
npx skills add zarazhangrui/frontend-slides -s frontend-slides -a antigravity -p --copy --audit -y
npx skills add anthropics/skills -s frontend-design -a antigravity -p --copy --audit -y
npx skills add wshobson/agents -s data-storytelling -a antigravity -p --copy --audit -y
npx skills add supermemoryai/skills -s svg-animations -a antigravity -p --copy --audit -y
```

### 2. Skills & Subagents có sẵn trong Antigravity

- **`antigravity-guide`** *(Built-in Skill)*: Tra cứu tài liệu chính thức mới nhất về Antigravity App, `agy`, MCP, slash commands và chính sách quyền.
- **`agy-customizations`** *(Built-in Skill)*: Tham chiếu chuẩn cấu trúc `AGENTS.md`, `.agents/rules/` và `.agents/skills/`.
- **`generative_ui`** *(Built-in Skill)*: Tạo nhanh sơ đồ hoặc widget trực quan phục vụ trình bày.
- **`image-generator`** & **`browser`** *(Subagents)*: Sinh hình minh họa đồng bộ phong cách và kiểm tra hiển thị thực tế của slide HTML trên Chrome ở tỷ lệ 16:9.
