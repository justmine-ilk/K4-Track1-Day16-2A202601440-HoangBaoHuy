# Step 1 — Timeline & Revert Nguyên Lý

> **Sản phẩm:** Gemini Notebook (NotebookLM / Project Tailwind)
> **Nguyên tắc chọn mốc:** chỉ giữ mốc trả lời được câu hỏi *"Quyết định sản phẩm nào đã xảy ra ở đây?"*. Nâng cấp model đơn thuần, bản vá lỗi, mở rộng ngôn ngữ → **loại**.

## Timeline 8 cột mốc

| ID | Thời điểm | Cập nhật / quyết định sản phẩm | Context lúc đó | Nguyên lý | Evidence |
|---|---|---|---|---|---|
| M1 | 2023-05-10 | Project Tailwind: AI chỉ trả lời trên tài liệu người dùng upload | ChatGPT bùng nổ, hallucination là nỗi lo số 1 | **Bounded-Context Grounding** | S01 |
| M2 | 2023-07-12 | Đổi tên NotebookLM, ra Labs, UI 3 cột Sources–Chat–Notes | Cần biến demo thành workflow nghiên cứu thật | **Atomic Workspace over Chatbox** | S02, S30 |
| M3 | 2024-06-06 | Mở 200+ quốc gia, Gemini 1.5 Pro (1M token), nhận YouTube/Slides/Web | Tri thức user rải rác nhiều định dạng; đối thủ RAG xuất hiện | **Wedge → Expansion + Format Agnosticism** | S04, S16 |
| M4 | 2024-09-11 | **Audio Overview** — biến tài liệu thành podcast 2 MC AI | Reading fatigue; tóm tắt text đã thành commodity | **Format Arbitrage** | S05, S17 |
| M5 | 2024-10-17 → 2024-12-18 | Steer Audio + NotebookLM **Business** + gói trả phí **Plus** | Viral xong cần (a) kiểm soát output (b) đường thu tiền | **Controllability as Monetization Gate** | S06, S07 |
| M6 | 2025-05-19 | App iOS/Android: nghe offline, background, share-to-app | Audio là hành vi mobile, nhưng sản phẩm còn ở desktop | **Meet the Job Where It Happens** | S08, S15, S18 |
| M7 | 2025-07-29 → 2025-10-13 | **Video Overviews** + Studio panel + Explainer/Brief + 80 ngôn ngữ | Một knowledge base cần nhiều loại artifact đầu ra | **Multimodal Knowledge Transformation** | S09, S10, S11, S19 |
| M8 | 2026-07 | Notebook xuất hiện trong Gemini Apps; rebrand **Gemini Notebook**; sharing/collab; hiển thị source+prompt của artifact | Google hợp nhất dòng sản phẩm AI dưới tên Gemini | **Ecosystem Consolidation without Losing Grounding** | S12, S13, S14, S15 |

---

## Milestone cards

### M1 — Project Tailwind: AI bị "trói" vào nguồn của bạn (2023-05-10)

**Decision:** Xây một AI notebook **chỉ** đọc tài liệu người dùng upload, thay vì một chatbot biết mọi thứ.
**Context:** 6 tháng sau ChatGPT. Thị trường phấn khích nhưng nhóm dùng nghiêm túc (sinh viên, nhà nghiên cứu) bị chặn bởi hallucination — không dám dùng output cho việc thật vì không truy được nguồn.
**Evidence:** S01
**What changed for user/business:** User đổi "AI biết tất cả" lấy "AI hiểu đúng tập của tôi + chỉ được chỗ nó lấy". Với Google: một sản phẩm không cần thắng cuộc đua model tổng quát vẫn có chỗ đứng.

**Named principle:** `Bounded-Context Grounding` (RAG-as-product)
**Causal chain:**
`LLM mạnh nhưng không đáng tin → ràng buộc lớn nhất là trust, không phải capability → thu hẹp context xuống nguồn user sở hữu + bắt buộc citation → user dám dùng output cho việc thật`

**Causal explanation:** Đây là một đánh đổi có chủ đích, không phải giới hạn kỹ thuật. Google **tự nguyện** cắt bỏ phần hấp dẫn nhất của LLM (biết mọi thứ) để mua lấy thứ khan hiếm hơn ở thời điểm đó: khả năng kiểm chứng. Trong một thị trường mà mọi sản phẩm đều quảng cáo "AI thông minh hơn", NotebookLM chọn cạnh tranh trên trục **verifiability** — trục mà model lớn hơn không tự động thắng được.

**Alternative rejected:** Làm một plugin đọc PDF gắn vào Bard.
**Why rejected:** Sẽ kế thừa luôn vấn đề trust của Bard, và không tạo được không gian làm việc bền vững (notebook) — mất chính thứ tạo switching cost sau này.

---

### M2 — NotebookLM + UI ba cột (2023-07-12)

**Decision:** Đặt tên sản phẩm, đưa lên Google Labs (Mỹ), và quan trọng nhất: chọn **UI ba vùng Sources – Chat/Studio – Notes** thay vì một khung chat.
**Context:** Prototype demo tại I/O cần trở thành thứ dùng được nhiều ngày liên tục cho một dự án nghiên cứu.
**Evidence:** S02, S30
**What changed:** Notebook trở thành **vật chứa bền vững**. Người dùng bắt đầu tích luỹ nguồn và ghi chú trong đó — mầm mống đầu tiên của switching cost.

**Named principle:** `Atomic Workspace over Chatbox` (+ Human-in-the-loop)
**Causal chain:**
`Nghiên cứu là việc kéo dài nhiều phiên → chat stateless làm mất ngữ cảnh mỗi lần mở lại → tách UI thành nguồn/tương tác/ghi chú → user tích luỹ tài sản trong sản phẩm → quay lại`

**Causal explanation:** Quyết định UI ở đây thực chất là một quyết định **retention**. Chatbox tối ưu cho câu hỏi đơn lẻ; notebook tối ưu cho dự án. Bằng cách cho user một nơi để *cất* thay vì chỉ một nơi để *hỏi*, sản phẩm chuyển từ mô hình lượt truy cập sang mô hình tài sản tích luỹ. Cột Notes giữ user ở vai trò chủ động — AI là co-processor, không phải người quyết định.

**Alternative rejected:** Mốc 2023-12 nâng model lên Gemini Pro (nguồn S03).
**Why rejected:** Đây là **nâng cấp năng lực, không phải quyết định sản phẩm** — trải nghiệm và định vị không đổi. Đưa vào sẽ biến timeline thành changelog. (Xem `decision-log.md` D03.)

---

### M3 — Global + 1M token + đa định dạng nguồn (2024-06-06)

**Decision:** Mở ra 200+ quốc gia, đưa Gemini 1.5 Pro (1M token) vào, và nhận thêm YouTube, Google Slides, web URL làm nguồn.
**Context:** Sản phẩm đã chứng minh wedge "chat với tài liệu". Nhưng tri thức thật của user không nằm gọn trong PDF — nó nằm ở bài giảng YouTube, slide họp, bài báo web. Đồng thời ChatPDF, Custom GPTs bắt đầu chiếm chỗ.
**Evidence:** S04, S16
**What changed:** Rào cản "tôi phải chuyển tài liệu sang PDF trước đã" biến mất. 1M token cho phép nạp cả chục tài liệu cùng lúc — chuyển từ *đọc một file* sang *tổng hợp một chủ đề*.

**Named principle:** `Wedge → Expansion` + `Format Agnosticism`
**Causal chain:**
`Wedge hẹp đã validate → ma sát lớn nhất còn lại là công chuẩn bị nguồn → nhận mọi định dạng + context window đủ lớn → notebook trở thành nơi chứa toàn bộ tri thức về một chủ đề → giá trị tăng theo số nguồn đã nạp`

**Causal explanation:** Đây là mốc bắt đầu **cơ chế tự khoá**: càng nạp nhiều nguồn vào một notebook, notebook đó càng khó thay thế. Google không cạnh tranh bằng câu trả lời hay hơn mà bằng **khả năng nuốt nhiều dữ liệu hơn** — lợi thế trực tiếp từ việc sở hữu model context dài. Đây là ví dụ điển hình của việc biến lợi thế hạ tầng thành lợi thế sản phẩm.

---

### M4 — Audio Overview: mốc viral (2024-09-11)

**Decision:** Biến tài liệu thành **podcast hai MC AI trò chuyện**, thay vì thêm một kiểu tóm tắt text nữa.
**Context:** Mọi sản phẩm AI đều đã có nút "Summarize". Tóm tắt text trở thành commodity, không tạo được lý do để kể cho người khác nghe.
**Evidence:** S05, S17, S24
**What changed:** Sản phẩm nhảy ra khỏi màn hình. Tri thức tiêu thụ được lúc lái xe, tập gym, rửa bát — những khoảng thời gian trước đó **không thể** dùng cho việc đọc. Với business: đây là lần đầu NotebookLM có tăng trưởng do truyền miệng thay vì do phân phối của Google.

**Named principle:** `Format Arbitrage` (text → infotainment audio)
**Causal chain:**
`Tóm tắt text đã commodity → khác biệt phải đến từ trục khác trục "chính xác hơn" → đổi định dạng đầu ra sang audio hội thoại → mở ra khung giờ tiêu thụ mới (commute/chore) + tạo artifact đáng chia sẻ → viral loop`

**Causal explanation:** Điểm sắc sảo của quyết định này: giá trị mới **không đến từ model tốt hơn** mà đến từ việc chọn đúng định dạng đầu ra. Cùng một khả năng tổng hợp, đóng gói thành hội thoại có cảm xúc thì tạo được phản ứng "phải cho người khác nghe thử" — thứ mà một đoạn văn tóm tắt không bao giờ tạo được. Đây là arbitrage giữa *chi phí tạo* (thấp, đã có sẵn TTS + LLM) và *giá trị cảm nhận* (rất cao).

**Alternative rejected:** Coi việc mở rộng Audio Overview ra 50+ ngôn ngữ (2025) là một mốc riêng.
**Why rejected:** Là mở rộng phạm vi của cùng một quyết định, không phải quyết định mới.

---

### M5 — Steer Audio + Business + Plus: chuyển viral thành doanh thu (2024-10 → 2024-12)

**Decision:** Ba việc trong một mạch: (a) cho user ra lệnh điều hướng 2 MC AI; (b) ra NotebookLM **Business** cho tổ chức; (c) ra gói trả phí **Plus** kèm Deep Research, bảng tổng hợp, export Google Sheets.
**Context:** Sau viral, hai áp lực xuất hiện cùng lúc — user cá nhân đòi kiểm soát output ("đừng nói lan man, tập trung chương 3"), còn doanh nghiệp muốn đưa dữ liệu nội bộ vào nhưng cần cam kết không dùng để train.
**Evidence:** S06, S07
**What changed:** Sản phẩm có đường thu tiền đầu tiên. Và quan trọng: **thứ được bán không phải là "AI", mà là quyền kiểm soát + tính toán nặng + cam kết dữ liệu**.

**Named principle:** `Controllability as Monetization Gate` (freemium upsell + workflow lock-in)
**Causal chain:**
`Viral tạo tệp user rộng → nhóm dùng nghiêm túc cần output đúng ý, không phải output hay → khả năng steer + tính năng tốn compute (Deep Research) là thứ đáng trả tiền → đóng gói vào Plus/Business + export sang Sheets → chi phí rời đi tăng`

**Causal explanation:** Google không dựng paywall trước tính năng cốt lõi (hỏi đáp trên nguồn vẫn free) mà dựng trước **mức độ kiểm soát và quy mô**. Logic: free tier tiếp tục làm nhiệm vụ phân phối và tạo thói quen; ai đã dùng cho việc thật thì tự chạm trần và nâng cấp. Việc xuất trực tiếp ra Google Sheets là một nước đi lock-in kín đáo — output không còn nằm trong NotebookLM mà đã chảy vào workflow Google của user.

> ⚠️ **Cần verify:** Deep Research thuộc Plus hay có ở free tier — ảnh hưởng trực tiếp tới lập luận P2. Xem queue trong `sources.md`.

---

### M6 — App mobile (2025-05-19)

**Decision:** Ra app iOS/Android với trọng tâm **nghe** (offline, chạy nền) và **capture nhanh** (share website/PDF/YouTube thẳng vào app).
**Context:** Audio Overview đã tạo ra một hành vi vốn dĩ mobile — nghe khi di chuyển — nhưng sản phẩm vẫn buộc user ngồi trước desktop.
**Evidence:** S08, S15, S18
**What changed:** NotebookLM chuyển từ *công cụ ở bàn làm việc* thành *bạn đồng hành trong ngày*. Tần suất mở app tăng vì lý do mới: nghe, chứ không phải nghiên cứu.

**Named principle:** `Meet the Job Where It Happens` (Research Anywhere + Mobile Context Capture)
**Causal chain:**
`Audio là hành vi rời màn hình → nhưng sản phẩm chỉ có trên desktop → khoảng cách giữa nơi tạo và nơi tiêu thụ → app mobile ưu tiên nghe offline + share-to-capture → tần suất sử dụng tăng, tệp user mở rộng khỏi nhóm ngồi bàn`

**Causal explanation:** Mobile ở đây không phải "phiên bản thu nhỏ của web" mà là **điểm vào mới**. Hai chiều đều đổi: đầu vào (bắt gặp bài báo hay → share thẳng vào notebook, không cần lưu file rồi upload sau) và đầu ra (nghe offline). Chính chiều đầu vào mới là thứ tạo lock-in — thói quen "thấy gì hay thì ném vào NotebookLM" biến sản phẩm thành nơi mặc định chứa tri thức.

---

### M7 — Video Overviews & Studio: từ trả lời sang sản xuất (2025-07 → 2025-10)

**Decision:** Thêm **Video Overviews** (slide có hình ảnh, diagram, số liệu trích từ nguồn), gom các loại output vào **Studio panel**, rồi bổ sung style thị giác, hai format Explainer/Brief, 80+ ngôn ngữ, và cho phép sửa slide deck bằng prompt.
**Context:** Audio đã chứng minh format arbitrage hiệu quả. Nhưng nhiều loại tri thức cần hình ảnh và số liệu, và user không chỉ muốn *hiểu* — họ muốn *trình bày lại cho người khác*.
**Evidence:** S09, S10, S11, S15, S19, S21
**What changed:** Đây là mốc sản phẩm đổi bản chất: từ **hiểu tài liệu** sang **sản xuất work-product từ tài liệu**. Và việc sửa artifact bằng prompt (thay vì generate lại từ đầu) chuyển AI từ automation sang co-creation.

**Named principle:** `Multimodal Knowledge Transformation` + `Generation → Iteration`
**Causal chain:**
`Một knowledge base, nhiều mục đích sử dụng khác nhau → một output mặc định không phục vụ được mọi audience → dựng Studio sinh nhiều loại artifact + cho steer + cho iterate bằng prompt → user tạo ra deliverable thật trong sản phẩm → sản phẩm chen vào giữa workflow công việc`

**Causal explanation:** Khi user bắt đầu tạo ra thứ **họ giao cho người khác** (slide họp, video giải thích, report), sản phẩm rời khỏi vùng "công cụ cá nhân tuỳ chọn" và bước vào vùng "một mắt xích trong quy trình làm việc". Đó là bước nhảy quan trọng nhất về switching cost trong toàn timeline — bỏ một công cụ đọc thì dễ, bỏ một công cụ đang nằm giữa quy trình giao việc thì khó hơn nhiều.

---

### M8 — Rebrand Gemini Notebook + vào Gemini Apps + collaboration (2026-07)

**Decision:** Đưa notebook vào Gemini Apps, đổi tên thành **Gemini Notebook**, thêm chia sẻ/cộng tác notebook, và hiển thị **source + prompt đã dùng để tạo artifact**.
**Context:** Google chuẩn hoá toàn bộ dòng sản phẩm AI dưới thương hiệu Gemini. Rủi ro đi kèm: hoà vào Gemini thì dễ mất chính điểm khác biệt "chỉ trả lời theo nguồn".
**Evidence:** S12, S13, S14, S15
**What changed:** Sản phẩm từ công cụ độc lập thành **module nền tảng**. Đồng thời notebook chuyển từ tài sản cá nhân thành **context dùng chung của nhóm**.

**Named principle:** `Ecosystem Consolidation without Losing Grounding` + `Provenance as Trust Infrastructure`
**Causal chain:**
`Google cần hợp nhất thương hiệu AI để tận dụng distribution → nhưng grounding là moat của NotebookLM → giữ ranh giới rõ: trong notebook chỉ trả lời theo nguồn, Gemini mới được dùng web → đồng thời phơi bày source+prompt của mọi artifact → tăng distribution mà không đánh đổi trust`

**Causal explanation:** Đây là mốc thú vị nhất về mặt product judgment vì nó là một **quyết định tự kiềm chế**. Cách dễ là hoà NotebookLM vào Gemini để tăng số liệu sử dụng. Google chọn cách khó hơn: giữ nguyên ranh giới hành vi (S12 ghi rõ NotebookLM trả lời riêng trên nguồn, Gemini thì được dùng thêm web search). Việc thêm hiển thị source+prompt cho artifact đi cùng logic — khi AI tạo ngày càng nhiều thứ, thứ khan hiếm không phải là output mà là **khả năng truy ngược output**.

> ⚠️ **Xung đột nguồn:** Ngày rebrand — S13 ghi 16/07/2026, S15 (App Store) ghi 25/07/2026. Nhóm dùng "07/2026" cho tới khi chốt.
> ⚠️ **Chưa verify:** Claim "Gemini 3.5" và "Cloud Code Execution" chỉ xuất hiện ở một file step0, **không đưa vào memo**.

---

## Milestone đã cân nhắc nhưng loại bỏ

| Candidate | Ngày | Lý do loại |
|---|---|---|
| Nâng lên Gemini Pro | 2023-12-08 | Nâng cấp năng lực model, trải nghiệm và định vị không đổi → không phải product decision |
| Audio Overview thêm 50+ ngôn ngữ | 2025-04 | Mở rộng phạm vi của M4, không phải quyết định mới |
| Nano Banana cho Video Overviews | 2025-10 | Nâng cấp chất lượng trong cùng hướng M7 |
| Short Video Overviews (dọc, ~60s) | 2026-06 | Biến thể format trong cùng hướng M7 — thú vị nhưng chưa đủ tầm mốc lớn |
| Hỗ trợ LaTeX trong chat, Drive Picker, xem PDF native | 2026-03 → 2026-05 | Cải tiến trải nghiệm, thuộc changelog |
| Hỗ trợ export JPG/PNG/MD/TXT/DOCX | 2026-08 | Changelog |

## Timeline review — CP1

- [x] 8 mốc, không phải changelog (đã loại 6 candidate).
- [x] Mỗi mốc có link nguồn về `sources.md`.
- [x] Mỗi mốc là một product decision trả lời được "quyết định gì đã xảy ra".
- [x] Mỗi nguyên lý có tên riêng, không dùng nhãn chung như "để tăng trưởng".
- [x] Có causal chain + causal explanation cho từng mốc.