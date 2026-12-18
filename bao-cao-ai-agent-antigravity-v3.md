**BÁO CÁO CHUYÊN ĐỀ**

**Tổng quan về Google Antigravity: Tư duy Agent-First và Hướng dẫn sử dụng cơ bản**

Mục tiêu và phạm vi: Giới thiệu tổng quan và hướng dẫn sử dụng cơ bản Google Antigravity dành cho người mới bắt đầu, lấy thao tác trên Antigravity App (desktop) làm trọng tâm và giới thiệu khái quát vai trò của AGENTS.md. Giao diện IDE, phiên bản cũ hoặc tài khoản doanh nghiệp có thể khác.

# 1. Kiến thức nền: AI Agent và tư duy Agent-First

AI Agent là hệ thống sử dụng trí tuệ nhân tạo để hướng tới mục tiêu thông qua khả năng suy luận, lựa chọn công cụ, thực thi hành động và tự điều chỉnh theo phản hồi. Khác với cách chỉ hỏi AI để nhận một đoạn mã rời rạc, người dùng có thể giao cho tác nhân một nhiệm vụ trọn vẹn như sửa lỗi hoặc bổ sung tính năng, sau đó theo dõi và kiểm tra quá trình tác nhân thực hiện.

Trong tài liệu này, Agent-First được hiểu là phương pháp tổ chức công việc theo mục tiêu: con người đặt yêu cầu và giới hạn; tác nhân lập kế hoạch, thực thi và kiểm tra; con người duyệt kết quả cuối cùng. Đây là một cách tiếp cận quy trình làm việc, không phải một chuẩn kỹ thuật bắt buộc.

# 2. Google Antigravity là gì? Hệ sinh thái, agy và giao thức MCP

Google Antigravity là nền tảng phát triển phần mềm tích hợp AI Agent do Google giới thiệu vào tháng 11/2025, mang lại trải nghiệm làm việc theo nhiệm vụ cùng hệ thống công cụ tương tác trực tiếp với mã nguồn, terminal và trình duyệt. Điểm khác biệt cốt lõi của nền tảng là cơ chế cho phép người dùng xem xét kế hoạch triển khai và các bằng chứng thực hiện (Artifacts), thay vì chỉ nhận văn bản trả lời thụ động từ khung trò chuyện thông thường.

Ngoài ứng dụng máy tính (Antigravity App), tiện ích mở rộng cho các trình soạn thảo (IDE extensions) và giao diện web, hệ sinh thái này còn gồm hai thành phần mở rộng quan trọng:

- Công cụ dòng lệnh agy (Antigravity CLI): Cho phép lập trình viên đưa toàn bộ khả năng suy luận, thực thi và điều phối tác nhân của Antigravity trực tiếp vào cửa sổ terminal. Người dùng có thể gõ lệnh agy trong thư mục dự án để mở giao diện dòng lệnh tương tác (TUI), dùng agy -i "nội dung" để khởi chạy kèm yêu cầu ban đầu, hoặc agy -p "nội dung" để chạy nhanh một câu lệnh đơn lẻ và nhận kết quả ngay.
- Giao thức MCP (Model Context Protocol): Là một chuẩn mở được Antigravity hỗ trợ trên cả App, CLI, IDE và SDK, đóng vai trò cầu nối an toàn giữa tác nhân AI với các công cụ cục bộ, cơ sở dữ liệu (như SQLite, Neon, Supabase) và các API bên ngoài. Thay vì phải sao chép thủ công cấu trúc dữ liệu hay nhật ký lỗi vào khung trò chuyện, MCP giúp tác nhân lấy ngữ cảnh thời gian thực và thực thi tác vụ bên ngoài (với cơ chế hỏi xác nhận mặc định trước khi chạy), đồng thời cho phép quản lý dễ dàng qua cửa hàng MCP tích hợp hoặc tệp cấu hình mcp_config.json.

# 3. Cài đặt và khởi tạo dự án cơ bản

- Cài đặt ứng dụng: Truy cập trang tải chính thức tại antigravity.google/download, chọn phiên bản phù hợp với hệ điều hành, cài đặt và mở Antigravity App, sau đó đăng nhập bằng tài khoản Google phù hợp.
- Tạo hoặc mở dự án: Trong giao diện chính, chọn biểu tượng tạo Project bên cạnh mục Projects, chọn Add Folder và trỏ đến thư mục làm việc hoặc repository có sẵn trên máy, rồi nhấn Next / Create.
- Khởi tạo phiên làm việc: Chọn Project vừa tạo và mở New Conversation. Kiểm tra đúng tên dự án trong ô nhập, chọn mô hình hiện có và chế độ quyền phù hợp.
- Chuyển đổi giao diện (nếu cần): Nếu tài khoản cá nhân đang hiển thị giao diện Knowledge Work, vào Settings > General > Interface Layout và chuyển sang Software Engineering để hiển thị đầy đủ công cụ lập trình.

# 4. Làm quen với giao diện và các thao tác chính

## 4.1. Các khu vực chính trên giao diện Antigravity App

Khi bắt đầu sử dụng Antigravity App, người dùng cần nắm rõ năm khu vực chức năng cơ bản sau:

- Projects / Conversations: Mở đúng dự án và tạo cuộc hội thoại riêng cho từng nhiệm vụ độc lập để tránh nhiễu ngữ cảnh.
- Composer: Khu vực nhập yêu cầu; hỗ trợ ký hiệu @ để gắn tệp hoặc thư mục liên quan, ký hiệu / để gọi nhanh lệnh, đồng thời cho phép chọn mô hình và mức quyền.
- Overview và Side panel: Theo dõi danh sách tệp thay đổi cùng các thẻ Review, Files, Terminal, Browser và Artifacts ngay cạnh khung hội thoại.
- Review: Xem các thay đổi so với trạng thái ban đầu (diff), đọc chi tiết từng tệp, góp ý chỉnh sửa và chấp nhận thay đổi sau khi đã kiểm tra.
- Artifacts: Mở Implementation Plan để duyệt phương án trước khi tác nhân viết mã và mở Walkthrough để xem tổng hợp công việc đã thực hiện.

## 4.2. Thiết lập quyền trước khi cho tác nhân làm việc

Mở Settings (hoặc bộ chọn quyền ngay trong Composer) và giữ chế độ Request Review (yêu cầu duyệt thao tác nhạy cảm), đồng thời duy trì sandbox khi có thể. Không bật Turbo hay cấp quyền tự động không giới hạn chỉ để thử nghiệm nhanh.

Trước khi xác nhận một yêu cầu cấp quyền, luôn đọc kỹ lệnh nào sắp chạy, tệp hoặc thư mục nào sẽ bị ảnh hưởng và tác vụ có cần truy cập mạng hay không. Chỉ cấp quyền tối thiểu cần thiết cho bài thử nghiệm và không mở dự án chứa dữ liệu mật, token hoặc khóa API.

## 4.3. Thao tác điều khiển ngữ cảnh và phím tắt thông dụng

- Ký hiệu @: Gắn kèm tệp tin, thư mục, quy tắc (rules) hoặc cuộc trò chuyện cũ vào ngữ cảnh. Trên tiện ích mở rộng Eclipse IDE, người dùng có thể gõ @terminal để đưa trực tiếp nội dung đầu ra và log lỗi vào khung trò chuyện.
- Ký hiệu /: Mở trình đơn lệnh dấu gạch chéo (slash commands) để kích hoạt nhanh các quy trình lập kế hoạch, ủy quyền tác vụ hoặc tùy chỉnh tác nhân.
- Phím tắt thường dùng: Cmd+K / Ctrl+K để tìm kiếm cuộc trò chuyện; Cmd+Shift+B / Ctrl+Shift+B để bật hoặc tắt bảng điều khiển bên; Cmd+Shift+M / Ctrl+Shift+M để phóng to bảng điều khiển bên. Trong Antigravity IDE: Cmd+I / Ctrl+I để gọi lệnh cùng dòng và Cmd+L / Ctrl+L để mở bảng tác nhân bên phải.

## 4.4. Nhóm lệnh dấu gạch chéo (Slash commands) quan trọng

Hệ thống lệnh dấu gạch chéo giúp kiểm soát chính xác cách tác nhân làm việc thay vì viết những câu lệnh quá dài. Bảng 1 tổng hợp sáu nhóm lệnh trọng tâm trên Google Antigravity, trong đó nhóm lập kế hoạch và nhóm rà soát phiên đóng vai trò quan trọng để giữ an toàn.

**Bảng 1. Các nhóm lệnh dấu gạch chéo phổ biến trên Google Antigravity**

| Nhóm chức năng | Lệnh tiêu biểu | Công dụng chính | Nền tảng hỗ trợ |
| --- | --- | --- | --- |
| Lập kế hoạch trước khi viết mã | /plan, /grill-me | /plan khảo sát mã nguồn và tạo kế hoạch có thể duyệt trước khi sửa mã. /grill-me hỏi từng câu làm rõ yêu cầu trước khi bắt đầu. | App, CLI, IDE extensions |
| Ủy quyền và thực thi tác vụ | /goal, /boost, /swarm, /teamwork, /run-workflow | /goal tự chạy đến khi đạt mục tiêu kiểm chứng. /swarm chia việc giữa các tác nhân. /boost và /teamwork dành cho gói trả phí với bài toán lớn. | App, CLI, IDE extensions (tùy lệnh) |
| Kiểm thử và tự động hóa | /browser, /automation, /schedule | /browser giao việc kiểm thử giao diện và chụp ảnh web cho tác nhân trình duyệt. /automation và /schedule tạo tác vụ định kỳ chạy nền. | App, CLI, Web (tùy lệnh) |
| Hỗ trợ và tương tác phụ | /btw, /voice, /generative_ui, /antigravity-guide | /btw hỏi câu hỏi phụ mà không làm gián đoạn tác nhân chính. /voice ra lệnh bằng giọng nói. /generative_ui dựng biểu đồ hoặc widget tương tác. | App, CLI (tùy lệnh) |
| Rà soát và quản lý phiên | /diff, /compact, /context, /resume, /agents | Xem thay đổi mã (/diff), tóm tắt phiên để tiết kiệm ngữ cảnh (/compact), theo dõi mức dùng ngữ cảnh (/context) và quản lý tác nhân phụ (/agents). | App, CLI (tùy lệnh) |
| Tùy chỉnh và cấu hình | /learn, /plugin, /permissions, /effort, /usage | /learn biến chỉnh sửa trong phiên thành quy tắc hoặc kỹ năng mới. /plugin quản lý tiện ích Marketplace. /permissions, /effort, /usage quản lý quyền và hạn mức. | App, CLI, IDE extensions (tùy lệnh) |

Lưu ý đối với Antigravity CLI: Lệnh /codesearch (cùng các tên gọi khác như /cs, /search) đã bị loại bỏ khỏi CLI; người dùng có thể yêu cầu trực tiếp tác nhân tìm kiếm trong không gian làm việc.

# 5. Giới thiệu khái quát về AGENTS.md

## 5.1. AGENTS.md là gì và đặt ở đâu?

AGENTS.md là tệp Markdown theo định dạng mở dành cho tác nhân lập trình, bổ sung cho README.md bằng các quy ước mã nguồn, lệnh kiểm thử, kiến trúc và giới hạn của dự án. Tệp này đóng vai trò cung cấp ngữ cảnh và quy tắc làm việc, không phải bản thân tác nhân và không tự thực thi mã.

Người dùng nên đặt tệp AGENTS.md ở thư mục gốc của dự án trước khi giao nhiệm vụ, sau đó kiểm tra mục Customizations của Project để xác nhận quy tắc đã được nạp. Antigravity hỗ trợ AGENTS.md, GEMINI.md và .agents/rules/*.md từ thư mục làm việc tới gốc repository.

## 5.2. Phân biệt chỉ dẫn theo mục đích sử dụng

Để tránh viết trùng lặp hoặc mâu thuẫn khi hướng dẫn tác nhân, cần phân biệt rõ bốn tầng chỉ dẫn:

- AGENTS.md: Dành cho quy định và quy ước áp dụng cho riêng từng dự án.
- Global Rules: Dành cho sở thích và quy tắc cá nhân dùng xuyên suốt nhiều dự án.
- Prompt: Dành cho yêu cầu nhiệm vụ cụ thể ở thời điểm hiện tại.
- Skills: Dành cho các thủ tục lặp lại gồm nhiều bước.

AGENTS.md giúp giảm việc phải lặp lại bối cảnh mỗi lần giao việc, nhưng không phải cơ chế bảo mật bắt buộc; việc giới hạn quyền và kiểm tra trực tiếp vẫn luôn cần thiết.

# 6. Nguyên tắc sử dụng hiệu quả và an toàn

- Giữ chế độ Request Review làm mặc định và khởi đầu các tác vụ phức tạp bằng lệnh /plan để rà soát phương án trước khi tác nhân sửa mã.
- Tách biệt cấu hình Deny cho các tệp chứa bí mật như tệp cấu hình môi trường (.env), khóa API và thông tin xác thực trước khi giao quyền đọc/ghi cho tác nhân.
- Không bật chế độ Turbo hoặc Always proceed đối với kho mã nguồn chưa rõ độ tin cậy nhằm giảm thiểu rủi ro từ mã độc ẩn trong chú thích hoặc tài liệu bên ngoài.
- Luôn kiểm chứng độc lập bằng công cụ rà soát mã (/diff), trình biên dịch hoặc kiểm thử trước khi chấp nhận kết quả; không chỉ dựa vào thông báo hoàn thành của tác nhân.
- Chủ động xây dựng kỹ năng (Skills) và quy tắc theo từng dự án bằng lệnh /learn hoặc tệp Markdown thay vì phụ thuộc hoàn toàn vào câu lệnh dài lặp đi lặp lại.

# 7. Kết luận

Quy trình làm việc cơ bản: Mở đúng dự án -> Thiết lập quyền an toàn -> Chuẩn bị chỉ dẫn (AGENTS.md) -> Giao nhiệm vụ và duyệt kế hoạch -> Kiểm tra kết quả qua Review và Artifacts. Giá trị của Antigravity không nằm ở số dòng mã sinh ra, mà ở khả năng hỗ trợ hoàn thành nhiệm vụ có thể kiểm chứng.

Google Antigravity là đại diện tiêu biểu cho quá trình chuyển dịch từ lập trình có trợ lý AI sang tư duy ưu tiên tác nhân (agent-first). Bằng việc kết hợp ứng dụng điều phối tác nhân, tiện ích mở rộng IDE, công cụ dòng lệnh agy, cơ chế Artifacts minh bạch cùng giao thức MCP, nền tảng này giúp mở rộng đáng kể hiệu suất làm việc.

Tuy nhiên, làm chủ công cụ AI không đồng nghĩa với việc phó mặc toàn bộ công việc cho trí tuệ nhân tạo. Kỹ năng cốt lõi của người học và lập trình viên trong giai đoạn mới là khả năng phân rã bài toán, đặt giới hạn quyền hợp lý và duy trì năng lực kiểm chứng độc lập.

# Tài liệu tham khảo

- Google Antigravity Documentation — Get started (Cài đặt, giao diện và công cụ dòng lệnh agy): https://antigravity.google/docs/getting-started/
- Google Antigravity Documentation — Model Context Protocol (MCP): https://antigravity.google/docs/mcp/

Ghi chú: Bạn có thể bổ sung thêm danh sách các nguồn trích dẫn từ bản nháp gốc vào mục này nếu cần dẫn chiếu chi tiết khi trình bày.
