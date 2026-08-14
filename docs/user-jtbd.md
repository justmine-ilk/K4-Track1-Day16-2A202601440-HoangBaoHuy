# Step 2 — User, JTBD & Switching Cost

## 1. Early adopters vs Current users

| Dimension | Early adopters (2023 – giữa 2024) | Current users (2025 – 2026) |
|---|---|---|
| **Persona cụ thể** | Nghiên cứu sinh Mỹ đang viết literature review, có 40 bài báo PDF trong một folder Drive; hoặc nhà báo/tác giả sách đang xử lý một khối tài liệu gốc (ví dụ được nhắc: Walter Isaacson dùng NotebookLM khi nghiên cứu về Marie Curie — S25) | Ba nhóm song song: **(a) người học/nhân viên văn phòng** nghe Audio Overview khi đi làm; **(b) creator/educator** biến video-tài liệu dài thành slide/video để dạy lại (S21); **(c) team doanh nghiệp** dùng notebook chung trong Workspace (S12) |
| **Context làm việc** | Ngồi desktop, phiên làm việc dài, một chủ đề sâu | Xen kẽ desktop và mobile, phiên ngắn, nhiều chủ đề song song |
| **Trigger dùng sản phẩm** | "Tôi có một đống tài liệu phải đọc mà không có thời gian đọc hết" | "Tôi cần **giao ra** một thứ gì đó từ đống tài liệu này" — bản brief, slide, podcast, report cho sếp/lớp/team |
| **JTBD chính** | Hiểu & kiểm chứng | Tổng hợp, sản xuất & chia sẻ |
| **Cách họ dùng** | Upload PDF → hỏi → đọc citation → copy vào Docs | Nạp nguồn đa định dạng (kể cả share từ điện thoại) → sinh artifact trong Studio → chỉnh bằng prompt → share notebook cho người khác |
| **Pain trước sản phẩm** | ChatGPT trả lời trôi chảy nhưng bịa nguồn, không dám dùng | Đọc/xem thì kịp, nhưng **chuyển hoá** thành deliverable mất hàng giờ |
| **Alternative trước đó** | Ctrl+F trong PDF, highlight thủ công, ChatPDF, dán từng đoạn vào ChatGPT | Tự soạn slide, tự viết script, thuê người dựng video, hoặc chấp nhận không làm |
| **Evidence** | S01, S02, S25, S26 | S08, S09, S11, S12, S15, S21, S23 |

> **Ghi chú phương pháp:** nhóm cố ý **không dùng số liệu phần trăm** cho phân bố tệp user. Con số lưu hành trên web không truy được về báo cáo gốc nên đã bị loại (V7 trong `sources.md`); mô tả ở trên là định tính, dựa trên loại hành vi quan sát được trong community.

## 2. Segment shift

**Milestone gây/đánh dấu sự dịch chuyển:** **M4** (Audio Overview, 2024-09) — điểm gãy chính; củng cố bởi **M6** (mobile) và **M7** (Video/Studio).
**Từ segment:** Người làm nghiên cứu chuyên sâu, chấp nhận ma sát cao để đổi lấy độ chính xác — nhóm nhỏ, động lực mạnh.
**Sang segment:** Người dùng phổ thông có tài liệu cần xử lý — sinh viên, nhân viên văn phòng, creator, và gần đây là **nhóm làm việc** (M8 sharing).
**Evidence:** S05, S08, S12, S15, S24

**Vì sao dịch chuyển xảy ra?**

Ba lớp nguyên nhân xếp chồng:

1. **M4 hạ ngưỡng nỗ lực xuống gần bằng 0.** Trước Audio Overview, muốn hưởng giá trị sản phẩm bạn vẫn phải *đọc* — tức vẫn cần động lực nghiên cứu. Sau đó, bạn chỉ cần *nghe*. Việc này mở sản phẩm cho những người có tài liệu nhưng không có ý chí ngồi đọc — một tệp lớn hơn nhiều lần.
2. **M6 mở khung giờ mới.** Không phải giành thêm thời gian ngồi bàn, mà chiếm những khoảng thời gian trước đây bất khả dụng cho việc học: lái xe, đi bộ, tập gym.
3. **M7–M8 đổi mục đích sử dụng.** Khi user tạo ra deliverable và chia sẻ được, sản phẩm len vào quy trình làm việc nhóm — kéo theo cả người chưa từng chủ động tìm đến nó.

**Điểm cần chú ý:** đây là **mở rộng chồng lên**, không phải thay thế. Tệp researcher ban đầu không rời đi; họ vẫn được phục vụ bởi chính cơ chế grounding từ M1. Đó là lý do sản phẩm mở rộng được mà không loãng định vị.

## 3. JTBD

Template: *Khi **[situation]**, tôi muốn **[motivation/job]**, để tôi có thể **[desired outcome]**.*

### Early adopter JTBD

> Khi **tôi phải đưa ra kết luận dựa trên một khối tài liệu mà tôi không đủ thời gian đọc hết**, tôi muốn **hỏi thẳng vào tài liệu và thấy được câu trả lời đến từ đoạn nào**, để tôi có thể **dùng kết luận đó cho việc thật mà vẫn chịu trách nhiệm được về nguồn**.

### Current user JTBD

> Khi **tôi có một đống nguồn và một hạn chót phải giao ra thứ gì đó cho người khác**, tôi muốn **biến nguồn đó thành đúng định dạng người nhận cần — bản nghe, video, slide hay report — và sửa được nếu chưa ưng**, để tôi có thể **giao đúng hạn mà không phải bỏ nhiều giờ chuyển hoá thủ công**.

### JTBD phụ — nhóm doanh nghiệp (mới nổi từ M8)

> Khi **tri thức của team nằm rải rác trong Drive và trong đầu vài người**, tôi muốn **có một không gian nguồn dùng chung mà cả team hỏi được và câu trả lời luôn truy về tài liệu nội bộ**, để tôi có thể **giảm việc hỏi đi hỏi lại và giảm rủi ro trả lời sai**.

### Trước đó họ làm việc này bằng cách nào?

- Đọc thủ công + highlight + tự tóm tắt vào Google Docs.
- Dán từng đoạn vào ChatGPT — trả lời hay nhưng không truy được nguồn, phải fact-check lại thủ công.
- ChatPDF / Custom GPTs — giải quyết được một file, đuối khi cần tổng hợp nhiều nguồn.
- Với phần sản xuất: tự soạn slide, tự viết script, hoặc **đơn giản là không làm** (đây mới là "đối thủ" lớn nhất — non-consumption).

> **Lưu ý cách viết:** JTBD ở trên cố tình không nhắc tên tính năng. "Tôi muốn có Audio Overview" là feature; "tôi muốn hiểu tài liệu trong lúc di chuyển" mới là job.

## 4. Switching Cost — 4 Forces

| Force | Câu hỏi | Evidence / nhận định |
|---|---|---|
| **Push of current situation** (đẩy user rời cách cũ) | Điều gì khiến user muốn rời cách cũ? | Quá tải tài liệu + không tin được AI tổng quát. Chatbot chung trả lời trôi chảy nhưng không truy được nguồn → không dám dùng cho việc thật (M1/S01). Riêng nhóm hiện tại: áp lực thời gian chuyển hoá tài liệu thành deliverable. **Push mạnh.** |
| **Pull of new solution** (kéo user đến sản phẩm) | Điều gì hấp dẫn user? | (a) Câu trả lời có citation → dám dùng; (b) Audio/Video Overview tạo giá trị *cảm nhận được ngay* và đáng kể lại cho người khác (M4/S05) — đây là lực kéo mạnh nhất về mặt lan truyền; (c) miễn phí, đăng nhập bằng tài khoản Google sẵn có → gần như không có rào cản dùng thử. **Pull rất mạnh.** |
| **Anxiety of new solution** (ngại chuyển sang) | Điều gì khiến user ngại? | (a) Lo Google khai tử sản phẩm — tiền lệ Google Graveyard, *nhận định của nhóm dựa trên phản xạ lặp lại trong community*; (b) lo dữ liệu nhạy cảm bị dùng để train — chính là rào cản Google phải xử lý ở M5 bằng NotebookLM Business; (c) tên gọi/ranh giới sản phẩm gây bối rối, càng rối sau rebrand M8; (d) không chắc output AI đủ tin để giao đi — Google phản ứng ở M8 bằng việc hiện source+prompt. **Anxiety trung bình, và giảm dần theo timeline.** |
| **Habit of current behavior** (giữ user ở cách cũ / ở lại sản phẩm) | Thói quen/data/workflow nào giữ user? | Hai chiều. **Giữ ở cách cũ:** thói quen mở ChatGPT như phản xạ mặc định cho mọi việc; ngại upload lại toàn bộ tài liệu. **Giữ ở NotebookLM:** notebook đã tích luỹ nguồn + note + artifact (từ M2, sâu dần qua M3); export chảy vào Google Sheets/Docs (M5); notebook được chia sẻ cho cả team (M8) → rời đi giờ là quyết định của nhóm, không còn của cá nhân. **Habit mạnh dần theo thời gian.** |

## 5. Strongest retention force

**Force mạnh nhất:** **Habit** — cụ thể là **accumulated context lock-in**: khối nguồn + ghi chú + artifact đã tích luỹ trong notebook, và từ M8 là notebook dùng chung của cả nhóm.

**Lý do:**
Pull (Audio/Video Overview) là thứ *kéo user vào*, nhưng nó **bắt chước được** — bất kỳ đối thủ nào cũng có thể làm text-to-podcast, và thực tế đã có. Thứ không bắt chước được là khối tri thức user đã tự tay nạp vào. Timeline cho thấy Google hiểu điều này và bồi đắp nó một cách nhất quán: M2 tạo vật chứa → M3 làm vật chứa nuốt được mọi định dạng → M5 cho output chảy sang Sheets/Docs → M7 khiến user tạo deliverable thật trong đó → M8 biến nó thành tài sản chung của nhóm. Mỗi mốc đều làm chi phí rời đi đắt thêm một bậc.

Điểm quyết định là **M8**: khi notebook trở thành shared context, chi phí chuyển đổi không còn tính bằng công sức của một người mà bằng sự đồng thuận của cả team — đây là dạng switching cost đắt nhất.

**Nếu force này biến mất, user sẽ chuyển đi đâu/tại sao?**
Giả sử xuất hiện chuẩn cho phép mang toàn bộ knowledge base sang chỗ khác (hoặc một MCP-style connector đọc thẳng Drive), lock-in tích luỹ sẽ bốc hơi và cuộc chơi quay về so sánh chất lượng output thuần tuý. Khi đó user nhiều khả năng phân mảnh:
- **Nhóm doanh nghiệp** → công cụ nào tích hợp sâu hơn với hệ thống nội bộ của họ (Microsoft Copilot nếu là nhà Microsoft, Claude/Glean nếu ưu tiên tính linh hoạt).
- **Nhóm cá nhân/creator** → công cụ có output đẹp và tự do format hơn.
- **Nhóm researcher** → quay lại tiêu chí ban đầu: ai grounding chặt và citation đáng tin hơn.

Điều này giải thích vì sao M8 giữ nguyên ranh giới grounding thay vì hoà tan vào Gemini: nếu bỏ grounding, Google tự tay tháo lực giữ chân của chính nhóm user trung thành nhất.

## Quality gate CP2

- [x] Early adopter đủ cụ thể để hình dung một người thật.
- [x] Current user được phân biệt rõ với early adopter (3 nhóm song song).
- [x] Segment shift nối trực tiếp với M4, M6, M7, M8.
- [x] JTBD viết theo việc cần hoàn thành, không nhắc tên tính năng.
- [x] Switching cost map đủ 4 forces, có chỉ rõ force mạnh nhất + kịch bản nếu mất.