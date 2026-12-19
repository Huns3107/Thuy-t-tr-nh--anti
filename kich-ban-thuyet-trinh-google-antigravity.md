# KỊCH BẢN THUYẾT TRÌNH — TỔNG QUAN VỀ GOOGLE ANTIGRAVITY

> **Nguồn nội dung:** `bao-cao-ai-agent-antigravity-v3.md` (nguồn sự thật duy nhất về số liệu, khái niệm, lệnh và quy trình).
> **Đối chiếu bộ slide:** `thuyet-trinh-electric-studio.html` — 13 slide, các nhịp `data-step`, video 5 khu vực ở Slide 6 và 6 nhóm Slash Commands ở Slide 8.
> **Quy ước trong tài liệu:** `[CLICK]` = một lần nhấn `Space` / `→` để hiện nhịp tiếp theo. Các thuật ngữ `Google Antigravity`, `AI Agent`, `Agent-First`, `Artifacts`, `Implementation Plan`, `Walkthrough`, `MCP (Model Context Protocol)`, `agy`, `AGENTS.md`, `Request Review`, `/plan`, `/grill-me`, `/diff`, `/learn`, `/plugin`, `/browser` được giữ nguyên văn.

---

## 1. TỔNG QUAN BUỔI THUYẾT TRÌNH & HƯỚNG DẪN ĐIỀU KHIỂN

### 1.1. Thông tin chung

| Hạng mục | Nội dung |
| --- | --- |
| **Chủ đề** | Tổng quan về Google Antigravity: Tư duy Agent-First và Hướng dẫn sử dụng cơ bản |
| **Tổng thời lượng** | 12–15 phút (nhịp chuẩn 14 phút, dư 1 phút đệm cho câu hỏi nhanh giữa bài) |
| **Số slide** | 13 slide, chia 3 hồi lớn |
| **Khán giả** | Người mới bắt đầu: sinh viên, học viên chuyển ngành, lập trình viên chưa từng dùng AI Agent, đồng nghiệp nội bộ cần làm quen công cụ |
| **Mục tiêu 1 — Hiểu** | Phân biệt được AI Chat truyền thống với tư duy Agent-First; hiểu vì sao `Artifacts` là điểm khác biệt cốt lõi |
| **Mục tiêu 2 — Làm được** | Nắm 4 bước cài đặt/khởi tạo, nhận diện 5 khu vực trên Antigravity App, biết dùng `@` và `/` |
| **Mục tiêu 3 — Làm đúng** | Biết 4 lệnh cốt lõi, biết viết `AGENTS.md`, giữ `Request Review` và luôn kiểm chứng độc lập |
| **Phong cách** | Kể chuyện có ví dụ, nói như đang hướng dẫn đồng nghiệp; không đọc nguyên văn chữ trên slide |
| **Phạm vi** | Lấy Antigravity App (desktop) làm trọng tâm, giới thiệu khái quát `agy` CLI, MCP và `AGENTS.md`. Giao diện IDE, phiên bản cũ hoặc tài khoản doanh nghiệp có thể khác đôi chút |

**Câu chốt xuyên suốt buổi nói:** *"Đừng hỏi AI từng câu để lấy từng đoạn mã — hãy giao một nhiệm vụ, duyệt kế hoạch, rồi kiểm chứng bằng bằng chứng."*

### 1.2. Phân bổ thời gian theo 3 hồi (đủ 13 slide)

| Hồi | Slide | Nhãn hiển thị trên slide | Nội dung chính | Thời lượng | Lũy kế |
| --- | --- | --- | --- | --- | --- |
| **Hồi 1 — Bối cảnh & Tư duy** | 1 → 4 | Mở đầu · Hồi 1 · Tư duy / Nền tảng / Hệ sinh thái | Vì sao cần Agent-First; Antigravity là gì; `agy` và MCP | 3,5 phút | 3,5 phút |
| **Hồi 2 — Công cụ & Thực hành** | 5 → 8 | Hồi 2 · Bắt đầu / Giao diện / Thao tác / Lệnh chuẩn | 4 bước khởi tạo; 5 khu vực giao diện; `@`, `/`, phím tắt; bản đồ lệnh | 5,0 phút | 8,5 phút |
| **Hồi 3 — Kỷ luật & Hành trình thực tế** | 9 → 13 | Hồi 3 · Chuẩn hóa / Phân tầng / An toàn · Hồi 4 · Thực chiến / Tổng kết | `AGENTS.md`; 4 tầng chỉ dẫn; quyền an toàn; 1 tác vụ mẫu; tổng kết | 5,5 phút | 14,0 phút |

**Lưu ý đồng bộ với bộ slide:** trên màn hình, deck hiển thị 4 hồi (Mở đầu, Hồi 1, Hồi 2, Hồi 3, Hồi 4) và modal Tổng quan ghi "13 slide · 4 hồi". Kịch bản gom thành 3 hồi lớn cho dễ phân bổ thời gian, trong đó **Hồi 3 của kịch bản = Hồi 3 (Chuẩn hóa, Phân tầng, An toàn) + Hồi 4 (Thực chiến, Tổng kết) trên slide**. Khi nói trước khán giả, chỉ cần nói "phần cuối" thay vì đánh số hồi để tránh nhầm.

### 1.3. Hướng dẫn điều khiển sân khấu

**Bảng phím điều khiển (đúng theo mã nguồn của deck):**

| Phím | Tác dụng |
| --- | --- |
| `Space` / `→` / `Enter` / `PageDown` | Hiện nhịp `data-step` tiếp theo; khi đã hết nhịp thì chuyển sang slide kế |
| `←` / `PageUp` / `Backspace` | Lùi một nhịp; nếu đang ở nhịp đầu thì về slide trước |
| `Home` / `End` | Nhảy về slide 1 / slide 13 |
| `G` | Mở/đóng bảng tổng quan 13 slide; bấm vào thẻ bất kỳ để nhảy tới slide đó (slide đích hiện đủ nhịp) |
| `N` | Mở/đóng ngăn ghi chú diễn giả (speaker notes) |
| `F` | Bật/tắt toàn màn hình |
| `Esc` | Đóng bảng tổng quan hoặc ngăn ghi chú |
| `#1` … `#13` trên thanh địa chỉ | Nhảy trực tiếp tới slide tương ứng |

**Bốn điều cần thuộc trước khi lên sân khấu:**

1. **Mỗi slide có 2 nhịp (trừ Slide 1, 6, 8).** Vào slide, nhịp 1 đã hiện sẵn; nhấn `Space` lần đầu để hiện nhịp 2; nhấn lần nữa mới sang slide kế. Vì vậy đừng bấm liên tục — bấm theo đúng nhịp kịch bản bên dưới.
2. **Khi lùi về slide trước, toàn bộ nhịp hiện sẵn.** Đây là hành vi có chủ đích của deck; nếu đang tập mà thấy "mất nhịp" thì đó là bình thường, không phải lỗi.
3. **Nút tương tác "nuốt" phím `Enter`/`Space`.** Khi con trỏ đang focus vào nút như mục 01–05 ở Slide 6 hay tab nhóm lệnh ở Slide 8, `Enter`/`Space` sẽ kích hoạt nút đó thay vì chuyển slide. Muốn đi tiếp, bấm `→` hoặc click ra vùng trống trước.
4. **Chuẩn bị 2 lớp dự phòng:** mở sẵn file bằng `file://` (deck tự chứa toàn bộ CSS/JS/video, chạy offline), và mở `N` để có ghi chú bên cạnh nếu quên ý.

**Tương tác video 5 khu vực — Slide 6:**

- Video dài **15 giây**, chia **5 phân đoạn 3 giây** tương ứng 5 khu vực: `01` Projects/Conversations → `02` Composer → `03` Overview & Side panel → `04` Review (Diff) → `05` Artifacts.
- Video **tự phát khi vào slide** và tự dừng khi rời slide; nhịp phát tự động đổi vùng đang được làm nổi bật.
- Ba cách nhảy tới một khu vực: bấm **mục chữ bên trái**, bấm **ghim số trên video**, hoặc bấm **một trong 5 đoạn thanh tiến trình**. Cả ba đều tua video tới đúng mốc (0,15s · 3,15s · 6,15s · 9,15s · 12,15s).
- Nút **"Tạm dừng / Phát demo"** để đóng băng khung hình khi đang giảng; nút **"Nhãn vị trí"** để ẩn/hiện các ghim số.
- Dòng mô tả dưới video đổi theo vùng đang chọn — dùng luôn câu đó làm lời dẫn, không cần thuộc.

**Tương tác 6 nhóm Slash Commands — Slide 8:**

- Hàng trên là **4 lệnh cốt lõi** luôn hiển thị: `/plan`, `/grill-me`, `/diff`, `/learn`.
- Hàng dưới là **6 tab nhóm**: 01 Lập kế hoạch trước khi viết mã · 02 Ủy quyền và thực thi tác vụ · 03 Kiểm thử và tự động hóa · 04 Hỗ trợ và tương tác phụ · 05 Rà soát và quản lý phiên · 06 Tùy chỉnh và cấu hình.
- Bấm tab (hoặc `Tab` để focus rồi `Enter`) → khung bên phải đổi đồng thời: nhãn nhóm, tên nhóm, các pill lệnh, mục đích và nền tảng hỗ trợ.
- Chỉ nên mở **2–3 tab** trong lúc nói (Nhóm 01, 05 và 06 là đủ); các tab còn lại để dành cho phần Q&A.

---

## 2. KỊCH BẢN CHI TIẾT TỪNG SLIDE

### Slide 1 — Tổng quan về Google Antigravity

**Thời lượng:** ~30 giây · **Nhãn:** Mở đầu · **Mục tiêu:** Chạm đúng nỗi đau của khán giả và cam kết giá trị của buổi nói.

**Thao tác sân khấu:**
- Slide bìa không có nhịp `data-step`; toàn bộ nội dung hiện ngay. Đứng yên ở slide này, không bấm phím.
- Tay chỉ vào tiêu đề lớn khi nói câu hook, rồi hạ tay xuống sơ đồ 3 bước ở góc phải khi nói "mục tiêu → Agent → Artifacts".

**Lời dẫn:**

> "Trước khi bắt đầu, tôi muốn hỏi nhanh một câu. Ai trong phòng từng mở khung chat AI, dán vào một đoạn mã, thấy nó chạy không được, rồi quay lại sửa từng dòng — và lặp đi lặp lại chục lần như vậy? Giơ tay giúp tôi."
>
> "Đó chính là điểm xuất phát của buổi nói hôm nay. Vòng lặp 'hỏi — sao chép — tự vá lỗi' không sai, nhưng nó khiến chúng ta làm việc *với* AI thay vì *giao việc* cho AI. Google Antigravity được thiết kế để phá vòng lặp đó."
>
> "Trong 14 phút tới, tôi sẽ đi qua ba chặng: một là tư duy Agent-First — vì sao cách nghĩ quan trọng hơn công cụ; hai là thực hành trên Antigravity App, gồm cài đặt, giao diện, phím tắt và bản đồ lệnh; ba là kỷ luật an toàn cùng một tác vụ mẫu chạy xuyên suốt. Phạm vi của buổi nói lấy ứng dụng desktop làm trọng tâm — giao diện IDE, phiên bản cũ hay tài khoản doanh nghiệp có thể khác đôi chút, nên nếu bạn thấy chi tiết chưa khớp thì đó là bình thường."
>
> "Và đây là lời hứa của buổi nói: sau 14 phút, bạn sẽ biết cách giao một nhiệm vụ trọn vẹn, duyệt kế hoạch trước khi AI viết mã, và kiểm chứng kết quả bằng bằng chứng — chứ không phải bằng niềm tin."

**Câu chuyển slide:** "Vậy 'giao việc cho AI' khác gì 'hỏi AI'? Câu trả lời nằm ở một cụm từ đang dần thay đổi cách làm phần mềm: Agent-First."

---

### Slide 2 — Từ AI Chat sang tư duy Agent-First

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 1 · Tư duy · **Mục tiêu:** Khán giả phân biệt được "hỏi đáp" với "giao nhiệm vụ" và hiểu vòng lặp 4 bước của AI Agent.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 đã hiện — hai thẻ "Cách cũ" và "Cách mới". Nói phần so sánh trên hai thẻ này.
- `[CLICK]` → hiện callout "Agent-First là phương pháp tổ chức quy trình làm việc, **không phải** chuẩn kỹ thuật bắt buộc" + sơ đồ vòng lặp 4 bước. Chỉ tay theo vòng tròn khi nói từng bước.

**Lời dẫn:**

> "Cách cũ, chúng ta quen gọi là 'AI Chat'. Bạn hỏi một câu, nhận một đoạn mã, tự sao chép vào dự án, tự chạy thử, tự phát hiện lỗi, rồi quay lại hỏi tiếp. AI là người trả lời; bạn là người làm tất cả phần còn lại."
>
> "Cách mới — Agent-First — đảo ngược vai trò. Bạn đặt **mục tiêu và giới hạn**. Tác nhân tự lập kế hoạch, tự chọn công cụ, tự thực thi và **tự điều chỉnh theo phản hồi**. Còn bạn làm việc quan trọng nhất: duyệt kết quả cuối cùng."
>
> "Hãy nhìn vòng tròn bốn bước bên phải, vì đây là 'bộ máy' của mọi AI Agent. Bước một, **suy luận**: hiểu yêu cầu và chia nhỏ vấn đề. Bước hai, **chọn công cụ**: đọc tệp, chạy lệnh, mở trình duyệt — tùy bài toán. Bước ba, **thực thi**: làm thật, không chỉ mô tả. Bước bốn, **tự điều chỉnh**: đọc lỗi trả về rồi sửa hướng đi. Chính bước bốn là thứ khiến nó khác một công cụ tra cứu."
>
> "Một ví dụ đời thường: nếu AI Chat là người trả lời câu hỏi 'làm sao sửa cái quạt?', thì AI Agent là người thợ được giao cả chiếc quạt, tự tháo, tự thay tụ, tự chạy thử — và bạn chỉ nghiệm thu khi quạt quay."
>
> "Nhưng xin nhấn mạnh một câu trong khung xanh: Agent-First ở đây được hiểu là **cách tổ chức quy trình làm việc**, không phải một chuẩn kỹ thuật bắt buộc. Không có tổ chức nào bắt bạn phải làm theo; nó chỉ là cách làm hiệu quả hơn khi bạn có công cụ phù hợp."

**Câu chuyển slide:** "Vậy công cụ phù hợp đó là gì? Đó là Google Antigravity — ra mắt tháng 11 năm 2025, và điểm khác biệt của nó không nằm ở chỗ 'chat hay hơn'."

---

### Slide 3 — Google Antigravity là gì?

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 1 · Nền tảng · **Mục tiêu:** Hiểu định nghĩa nền tảng và điểm khác biệt cốt lõi: `Artifacts`.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện hai thẻ "Làm việc theo nhiệm vụ" và "Minh bạch qua Artifacts".
- `[CLICK]` → hiện thẻ thứ ba "Hệ sinh thái đa nền tảng" + sơ đồ workspace bên phải. Khi nói `Implementation Plan`, chỉ vào khối trên; khi nói `Walkthrough`, chỉ khối dưới.

**Lời dẫn:**

> "Google Antigravity là nền tảng phát triển phần mềm tích hợp AI Agent, do Google giới thiệu vào tháng 11 năm 2025. Nói ngắn gọn: nó không phải một khung chat có thêm nút bấm, mà là môi trường làm việc theo nhiệm vụ."
>
> "Điểm thứ nhất: tác nhân làm việc **trực tiếp** với mã nguồn, terminal và trình duyệt. Nó không mô tả cho bạn cách sửa — nó mở tệp, sửa, chạy lệnh, mở trình duyệt kiểm tra. Bạn theo dõi quá trình đó."
>
> "Điểm thứ hai, và đây là điểm ăn tiền: **Artifacts** — bằng chứng minh bạch. Có hai artifact bạn sẽ gặp nhiều nhất. Một là `Implementation Plan`: kế hoạch triển khai, hiện ra **trước** khi tác nhân viết mã, để bạn duyệt hoặc bác. Hai là `Walkthrough`: bản tổng hợp công việc đã làm, hiện ra **sau** khi xong, để bạn đối chiếu. Nói cách khác, bạn kiểm soát ở cả hai đầu — trước và sau — thay vì chỉ nhận một câu 'đã xong'."
>
> "Điểm thứ ba: hệ sinh thái đa nền tảng. Cùng một năng lực tác nhân, nhưng có mặt ở Antigravity App trên desktop, ở tiện ích mở rộng cho IDE, ở giao diện web, và ở dòng lệnh `agy`. Bạn không bị khóa vào một cửa sổ duy nhất."
>
> "Nếu phải chọn một câu để nhớ về slide này: Antigravity không cố tỏ ra thông minh hơn — nó cố tỏ ra **minh bạch hơn**."

**Câu chuyển slide:** "Trong bốn bề mặt đó, có hai mảnh ghép người mới thường bỏ qua nhưng lại mở rộng sức mạnh rất nhiều: dòng lệnh `agy` và giao thức MCP."

---

### Slide 4 — Công cụ dòng lệnh `agy` & Giao thức MCP

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 1 · Hệ sinh thái · **Mục tiêu:** Biết 3 lệnh `agy` cơ bản và hiểu MCP là cầu nối an toàn tới dữ liệu/công cụ ngoài.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện thẻ `agy` với 3 lệnh. Đọc chậm từng lệnh, có thể gõ mẫu bằng tay ra không khí như đang gõ terminal.
- `[CLICK]` → hiện thẻ MCP + sơ đồ cầu nối. Chỉ vào chữ "Hỏi xác nhận mặc định" ở giữa dưới khi nói về an toàn.

**Lời dẫn:**

> "Mảnh ghép thứ nhất là `agy` — Antigravity CLI. Nó đưa toàn bộ khả năng suy luận, thực thi và điều phối tác nhân vào thẳng cửa sổ terminal. Có ba cách dùng, rất dễ nhớ."
>
> "Một: gõ `agy` trong thư mục dự án — mở giao diện dòng lệnh tương tác, gọi là TUI, giống như bước vào một phiên làm việc. Hai: `agy -i` kèm nội dung — khởi chạy ngay với yêu cầu ban đầu, ví dụ `agy -i \"tóm tắt cấu trúc dự án này\"`. Ba: `agy -p` kèm nội dung — chạy nhanh một câu lệnh đơn lẻ rồi nhận kết quả, không cần vào phiên. `-i` là 'interactive', `-p` là 'prompt một phát rồi thôi' — nhớ như vậy là đủ."
>
> "Mảnh ghép thứ hai là **MCP (Model Context Protocol)** — một chuẩn mở, được Antigravity hỗ trợ trên cả App, CLI, IDE và SDK. Vấn đề nó giải quyết rất thực tế: trước đây muốn AI hiểu cấu trúc bảng trong cơ sở dữ liệu, bạn phải sao chép thủ công vào khung chat. Với MCP, tác nhân tự lấy ngữ cảnh thời gian thực từ công cụ cục bộ, từ cơ sở dữ liệu như SQLite, Neon, Supabase, hoặc từ API bên ngoài."
>
> "Nhưng lưu ý ô chữ ở giữa: **mặc định MCP hỏi xác nhận trước khi chạy**. Đây là thiết kế có chủ đích, không phải phiền phức. Bạn quản lý các kết nối này qua cửa hàng MCP tích hợp, hoặc qua tệp cấu hình `mcp_config.json`."
>
> "Hình dung thế này: `agy` là việc mở thêm một cửa vào cùng ngôi nhà; MCP là hệ thống ống nước nối ngôi nhà đó với nguồn dữ liệu bên ngoài — và mỗi lần mở van đều có người hỏi bạn 'chắc chưa?'."

**Câu chuyển slide:** "Hiểu nền tảng rồi, giờ là lúc mở máy. Bốn bước để có phiên làm việc đầu tiên."

---

### Slide 5 — 4 bước cài đặt và khởi tạo lần đầu

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 2 · Bắt đầu · **Mục tiêu:** Khán giả hình dung được trình tự thao tác lần đầu, không bị lạc ở màn hình đầu tiên.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện Bước 01 và 02. Nói phần tải và tạo Project.
- `[CLICK]` → hiện Bước 03 và 04 (thẻ nhấn màu xanh). Nói phần New Conversation và chuyển giao diện.
- Có thể đếm bằng tay 1–2–3–4 theo thẻ để khán giả bám theo.

**Lời dẫn:**

> "Bước một: cài đặt và đăng nhập. Truy cập `antigravity.google/download`, chọn phiên bản đúng hệ điều hành, cài, mở app và đăng nhập bằng tài khoản Google phù hợp. Không có gì đặc biệt — nhưng đây là bước hay bị bỏ qua phần 'đăng nhập đúng tài khoản', dẫn tới việc không thấy đủ công cụ."
>
> "Bước hai: tạo hoặc mở Project. Trong giao diện chính, chọn biểu tượng tạo Project bên cạnh mục Projects, chọn `Add Folder` và trỏ tới thư mục làm việc hoặc repository có sẵn trên máy, rồi nhấn `Next / Create`. Điểm cần nhớ: **trỏ đúng thư mục gốc của dự án** — vì mọi thứ về sau, kể cả `AGENTS.md`, đều được nạp từ đó."
>
> "Bước ba: khởi tạo phiên làm việc. Chọn Project vừa tạo, mở `New Conversation`. Kiểm tra đúng tên dự án trong ô nhập — nghe nhỏ nhưng rất quan trọng, vì làm việc nhầm project là lỗi phổ biến của người mới. Sau đó chọn mô hình hiện có và chế độ quyền phù hợp."
>
> "Bước bốn, chỉ khi cần: nếu tài khoản cá nhân của bạn đang hiển thị giao diện Knowledge Work — tức giao diện thiên về tài liệu, không thấy công cụ lập trình — hãy vào `Settings > General > Interface Layout` và chuyển sang **Software Engineering**. Rất nhiều bạn mới mở app rồi hoang mang vì 'không thấy terminal đâu'; thường chỉ là đang ở sai layout."
>
> "Bốn bước này mất khoảng hai phút, và chỉ làm một lần. Nhưng nếu làm sai bước hai hoặc bước ba, mọi bước sau đều lệch."

**Câu chuyển slide:** "Có Project rồi, màn hình sẽ mở ra một giao diện khá nhiều vùng. Đừng lo — chỉ có năm khu vực bạn thực sự cần nhớ."

---

### Slide 6 — Năm khu vực chính trên Antigravity App

**Thời lượng:** ~1,5 phút · **Nhãn:** Hồi 2 · Giao diện · **Mục tiêu:** Nhận diện 5 khu vực và biết khu vực nào dùng để làm gì.

**Thao tác sân khấu:**
- Slide này **không có `data-step`** — mọi thứ hiện ngay, và video tự phát (15 giây, 5 phân đoạn).
- Bấm lần lượt **mục 01 → 05 ở cột trái** (hoặc ghim số trên video, hoặc đoạn thanh tiến trình). Mỗi lần bấm, video tua tới đúng phân đoạn và dòng mô tả dưới video đổi theo — đọc lại ý đó bằng lời của mình.
- Nếu cần đóng băng hình để giảng kỹ: bấm **"Tạm dừng"**. Nếu ghim số che chi tiết: bấm **"Nhãn vị trí"** để ẩn.
- Không bấm `Space` trong lúc đang focus nút, vì sẽ kích hoạt nút thay vì chuyển slide.

**Lời dẫn:**

> "Khu vực 01 — **Projects / Conversations**, cột ngoài cùng bên trái. Đây là nơi chọn đúng dự án và tách cuộc hội thoại riêng cho từng nhiệm vụ độc lập. Nghe có vẻ hình thức, nhưng đây là thói quen quan trọng nhất của người mới: một nhiệm vụ, một conversation. Trộn ba việc vào một khung chat là cách nhanh nhất để tác nhân bị nhiễu ngữ cảnh."
>
> "Khu vực 02 — **Composer**, đáy khung hội thoại ở giữa. Đây là nơi bạn gõ yêu cầu. Có hai ký hiệu bạn sẽ dùng mỗi ngày: gõ `@` để gắn tệp hoặc thư mục, gõ `/` để gọi lệnh. Ở đây cũng có chỗ chọn mô hình và mức quyền — và mức quyền chính là thứ chúng ta sẽ nói kỹ ở phần cuối."
>
> "Khu vực 03 — **Overview và Side panel**, góc trên bên phải. Đây là bảng theo dõi: danh sách tệp thay đổi, cùng các thẻ Review, Files, Terminal, Browser và Artifacts. Bạn không cần nhìn nó liên tục, nhưng khi tác nhân đang chạy thì đây là nơi biết 'nó đang làm gì'."
>
> "Khu vực 04 — **Review (Diff)**, khung giữa cột phải. Đây là nơi bạn đối chiếu từng dòng thay đổi so với trạng thái ban đầu, đọc chi tiết từng tệp, góp ý chỉnh sửa, và chỉ chấp nhận sau khi đã kiểm tra. Câu thần chú: **chưa đọc diff, chưa bấm chấp nhận**."
>
> "Khu vực 05 — **Artifacts**, khung dưới cột phải. Mở `Implementation Plan` để duyệt phương án trước khi tác nhân viết mã; mở `Walkthrough` để xem tổng hợp công việc đã thực hiện. Đây chính là cơ chế minh bạch mà tôi nói ở slide 3, giờ bạn thấy nó nằm ở đâu trên màn hình."
>
> "Tóm lại năm vùng: chọn việc — giao việc — theo dõi — duyệt — kiểm chứng. Một vòng tròn khép kín."

**Câu chuyển slide:** "Bạn đã biết giao diện. Nhưng công cụ mạnh nhất trong giao diện đó chỉ là hai phím: `@` và `/` — cộng thêm vài tổ hợp phím giúp bạn không phải rời bàn phím."

---

### Slide 7 — Thao tác nhanh trong Composer (`@`, `/`) & Phím tắt

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 2 · Thao tác · **Mục tiêu:** Biết cách gắn ngữ cảnh đúng thay vì viết prompt dài, và biết các phím tắt tồn tại.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện khung Composer minh họa + thẻ "Hai ký hiệu điều khiển ngữ cảnh". Chỉ vào các token `/plan`, `@src/app.js`, `@AGENTS.md` trong khung.
- `[CLICK]` → hiện thẻ phím tắt bên phải. Không cần đọc hết 5 dòng; nói 2–3 dòng nổi bật, phần còn lại để khán giả tự xem.

**Lời dẫn:**

> "Nhìn khung Composer nhỏ ở đây — đây là một prompt tốt, và nó ngắn. Thay vì viết mười dòng mô tả dự án, người dùng chỉ gõ `/plan`, rồi `@src/app.js`, rồi `@AGENTS.md`, và một câu yêu cầu bằng tiếng Việt. Ba thứ đó cộng lại đã nói với tác nhân: hãy lập kế hoạch, đây là tệp cần xem, đây là luật của dự án."
>
> "Ký hiệu `@` là **gắn ngữ cảnh**. Nó gắn được tệp, thư mục, quy tắc (rules), thậm chí cả cuộc trò chuyện cũ. Một chi tiết hữu ích: trên tiện ích mở rộng Eclipse IDE, bạn có thể gõ `@terminal` để đưa thẳng nội dung đầu ra và log lỗi vào khung trò chuyện — khỏi phải sao chép log bằng tay."
>
> "Ký hiệu `/` là **mở trình đơn lệnh**. Đây là cách gọi nhanh các quy trình chuẩn: lập kế hoạch, ủy quyền tác vụ, tùy chỉnh tác nhân. Slide tiếp theo sẽ là bản đồ đầy đủ của nhóm lệnh này."
>
> "Còn thẻ bên phải là phím tắt. Đừng cố thuộc hết ngay — chỉ cần biết chúng tồn tại. Hai phím đáng nhớ nhất: `Ctrl/Cmd + K` để tìm kiếm cuộc trò chuyện, và `Ctrl/Cmd + Shift + B` để bật/tắt bảng điều khiển bên. Nếu bạn dùng Antigravity IDE, thêm `Ctrl/Cmd + I` để gọi lệnh ngay tại dòng đang đứng và `Ctrl/Cmd + L` để mở bảng tác nhân bên phải. Trên macOS thì thay `Ctrl` bằng `Cmd` — deck ghi rõ cả hai."

**Câu chuyển slide:** "Và khi bạn gõ dấu `/`, một danh sách lệnh sẽ hiện ra. Danh sách đó trông dài, nhưng người mới chỉ cần nhớ bốn lệnh."

---

### Slide 8 — Bản đồ Slash Commands (`/`)

**Thời lượng:** ~1,5 phút · **Nhãn:** Hồi 2 · Lệnh chuẩn · **Mục tiêu:** Nhớ 4 lệnh cốt lõi; biết 6 nhóm lệnh và cách tra cứu khi cần.

**Thao tác sân khấu:**
- Slide chỉ có một nhịp (`data-step="1"`) và nhịp đó hiện sẵn — **không cần `Space`** để mở nội dung. Toàn bộ 4 thẻ lệnh và 6 tab hiện ngay.
- Bấm **tab Nhóm 01** (mặc định đang mở) → nói `/plan` và `/grill-me`.
- Bấm **tab Nhóm 05** → nói `/diff` và nhóm rà soát phiên.
- Bấm **tab Nhóm 06** → nói `/learn` và nhóm tùy chỉnh.
- Chỉ mở 3 tab này; 3 tab còn lại để dành Q&A. Nhớ bấm ra vùng trống hoặc dùng `→` nếu muốn chuyển slide sau khi bấm tab.

**Lời dẫn:**

> "Bốn lệnh ở hàng trên là bốn lệnh tôi khuyên thuộc lòng ngay hôm nay. `/plan` — khảo sát mã nguồn và tạo `Implementation Plan` để bạn duyệt trước khi sửa mã. `/grill-me` — ngược lại: nó hỏi bạn từng câu để làm rõ yêu cầu trước khi bắt đầu. `/diff` — xem trực tiếp các dòng mã vừa được thêm hoặc sửa. Và `/learn` — biến những chỉnh sửa trong phiên thành quy tắc hoặc Skills để lần sau dùng lại."
>
> "Vì sao đúng bốn lệnh này? Vì chúng phủ đúng bốn thời điểm: trước khi làm, khi chưa rõ yêu cầu, sau khi làm, và sau khi rút được kinh nghiệm."
>
> "Sáu nhóm bên dưới là bản đồ đầy đủ. Nhóm 01 — lập kế hoạch trước khi viết mã, gồm `/plan` và `/grill-me`; đây là nhóm ưu tiên cho người mới. Nhóm 02 — ủy quyền và thực thi tác vụ, với `/goal`, `/swarm`, `/teamwork`… dành cho bài toán nhiều bước; lưu ý `/boost` và `/teamwork` thuộc gói trả phí. Nhóm 03 — kiểm thử và tự động hóa, có `/browser` để giao việc kiểm thử giao diện và chụp ảnh web cho tác nhân trình duyệt. Nhóm 04 — hỗ trợ và tương tác phụ, như `/btw` hỏi câu phụ mà không ngắt mạch tác nhân chính. Nhóm 05 — rà soát và quản lý phiên: `/diff`, `/compact`, `/context`, `/resume`, `/agents`. Nhóm 06 — tùy chỉnh và cấu hình: `/learn`, `/plugin`, `/permissions`, `/effort`, `/usage`."
>
> "Một lưu ý rất dễ sai, in đậm trong khung dưới: trên Antigravity CLI, lệnh `/codesearch` — cùng các tên `/cs`, `/search` — **đã bị loại bỏ**. Nếu ai đó đưa bạn một đoạn hướng dẫn cũ dùng lệnh này, đừng làm theo; hãy yêu cầu trực tiếp tác nhân tìm kiếm trong không gian làm việc."

**Câu chuyển slide:** "Đến đây bạn đã có công cụ và lệnh. Nhưng còn một thứ quyết định tác nhân có làm đúng ngay từ đầu hay không: nó có biết luật của dự án bạn hay không."

---

### Slide 9 — `AGENTS.md` — Luật chơi của dự án cho Agent

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 3 · Chuẩn hóa · **Mục tiêu:** Hiểu `AGENTS.md` là gì, đặt ở đâu, và hai giới hạn bắt buộc phải nhớ.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện thẻ "Nội dung & Vị trí đặt" + sơ đồ cây thư mục. Chỉ vào dòng `AGENTS.md` được tô xanh ở giữa cây.
- `[CLICK]` → hiện thẻ "Hai giới hạn bắt buộc cần nhớ". Nói chậm, rõ hai gạch đầu dòng — đây là phần hay bị hiểu sai nhất.

**Lời dẫn:**

> "`AGENTS.md` là tệp Markdown theo định dạng mở, dành cho tác nhân lập trình. Nó **bổ sung** cho `README.md`, chứ không thay thế. Nếu `README.md` viết cho con người đọc — cách cài đặt, cách chạy — thì `AGENTS.md` viết cho tác nhân: quy ước mã nguồn, lệnh kiểm thử, kiến trúc, và các giới hạn của dự án."
>
> "Ví dụ cụ thể: trong dự án này, `AGENTS.md` quy định dùng tiếng Việt, giữ nguyên các thuật ngữ kỹ thuật, không sửa tệp `.docx` gốc, và phải kiểm tra hiển thị sau mỗi lần sửa slide. Đó là những thứ một tác nhân mới vào dự án sẽ không tự biết — và sẽ làm sai — nếu không được đọc."
>
> "Vị trí: đặt ở **thư mục gốc của dự án**, trước khi giao nhiệm vụ. Antigravity hỗ trợ `AGENTS.md`, `GEMINI.md` và `.agents/rules/*.md`, nạp từ thư mục làm việc tới gốc repository. Sau khi đặt, vào mục **Customizations** của Project để xác nhận quy tắc đã được nạp — đừng cho rằng 'đặt file là xong'."
>
> "Và đây là hai giới hạn bắt buộc. Thứ nhất: `AGENTS.md` chỉ cung cấp ngữ cảnh và quy tắc — **nó không phải bản thân tác nhân và không tự thực thi mã**. Nó giống bản nội quy dán ở cửa văn phòng: có đó thì mọi người biết luật, nhưng bản nội quy không tự làm việc. Thứ hai: **nó không phải cơ chế bảo mật bắt buộc**. Việc giới hạn quyền và kiểm tra trực tiếp vẫn luôn cần thiết. Viết 'cấm xóa dữ liệu' vào file không đồng nghĩa tác nhân không thể xóa nếu bạn cấp quyền."
>
> "Giá trị thật của nó là giảm việc phải lặp lại bối cảnh mỗi lần giao việc — chứ không phải để bạn yên tâm bỏ kiểm tra."

**Câu chuyển slide:** "Nhưng `AGENTS.md` chỉ là một trong bốn tầng chỉ dẫn. Đặt sai tầng là nguồn gốc của những chỉ dẫn trùng lặp và mâu thuẫn."

---

### Slide 10 — Phân biệt 4 tầng chỉ dẫn cho Agent

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 3 · Phân tầng · **Mục tiêu:** Đặt đúng hướng dẫn vào đúng tầng để tránh trùng lặp, mâu thuẫn.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện hai thẻ `Global Rules` và `AGENTS.md` + sơ đồ 4 tầng bên phải (thang thu hẹp dần từ trên xuống).
- `[CLICK]` → hiện hai thẻ `Skills` và `Prompt`. Chỉ tay theo chiều mũi tên "rộng nhất → hẹp nhất" trên sơ đồ.

**Lời dẫn:**

> "Hãy hình dung bốn tầng này như bốn loại giấy tờ khác nhau trong một công ty — và chúng không được lẫn nhau."
>
> "Tầng rộng nhất: **Global Rules**. Đây là sở thích và quy tắc cá nhân của bạn, dùng xuyên suốt nhiều dự án. Ví dụ: 'tôi luôn muốn comment bằng tiếng Việt', 'tôi thích hàm ngắn, tên rõ nghĩa'. Nó đi theo bạn, không thuộc về dự án nào."
>
> "Tầng thứ hai: `AGENTS.md`. Đây là luật **riêng của từng dự án**: kiến trúc, lệnh kiểm thử, quy ước mã nguồn, giới hạn. Cái này không mang sang dự án khác — và không nên mang sang."
>
> "Tầng thứ ba: **Skills**. Đây là những thủ tục lặp lại gồm nhiều bước, được đóng gói để tái sử dụng nhất quán. Nếu `AGENTS.md` nói 'luật là gì', thì Skills nói 'quy trình làm thế nào'. Ví dụ: quy trình kiểm tra slide trước khi xuất bản, gồm 5 bước cố định."
>
> "Tầng hẹp nhất: **Prompt**. Đây là yêu cầu cụ thể cho nhiệm vụ ngay lúc này — 'sửa lỗi này', 'thêm test cho hàm kia'. Nó chỉ sống trong một lần giao việc."
>
> "Vì sao phải phân tầng? Vì nếu bạn nhét sở thích cá nhân vào `AGENTS.md` của từng dự án, bạn sẽ phải sửa ở mọi nơi mỗi khi đổi ý. Còn nếu bạn nhét luật dự án vào Prompt, bạn sẽ phải gõ lại mỗi lần — và sẽ có lúc quên. Nguyên tắc rất đơn giản: **cái gì càng ít thay đổi thì đặt ở tầng càng rộng**."

**Câu chuyển slide:** "Đúng tầng rồi, nhưng vẫn còn câu hỏi lớn nhất: làm sao để tác nhân mạnh mà không nguy hiểm? Đây là slide tôi muốn bạn nhớ lâu nhất."

---

### Slide 11 — Quyền an toàn & 5 nguyên tắc làm việc hiệu quả

**Thời lượng:** ~1,5 phút · **Nhãn:** Hồi 3 · An toàn · **Mục tiêu:** Nắm hàng rào mặc định và 5 nguyên tắc; biết tự hỏi 3 câu trước khi cấp quyền.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện cột trái — thẻ "Request Review + Sandbox & Deny bí mật" và callout 3 câu hỏi.
- `[CLICK]` → hiện cột phải — nguyên tắc 03, 04, 05.
- Khi nói 3 câu hỏi, giơ tay đếm 1–2–3 để khán giả nhớ như một nghi thức.

**Lời dẫn:**

> "Nguyên tắc thứ nhất: giữ **`Request Review`** làm mặc định — nghĩa là tác nhân phải xin duyệt trước các thao tác nhạy cảm — và duy trì sandbox khi có thể. Đây là hàng rào mặc định, đừng tắt vì thấy phiền."
>
> "Nguyên tắc thứ hai: cấu hình **Deny** cho những tệp chứa bí mật — tệp cấu hình môi trường `.env`, khóa API, thông tin xác thực — trước khi giao quyền đọc/ghi. Và chỉ cấp **quyền tối thiểu cần thiết** cho bài thử nghiệm. Đừng mở dự án chứa dữ liệu mật, token hay khóa API chỉ để 'thử cho biết'."
>
> "Một điều cấm rất cụ thể: **không bật Turbo hay Always proceed** với kho mã nguồn chưa rõ độ tin cậy. Lý do không phải là tác nhân kém, mà là mã độc có thể ẩn trong chú thích hoặc tài liệu bên ngoài — và chế độ tự động chạy sẽ không cho bạn cơ hội đọc trước."
>
> "Trước khi bấm Xác nhận bất kỳ hộp thoại cấp quyền nào, hãy tự hỏi đúng ba câu — và đây là thứ tôi muốn các bạn mang về: **Một, lệnh nào sắp chạy? Hai, tệp hoặc thư mục nào sẽ bị ảnh hưởng? Ba, tác vụ này có cần truy cập mạng không?** Nếu không trả lời được cả ba, đừng bấm."
>
> "Ba nguyên tắc còn lại ngắn gọn hơn. Nguyên tắc ba: mở đầu tác vụ phức tạp bằng `/plan` — rà soát và chốt phương án trước khi tác nhân sửa mã. Nguyên tắc bốn: **kiểm chứng độc lập** — dùng `/diff`, dùng trình biên dịch, dùng kiểm thử; đừng chỉ dựa vào thông báo 'đã hoàn thành' của tác nhân. Nguyên tắc năm: tích lũy lâu dài — dùng `/learn` hoặc tệp Markdown để xây `Skills` và quy tắc dự án, thay vì viết đi viết lại những câu lệnh dài."
>
> "Nếu chỉ nhớ một câu: **con người là lớp kiểm duyệt cuối cùng — không phải lớp trang trí.**"

**Câu chuyển slide:** "Năm nguyên tắc này nghe trừu tượng, nên hãy xem chúng chạy thật trong một tác vụ cụ thể, mất đúng một phút."

---

### Slide 12 — Hành trình 1 tác vụ mẫu: Sửa lỗi & thêm kiểm thử

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 4 · Thực chiến · **Mục tiêu:** Ghép toàn bộ khái niệm trước đó thành một dòng chảy duy nhất từ lúc giao việc tới lúc nghiệm thu.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện bước 01, 02, 03 (ba thẻ đầu). Kể theo trình tự, dừng ở mỗi thẻ một nhịp.
- `[CLICK]` → hiện bước 04, 05 + callout "Điểm mấu chốt". Đọc chậm phần callout vì đây là câu kết của cả hồi.

**Lời dẫn:**

> "Bài toán: một nút đăng nhập hiển thị sai hướng, và dự án chưa có kiểm thử cho phần này."
>
> "Bước 01 — **Giao việc**. Trong Composer, tôi gõ `/plan`, gắn `@src/app.js` và `@AGENTS.md`, rồi viết một câu: 'Sửa lỗi hiển thị nút đăng nhập và bổ sung kiểm thử tự động'. Không cần mười dòng mô tả — `AGENTS.md` đã nói luật dự án, `@` đã chỉ đúng tệp, `/plan` đã yêu cầu lập kế hoạch."
>
> "Bước 02 — **Duyệt kế hoạch**. Mở `Artifacts`, đọc `Implementation Plan`: tác nhân định sửa tệp nào, thêm test ở đâu, có đụng vào phần nào khác không. Nếu sai hướng, đây là lúc rẻ nhất để nói 'không' — trước khi một dòng mã nào bị viết."
>
> "Bước 03 — **Duyệt quyền**. Khi tác nhân muốn chạy lệnh kiểm thử, hộp thoại `Request Review` hiện lên. Áp đúng ba câu hỏi: lệnh gì, ảnh hưởng tệp nào, có cần mạng không. Ở đây thường chỉ là lệnh chạy test trong sandbox — nhưng vẫn phải đọc."
>
> "Bước 04 — **Rà soát mã**. Mở `Review (Diff)` hoặc gõ `/diff`. Đọc từng dòng thay đổi: dòng nào thêm, dòng nào sửa. Nếu cần chỉnh, góp ý ngay tại đây thay vì chấp nhận rồi sửa lại."
>
> "Bước 05 — **Kiểm chứng**. Đọc `Walkthrough` để xem tổng hợp công việc, rồi tự chạy kiểm thử một lần nữa. Chỉ khi cả hai khớp nhau mới chấp nhận."
>
> "Và đây là điểm mấu chốt, xin đọc nguyên văn: **toàn bộ quá trình đều có dấu vết rõ ràng — con người kiểm soát ở đầu vào (`/plan`), ở điểm nhạy cảm (`Request Review`) và ở đầu ra (`Diff` + `Walkthrough`).** Ba chốt chặn, không phải một."

**Câu chuyển slide:** "Một tác vụ, năm bước, ba chốt chặn. Ghép lại, chúng ta có quy trình chuẩn — và một thông điệp cần nhắc lại lần cuối."

---

### Slide 13 — Quy trình làm việc chuẩn & Thông điệp cốt lõi

**Thời lượng:** ~1 phút · **Nhãn:** Hồi 4 · Tổng kết · **Mục tiêu:** Chốt quy trình 5 bước, đọc câu trích dẫn trọng tâm, gửi 3 kỹ năng và mời Q&A.

**Thao tác sân khấu:**
- Vào slide: nhịp 1 hiện dải 5 thẻ quy trình. Đọc lướt, không giảng lại từng thẻ.
- `[CLICK]` → hiện câu trích dẫn lớn + dòng 3 kỹ năng và 2 đường dẫn tài liệu. Dừng hẳn, nhìn khán giả khi đọc trích dẫn.
- Kết thúc: mời Q&A, có thể mở `G` để khán giả chọn slide muốn hỏi lại.

**Lời dẫn:**

> "Quy trình chuẩn, năm bước, rất dễ nhớ: **Mở đúng Project** — tách hội thoại theo từng nhiệm vụ. **Thiết lập quyền an toàn** — giữ `Request Review` và sandbox. **Chuẩn bị `AGENTS.md`** — đặt quy ước và giới hạn của dự án. **Giao nhiệm vụ và duyệt kế hoạch** — dùng `/plan` trước khi sửa mã. **Kiểm chứng** — rà soát `Review` và `Artifacts`."
>
> "Năm bước này tương ứng đúng năm khu vực giao diện các bạn vừa xem ở slide 6. Đó không phải trùng hợp — giao diện được thiết kế để quy trình này diễn ra tự nhiên."
>
> "Và đây là câu tôi muốn để lại: **'Giá trị của Antigravity không nằm ở số dòng mã sinh ra, mà ở khả năng hỗ trợ hoàn thành nhiệm vụ có thể kiểm chứng.'**"
>
> "Đằng sau câu đó là một thông điệp lớn hơn: làm chủ công cụ AI **không đồng nghĩa** với việc phó mặc toàn bộ công việc cho trí tuệ nhân tạo. Kỹ năng cốt lõi của người học và lập trình viên trong giai đoạn mới chỉ có ba: **phân rã bài toán**, **đặt giới hạn quyền hợp lý**, và **duy trì năng lực kiểm chứng độc lập**."
>
> "Ba kỹ năng đó không lỗi thời khi mô hình mạnh lên — ngược lại, chúng càng quan trọng hơn. Vì khi AI làm được nhiều hơn, thứ phân biệt người làm tốt và người làm ẩu chính là khả năng đặt đúng bài toán và kiểm chứng đúng chỗ."
>
> "Tài liệu chính thức nằm ở hai đường dẫn trên slide: `antigravity.google/docs/getting-started/` cho phần cài đặt, giao diện và `agy`; `antigravity.google/docs/mcp/` cho MCP. Cảm ơn các bạn đã lắng nghe — tôi sẵn sàng nhận câu hỏi."

---

## 3. PHỤ LỤC Q&A DỰ PHÒNG

### Câu 1 — Antigravity khác gì ChatGPT hay một trợ lý code thông thường?

**Trả lời ngắn:** Khác ở chỗ nó làm việc theo **nhiệm vụ**, không theo **câu hỏi**. Tác nhân tương tác trực tiếp với mã nguồn, terminal và trình duyệt, rồi xuất ra `Artifacts` để bạn duyệt — `Implementation Plan` trước khi viết mã, `Walkthrough` sau khi xong. Điểm khác biệt không phải "chat hay hơn" mà là **minh bạch và kiểm chứng được**.

### Câu 2 — Tôi có bắt buộc phải viết `AGENTS.md` không? Nó có bảo vệ tôi khỏi tác nhân làm sai không?

**Trả lời ngắn:** Không bắt buộc, nhưng rất nên có nếu dự án có quy ước riêng — nó giúp giảm việc phải lặp lại bối cảnh mỗi lần giao việc. Tuyệt đối **không** xem nó là cơ chế bảo mật: `AGENTS.md` chỉ cung cấp ngữ cảnh và quy tắc, **không phải bản thân tác nhân và không tự thực thi mã**. Giới hạn quyền, `Request Review` và kiểm tra trực tiếp vẫn luôn cần thiết.

### Câu 3 — Khi nào dùng `/plan`, khi nào dùng `/grill-me`? Người mới cần nhớ bao nhiêu lệnh?

**Trả lời ngắn:** `/plan` khi bạn đã biết mình muốn gì nhưng muốn xem phương án trước khi sửa mã. `/grill-me` khi yêu cầu còn mơ hồ — nó hỏi từng câu để làm rõ trước khi bắt đầu. Người mới chỉ cần nhớ **4 lệnh**: `/plan`, `/grill-me`, `/diff`, `/learn`. Các nhóm còn lại (ủy quyền, kiểm thử, cấu hình…) cứ mở bảng lệnh bằng dấu `/` khi cần. Lưu ý thêm: trên Antigravity CLI, `/codesearch` (`/cs`, `/search`) **đã bị loại bỏ** — hãy yêu cầu tác nhân tìm trực tiếp trong không gian làm việc.

### Câu 4 — Tác nhân có tự chạy lệnh nguy hiểm hoặc làm hỏng mã của tôi không?

**Trả lời ngắn:** Mặc định có hàng rào: giữ **`Request Review`** và sandbox, cấu hình **Deny** cho `.env`, khóa API và thông tin xác thực, chỉ cấp quyền tối thiểu. Trước mỗi hộp thoại xác nhận, tự hỏi ba câu: **lệnh nào sắp chạy — tệp/thư mục nào bị ảnh hưởng — có cần truy cập mạng không**. Và đừng bật Turbo hay Always proceed với kho mã chưa rõ độ tin cậy, vì mã độc có thể ẩn trong chú thích hoặc tài liệu bên ngoài.

### Câu 5 — `agy` CLI có thay thế Antigravity App không? Tôi nên học cái nào trước?

**Trả lời ngắn:** Không thay thế — cùng một năng lực tác nhân, khác bề mặt làm việc. Học **Antigravity App trước** để thấy rõ 5 khu vực và cơ chế `Artifacts`; sau đó dùng `agy` khi muốn ở lại terminal: `agy` mở giao diện dòng lệnh tương tác (TUI), `agy -i "nội dung"` khởi chạy kèm yêu cầu ban đầu, `agy -p "nội dung"` chạy nhanh một lệnh đơn lẻ. MCP thì dùng được trên cả App, CLI, IDE và SDK, nên kỹ năng cấu hình MCP không bị lệch khi đổi bề mặt.

---

## 4. GHI CHÚ BIÊN SOẠN

- **Không sửa tệp nguồn:** Kịch bản này chỉ đọc và đối chiếu `AGENTS.md`, `bao-cao-ai-agent-antigravity-v3.md` và `thuyet-trinh-electric-studio.html`; không thay đổi bất kỳ tệp `.docx`, `.md` hay `.html` nào đang có.
- **Con số lệnh:** dòng dẫn trên Slide 8 ghi "đủ 22 lệnh", trong khi Bảng 1 của báo cáo liệt kê 24 lệnh thuộc 6 nhóm. Kịch bản vì vậy **không đọc con số tổng**, chỉ nói "sáu nhóm lệnh" và "bốn lệnh cốt lõi" để không mâu thuẫn với nguồn sự thật. Nếu cần nhắc con số, hãy nói "đủ các lệnh trong Bảng 1 của báo cáo".
- **Nhãn hồi:** deck hiển thị 4 hồi (Mở đầu, Hồi 1 → Hồi 4) trong khi kịch bản gom thành 3 hồi lớn; xem mục 1.2 để biết cách quy đổi.
- **Không kiểm tra trình duyệt:** theo `AGENTS.md`, bước kiểm tra hiển thị 16:9 chỉ bắt buộc sau khi chỉnh sửa file `.html`. Tài liệu này là tệp Markdown mới nên không phát sinh nghĩa vụ đó.
