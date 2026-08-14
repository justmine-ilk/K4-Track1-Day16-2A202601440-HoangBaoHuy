# Memo Teardown — Gemini Notebook (NotebookLM)

**Thành viên:**

| | Họ tên | Mã học viên | Mảng nguồn phụ trách |
|---|---|---|---|
| A | Nguyễn Phi Hoàng | 2A202601818 | Official changelog / Google Blog |
| B | Hoàng Bảo Huy | 2A202601440 | App Store version history |
| C | Nguyễn Hải Yên | 2A202601604 | Community / user voice |
| D | Nguyễn Huy Toàn | 2A202601716 | X.com / signals cho prediction |

**Ngày:** 2026-08-14
**Sản phẩm:** Gemini Notebook — tiền thân NotebookLM, khởi đầu là Project Tailwind
**Phạm vi phân tích:** 05/2023 → 08/2026

## Vì sao chọn sản phẩm này?

Trong 3 năm, sản phẩm **thực sự đổi hướng nhiều lần** chứ không chỉ cộng dồn tính năng: từ prototype chống hallucination → công cụ nghiên cứu → hiện tượng viral nhờ podcast AI → sản phẩm có doanh thu → module trong hệ sinh thái Gemini. Mỗi lần đổi hướng đều có dữ liệu công khai đủ dày (Google Blog, Workspace Updates, App Store version history, kênh X chính chủ) để truy ngược ra quyết định sản phẩm đằng sau.

---

## §1. Timeline các cập nhật lớn

| # | Thời điểm | Cập nhật | Context lúc đó | Nguyên lý | Nguồn |
|---|---|---|---|---|---|
| M1 | 2023-05 | Project Tailwind — AI chỉ trả lời trên tài liệu người dùng upload | ChatGPT bùng nổ; hallucination chặn nhóm dùng nghiêm túc | **Bounded-Context Grounding** | S01 |
| M2 | 2023-07 | Đổi tên NotebookLM, lên Labs, UI 3 cột Sources–Chat–Notes | Demo cần thành workflow dùng được nhiều ngày | **Atomic Workspace over Chatbox** | S02 |
| M3 | 2024-06 | 200+ quốc gia, Gemini 1.5 Pro (1M token), nhận YouTube/Slides/Web | Tri thức user rải rác nhiều định dạng; ChatPDF/Custom GPTs xuất hiện | **Wedge → Expansion + Format Agnosticism** | S04, S16 |
| M4 | 2024-09 | **Audio Overview** — tài liệu thành podcast 2 MC AI | Reading fatigue; tóm tắt text đã thành commodity | **Format Arbitrage** | S05, S17 |
| M5 | 2024-10 → 12 | Steer Audio + NotebookLM Business + gói trả phí **Plus** | Viral xong cần kiểm soát output và đường thu tiền | **Controllability as Monetization Gate** | S06, S07 |
| M6 | 2025-05 | App iOS/Android — nghe offline, chạy nền, share-to-capture | Audio là hành vi mobile, sản phẩm còn ở desktop | **Meet the Job Where It Happens** | S08, S15 |
| M7 | 2025-07 → 10 | **Video Overviews** + Studio + Explainer/Brief + sửa slide bằng prompt | Một knowledge base cần nhiều loại artifact đầu ra | **Multimodal Knowledge Transformation** | S09, S11, S19 |
| M8 | 2026-07 | Vào Gemini Apps, rebrand **Gemini Notebook**, sharing/collab, hiện source+prompt của artifact | Google hợp nhất dòng sản phẩm AI dưới tên Gemini | **Ecosystem Consolidation without Losing Grounding** | S12, S13, S14 |

### Vì sao chọn các mốc này?

Tiêu chí duy nhất: mốc phải trả lời được **"quyết định sản phẩm nào đã xảy ra ở đây?"** — tức có đánh đổi, có lựa chọn giữa các hướng khác nhau. Nâng cấp năng lực đơn thuần bị loại. Ví dụ cụ thể: **bản nâng lên Gemini Pro (12/2023) đã bị loại** dù là tin lớn, vì trải nghiệm và định vị sản phẩm không đổi — chỉ là cùng một sản phẩm chạy trên model mạnh hơn. Tổng cộng nhóm loại 6 candidate, gồm cả việc mở rộng Audio Overview ra 50+ ngôn ngữ (mở rộng phạm vi của M4, không phải quyết định mới) và Short Video Overviews (biến thể format trong hướng M7).

**Mạch xuyên suốt 8 mốc:** *Trả lời đáng tin (M1–M3) → Đổi định dạng để dễ tiêu thụ (M4–M6) → Sản xuất work-product (M7) → Trở thành hạ tầng dùng chung (M8).*

> **Ghi chú nguồn:** Ngày rebrand lệch 9 ngày giữa Workspace Updates (16/07) và App Store (25/07) — không phải mâu thuẫn mà là độ trễ release, memo dùng "07/2026" để bao cả hai. Hai claim "Gemini 3.5" và "Cloud Code Execution" không cross-check được với nguồn official nào nên **đã loại khỏi memo**. Chi tiết: `docs/sources.md` V1–V7.

---

## §2. Tệp user & JTBD

| Dimension | Early adopters (2023 – giữa 2024) | Tệp hiện tại (2025 – 2026) |
|---|---|---|
| **Đặc điểm** | Nghiên cứu sinh viết literature review với 40 PDF trong một folder; nhà báo/tác giả xử lý khối tài liệu gốc. Ngồi desktop, phiên dài, một chủ đề sâu | Ba nhóm song song: người học/nhân viên văn phòng nghe khi đi lại; creator/educator biến tài liệu dài thành slide/video; team doanh nghiệp dùng notebook chung |
| **JTBD chính** | **Hiểu & kiểm chứng** | **Tổng hợp, sản xuất & chia sẻ** |
| **Trước đó họ làm bằng cách nào** | Ctrl+F trong PDF, highlight thủ công, dán từng đoạn vào ChatGPT rồi tự fact-check | Tự soạn slide, tự viết script, thuê dựng video — hoặc **đơn giản là không làm** (non-consumption mới là đối thủ lớn nhất) |

**Early adopter JTBD:**
> Khi **tôi phải đưa ra kết luận dựa trên khối tài liệu không đủ thời gian đọc hết**, tôi muốn **hỏi thẳng vào tài liệu và thấy câu trả lời đến từ đoạn nào**, để tôi có thể **dùng nó cho việc thật mà vẫn chịu trách nhiệm được về nguồn**.

**Current user JTBD:**
> Khi **tôi có một đống nguồn và một hạn chót phải giao ra thứ gì đó cho người khác**, tôi muốn **biến nguồn đó thành đúng định dạng người nhận cần và sửa được nếu chưa ưng**, để tôi có thể **giao đúng hạn mà không mất nhiều giờ chuyển hoá thủ công**.

**Dịch chuyển tệp:** **M4** (Audio Overview) là điểm gãy chính — trước đó muốn hưởng giá trị sản phẩm bạn vẫn phải *đọc*, tức vẫn cần động lực nghiên cứu; sau đó bạn chỉ cần *nghe*. **M6** mở thêm khung giờ vốn bất khả dụng cho việc học (lái xe, đi bộ, tập gym). **M7–M8** đổi mục đích sử dụng từ tiêu thụ sang sản xuất và chia sẻ.

Quan trọng: đây là **mở rộng chồng lên**, không phải thay thế. Tệp researcher ban đầu vẫn được phục vụ bởi chính cơ chế grounding từ M1 — đó là lý do sản phẩm mở rộng được mà không loãng định vị.

**Bằng chứng từ hành vi user (không nằm trong marketing của Google):** người dùng tự phát triển ba cách dùng cho thấy JTBD đã dịch chuyển trước cả khi Google ra Studio (M7) — (a) nạp transcript kênh chuyên ngành mỗi tuần để tự tạo *bản tin cá nhân*; (b) mỗi khách hàng một notebook như một *hồ sơ sống*, nạp thêm sau mỗi cuộc họp; (c) creator biến video dài thành slide để dạy lại. Cả ba đều là dùng sản phẩm để **tạo ra thứ giao đi được**, không phải để hiểu.

### Switching cost — 4 forces

- **Push:** Quá tải tài liệu + không dám dùng output của AI tổng quát vì không truy được nguồn. Nhóm hiện tại thêm áp lực thời gian chuyển hoá tài liệu thành deliverable. → **Mạnh**
- **Pull:** Câu trả lời có citation; Audio/Video Overview tạo giá trị cảm nhận ngay và đáng kể lại cho người khác; miễn phí, đăng nhập bằng tài khoản Google sẵn có nên gần như không có rào cản thử. → **Rất mạnh**
- **Anxiety:** Lo Google khai tử sản phẩm *(chưa verify bằng nguồn user gốc)*; lo dữ liệu bị dùng để train — chính là rào cản Google xử lý ở M5; không chắc output đủ tin để giao đi — Google phản ứng ở M8. → **Trung bình, giảm dần**
- **Habit:** Notebook đã tích luỹ nguồn + note + artifact (M2→M3); output chảy sang Sheets/Docs (M5); notebook chia sẻ cho cả team (M8). → **Mạnh dần theo thời gian**

**Lực giữ user mạnh nhất: Habit — accumulated context lock-in.**
Pull là thứ kéo user vào, nhưng nó **bắt chước được**: bất kỳ đối thủ nào cũng làm được text-to-podcast, và thực tế đã làm. Thứ không bắt chước được là khối tri thức user đã tự tay nạp vào. Timeline cho thấy Google bồi đắp điều này một cách nhất quán — M2 tạo vật chứa, M3 làm nó nuốt được mọi định dạng, M5 cho output chảy sang Sheets/Docs, M7 khiến user tạo deliverable thật trong đó, M8 biến nó thành tài sản chung của nhóm. Đến M8, chi phí rời đi không còn là quyết định của một cá nhân mà cần sự đồng thuận của cả team — dạng switching cost đắt nhất.

---

## §3. Ba dự đoán hướng đi trong 6–12 tháng tới

### Dự đoán 1 — Segment expansion (B2B/Enterprise) · Confidence: **High**

**Dự đoán:** Đến ~08/2027, Google đẩy Gemini Notebook sâu vào hướng team/enterprise với ít nhất **2 trong 3** dấu hiệu: (1) quản trị cấp tổ chức cho notebook — phân quyền, audit, admin console; (2) notebook đồng bộ tự động với nguồn sống (Drive folder/Shared Drive/connector) thay vì nạp thủ công; (3) trở thành phần tính phí rõ ràng trong gói Workspace Business/Enterprise.

**Lập luận:** Pattern lặp lại xuyên timeline — Google dùng free tier tạo thói quen rồi bán **thứ mà tổ chức cần nhưng cá nhân không cần**, đúng như đã làm ở **M5** (steer + cam kết không train + Deep Research). **M8** vừa đặt xong hai viên gạch cuối: shared context và thương hiệu thống nhất. JTBD doanh nghiệp ở §2 mới xuất hiện cùng M8 nhưng còn khoảng trống rõ — chia sẻ được rồi nhưng chưa quản trị được, mà không có admin/audit thì phòng IT không phê duyệt, không phê duyệt thì không có hợp đồng.
**Gãy nếu:** Google coi Notebook chỉ là tính năng đính kèm miễn phí để giữ chân user Workspace, không tính phí riêng.

### Dự đoán 2 — Từ nguồn tĩnh sang nguồn sống · Confidence: **Medium**

**Dự đoán:** Sản phẩm phá vỡ giả định "source là file tĩnh do user upload" — notebook kết nối tới folder/feed/connector và **tự nạp nội dung mới**, kèm bản cập nhật định kỳ. Dấu hiệu: tính năng kiểu *auto-sync source*, *notebook updates*, *scheduled brief*, hoặc Deep Research chạy định kỳ.

**Lập luận:** Lịch sử sản phẩm là chuỗi liên tục nới rộng định nghĩa "nguồn" (**M3**: PDF → Docs → YouTube → Slides → web). Trục duy nhất chưa chạm tới là *thời gian*. **M5** (Deep Research) đã tạo tiền lệ cho AI chủ động đi tìm nguồn ngoài tập upload. Về phía user: use case "theo dõi chủ đề ngách" cho thấy người dùng **đang tự làm thủ công** — transcribe YouTube hàng tuần rồi nạp vào lấy briefing. Đó là dấu hiệu kinh điển của job đã tồn tại nhưng sản phẩm chưa phục vụ. Thêm động cơ chiến lược: nguồn sống làm Habit force ở §2 tăng vọt.
**Gãy nếu:** Google phân vai để Gemini/Workspace Flows làm phần chủ động, giữ Notebook là kho tĩnh có grounding chặt — rủi ro có thật vì M8 cho thấy họ đang cố ý giữ ranh giới giữa hai sản phẩm.

### Dự đoán 3 — Provenance thành tính năng hạng nhất · Confidence: **Medium/High**

**Dự đoán:** Khả năng truy vết output được nâng từ chi tiết phụ thành trụ tính năng: artifact export mang theo citation/metadata nguồn khi share ra ngoài; hoặc đánh dấu phần AI suy luận thêm so với phần bám nguồn; hoặc kiểm tra mức độ "grounded" trước khi gửi đi.

**Lập luận:** Pattern rõ trong timeline — **mỗi khi Google mở rộng khả năng sinh nội dung, một vòng sau họ bồi lại phần trust**: M4 mở Audio → M5 thêm steer; M7 mở Studio sản xuất hàng loạt artifact → M8 thêm hiển thị source+prompt. Bước ở M8 rõ ràng chưa hoàn chỉnh: hiện chỉ xem được *trong* app, chưa đi theo file khi share ra ngoài. Trong khi đó JTBD hiện tại là **giao deliverable cho người khác** (M7) — khoảnh khắc user gửi slide AI-generated cho sếp là lúc họ chịu trách nhiệm cá nhân, nhu cầu chứng minh nguồn đạt đỉnh đúng lúc sản phẩm đang bỏ trống. Nếu P1 đúng, áp lực này tăng gấp bội vì compliance sẽ đòi audit trail trước khi ký.
**Gãy nếu:** Cạnh tranh 12 tháng tới xoay quanh tốc độ và độ đẹp của output thay vì độ tin cậy. Tín hiệu sớm: các bản cập nhật liên tiếp chỉ chạm style/format, không chạm citation trong file export.

**Dự đoán nhóm tự tin nhất: P1.** Ba lớp bằng chứng cùng chỉ một hướng — tiền lệ hành vi (M5), hạ tầng vừa xây xong (M8), động cơ kinh tế rõ (biên lợi nhuận ở B2B). P1 cũng là điều kiện dẫn tới P3.

**Giả định chung, nếu sai làm gãy cả 3:**
> Gemini Notebook vẫn tồn tại như sản phẩm có tên riêng và lộ trình riêng. Nếu Google hoà tan nó thành một chế độ bên trong Gemini — điều mà rebrand M8 đã hé ra khả năng — thì cả ba dự đoán mất địa chỉ: tính năng có thể vẫn xuất hiện, nhưng không phải ở sản phẩm nhóm đang phân tích.

---

## §4. AI Log

Nhóm cố ý **không dùng một model duy nhất**: mỗi thành viên dùng model phù hợp với mảng nguồn của mình, và chính sự bất đồng giữa các model được dùng làm tín hiệu cảnh báo.

| Thành viên | Mảng nguồn | Model | Lý do chọn |
|---|---|---|---|
| **A — Nguyễn Phi Hoàng** | Google Blog / Workspace Updates | **Gemini + NotebookLM** | Nạp thẳng bài blog vào NotebookLM để hỏi đáp có citation — dùng chính sản phẩm đang teardown để nghiên cứu nó |
| **B — Hoàng Bảo Huy** | App Store version history | **ChatGPT** | Task bóc tách danh sách dài thành bảng có cấu trúc |
| **C — Nguyễn Hải Yên** | Community / user voice | **Claude** | Đọc lượng lớn văn bản tự do rồi cụm hoá thành theme, cần giữ sắc thái |
| **D — Nguyễn Huy Toàn** | X.com / signals | **Grok + Perplexity** | Grok đọc tín hiệu trên X; Perplexity truy nguồn gốc claim vì trả link trực tiếp |

| Việc | AI làm hay nhóm làm? | Nhóm kiểm chứng/phản biện lại thế nào? |
|---|---|---|
| Gom changelog + version history + post X thành timeline thô | AI làm chính | A mở từng link official đối chiếu; B loại 2/3 số dòng version history vì chỉ là bug fix; post X phải khớp nguồn official mới được giữ |
| Đối chiếu chéo hai timeline độc lập | A (Gemini) vs B (ChatGPT) | Chỗ hai bên lệch nhau chính là chỗ cần kiểm tra → **phát hiện lệch ngày rebrand** mà một model đơn lẻ không tự báo |
| Chọn 8 mốc từ 16 candidate | AI draft, **nhóm quyết định** | Áp câu hỏi lọc *"bỏ mốc này đi thì câu chuyện sản phẩm có đứt không?"* → loại 6 candidate, gồm cả bản nâng Gemini Pro 12/2023 |
| Đặt tên nguyên lý cho từng mốc | AI draft, **nhóm sửa nhiều nhất ở đây** | Bác các nhãn rỗng ("cải thiện UX"); buộc mỗi nguyên lý phải viết được chuỗi nhân quả từ context đến hành vi user |
| Viết JTBD | AI draft, C viết lại | Bản draft nhắc tên tính năng ("tôi muốn có Audio Overview") → áp lại template, bỏ mọi tên feature |
| Truy nguồn số liệu user mix | C + D dùng Perplexity | Không truy được về báo cáo gốc → **bỏ hẳn con số**. Đây là ví dụ dùng AI để *bác bỏ* claim, không phải để tìm claim |
| Phản biện chính prediction của nhóm | ChatGPT đóng vai người chấm khó tính | Từ đây sinh ra toàn bộ mục *"Điều gì nếu sai sẽ làm prediction gãy"* — phần bản đầu không có |

**Ví dụ output AI sai và cách nhóm xử lý:**
Bản draft đầu gắn cho mốc Audio Overview nhãn *"cải thiện trải nghiệm người dùng"*. Nghe hợp lý nhưng vô dụng — mốc nào cũng dán được nhãn đó. Nhóm đặt lại thành `Format Arbitrage` và buộc phải viết ra chuỗi nhân quả cụ thể. Bài học lớn nhất: **rủi ro của AI không nằm ở chỗ nó nói sai, mà ở chỗ nó nói đúng nhưng nhạt** — loại lỗi này không kích hoạt cảnh báo nào, chỉ người đọc kỹ mới bắt được.

Tương tự, hai claim "Gemini 3.5" và "Cloud Code Execution" bị loại khỏi memo vì không cross-check được với nguồn official nào. Chi tiết 12 hoạt động và 3 ca lỗi: `docs/ai-log.md`.

---

## Source index

Xem `docs/sources.md` — 31 nguồn phân theo 5 bậc tin cậy, 7 claim đã qua verification queue (V1–V7), kèm nguyên tắc xử lý nguồn và giới hạn đã biết của nhóm.

**Chi tiết từng phần:** `docs/timeline.md` · `docs/user-jtbd.md` · `docs/predictions.md` · `docs/ai-log.md` · `docs/decision-log.md`