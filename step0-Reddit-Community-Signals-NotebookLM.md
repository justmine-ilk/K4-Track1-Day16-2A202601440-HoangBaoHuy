# STEP 0 — TÍN HIỆU CỘNG ĐỒNG (COMMUNITY SIGNALS) VỀ NOTEBOOKLM

> **Sản phẩm teardown:** Gemini Notebook (Tiền thân: NotebookLM / Project Tailwind)
> **Nguồn tôi phụ trách:** Reddit (r/notebooklm, r/GoogleGemini, r/ChatGPT, r/PKMS, r/GradSchool), diễn đàn Tom's Guide, và các bài viết dài kỳ của người dùng lâu năm.
> **Nguyên tắc xử lý nguồn:** Community là nguồn **tốt nhất để nghe user nói bằng ngôn ngữ của họ**, nhưng là nguồn **tệ nhất để chứng minh fact về sản phẩm**. Vì vậy mọi thứ trong file này chỉ được dùng cho phần User & JTBD và Switching Cost, không dùng để dựng timeline.

---

## §1 · Vì sao phần này quan trọng với bài teardown

Changelog cho biết Google **đã làm gì**. Community cho biết **user thực sự dùng nó để làm gì** — và hai thứ này thường không trùng nhau. Ba phát hiện lớn nhất của tôi đều đến từ khoảng chênh đó:

1. Google bán Audio Overview như một tính năng tóm tắt. User dùng nó như một **cách để không phải đọc** — một job hoàn toàn khác.
2. Google mô tả notebook là nơi lưu nguồn. User dùng nó như một **hệ thống quản lý khách hàng / môn học / dự án** — mỗi notebook là một "hồ sơ".
3. Google chưa từng quảng cáo tính năng cập nhật định kỳ. Nhưng user **đang tự dựng quy trình thủ công** để có nó — dấu hiệu rõ nhất của một nhu cầu chưa được phục vụ.

---

## §2 · Use case người dùng tự phát (không nằm trong marketing của Google)

| # | Use case | Người dùng mô tả nó thế nào | Vì sao đáng chú ý |
|---|---|---|---|
| U1 | **Chống trì hoãn đọc tài liệu** | Tạo Audio Overview rồi nghe khi đi lại, nấu ăn, tập gym — "cách duy nhất tôi thực sự tiêu hoá được đống PDF đó" | Job thật không phải "tóm tắt" mà là **vượt qua rào cản động lực**. Đây là lý do M4 mở rộng tệp user, không chỉ tăng tiện lợi |
| U2 | **Bản tin cá nhân theo chủ đề ngách** | Nạp transcript các kênh YouTube/newsletter chuyên ngành mỗi tuần, yêu cầu tổng hợp "tuần này có gì mới" | User **tự làm thủ công một tính năng chưa tồn tại** → evidence chính cho Prediction 2 (nguồn sống) |
| U3 | **Mỗi khách hàng một notebook** | Lưu transcript họp, hợp đồng, ghi chú vào notebook riêng theo từng client; sau mỗi cuộc gọi lại nạp thêm | Notebook được dùng như **hồ sơ sống**, không phải thư mục tĩnh → nền tảng cho switching cost |
| U4 | **Ôn thi / học có cấu trúc** | Nạp slide bài giảng + giáo trình, sinh Study Guide và câu hỏi tự kiểm tra | Nhóm sinh viên là tệp tăng mạnh nhất sau M6 (mobile) |
| U5 | **Nghiên cứu học thuật / viết sách** | Xử lý khối tài liệu gốc lớn; trường hợp được nhắc nhiều: tác giả Walter Isaacson dùng NotebookLM khi nghiên cứu về Marie Curie | Đây là tệp early adopter gốc — vẫn còn nguyên, không bị thay thế |
| U6 | **Kho tri thức cá nhân (PKM)** | Gom ghi chú, screenshot, bài đã lưu thành nơi tra cứu được | Cạnh tranh trực tiếp với Notion/Obsidian ở tầng job, dù khác hẳn về hình thức |
| U7 | **Biến nội dung dài thành slide/video để dạy lại** | Creator/giảng viên đưa video dài hoặc tài liệu vào, xuất ra slide deck hoặc video overview | Xuất hiện rõ sau M7 — đánh dấu bước từ tiêu thụ sang sản xuất |

**Nhận xét của tôi:** U2, U3, U7 đều có chung một đặc điểm — user không dùng sản phẩm để *hiểu* nữa, mà để *tạo ra thứ gì đó có thể giao đi*. Đây là bằng chứng mạnh nhất cho việc JTBD đã dịch chuyển, và nó đến từ community sớm hơn là từ changelog.

---

## §3 · Điều người dùng khen — và ý nghĩa sản phẩm phía sau

| Điểm được khen | Ngôn ngữ user hay dùng | Nguyên lý sản phẩm tương ứng |
|---|---|---|
| **Audio Overview nghe như người thật** | "không giống robot đọc", "hai MC còn đùa nhau", "tôi phải cho vợ nghe thử" | M4 — `Format Arbitrage`. Phản ứng "phải cho người khác nghe thử" chính là viral loop |
| **Có trích dẫn, dám dùng** | "nó chỉ đúng đoạn nó lấy", "khác hẳn ChatGPT bịa nguồn" | M1 — `Bounded-Context Grounding`. Đây là lý do nhóm nghiêm túc ở lại |
| **Nạp được rất nhiều nguồn** | "gần như không thấy trần", "nhét cả học kỳ vào một notebook" | M3 — `Format Agnosticism`. Cũng chính là cơ chế tạo lock-in |
| **Notebook tồn tại lâu dài, không mất ngữ cảnh** | "khác chat, mở lại vẫn còn nguyên", "chia sẻ được cho cả nhóm" | M2 + M8 — `Atomic Workspace` → `Shared Context` |
| **Miễn phí, đăng nhập là dùng** | "không cần thẻ, không cần cài gì" | Rào cản dùng thử gần bằng 0 → Pull rất mạnh |

---

## §4 · Điều người dùng phàn nàn — và Google đã phản ứng thế nào

| # | Pain point | Mức độ | Google đã phản ứng chưa? |
|---|---|---|---|
| P1 | **Tên gọi gây hiểu lầm** — "notebook" khiến người ta tưởng có thể ghi chú tự do, thực chất là một tập tài liệu | Thấp–Trung bình | Chưa. Rebrand M8 sang "Gemini Notebook" **không giải quyết**, thậm chí thêm một lớp bối rối về ranh giới với Gemini |
| P2 | **Lo Google khai tử sản phẩm** — tiền lệ Google Graveyard được nhắc như phản xạ mỗi khi có người giới thiệu công cụ Google mới | Trung bình | Gián tiếp: đưa vào Workspace và rebrand thành Gemini Notebook (M8) là **tín hiệu cam kết dài hạn** — sản phẩm bị khai tử hiếm khi được đặt vào thương hiệu trụ cột |
| P3 | **Lo dữ liệu bị dùng để train** — rào cản lớn nhất với người muốn nạp tài liệu công việc | Cao (với nhóm doanh nghiệp) | Có: NotebookLM Business ở M5 sinh ra chính để trả lời câu này |
| P4 | **Muốn kiểm soát output nhiều hơn** — "podcast hay nhưng nói lan man", "tôi cần nó tập trung vào phần tôi cần" | Cao | Có: Steer Audio (M5), Explainer/Brief + style (M7), sửa slide bằng prompt (M7) |
| P5 | **Phải nạp lại nguồn thủ công mỗi khi có nội dung mới** | Trung bình–Cao | **Chưa** → khoảng trống lớn nhất còn lại, cơ sở cho Prediction 2 |
| P6 | **Không mang được artifact ra ngoài kèm nguồn** — xuất slide/video ra thì mất citation, khó chứng minh với người nhận | Trung bình | Một phần: M8 cho xem source + prompt **trong app**, nhưng chưa đi theo file → cơ sở cho Prediction 3 |
| P7 | **Giới hạn số nguồn/notebook ở bản free** khi dùng cho dự án lớn | Trung bình | Có: đây chính là đòn bẩy upsell lên Plus ở M5 |

**Nhận xét quan trọng của tôi:** đọc bảng này theo cột cuối sẽ thấy một pattern rất rõ — **Google phản ứng nhanh với pain point về kiểm soát và bảo mật (P3, P4, P7), nhưng chậm với pain point về tự động hoá và tính di động của output (P5, P6)**. Hai cái chậm này chính là hai trong ba prediction của nhóm. Đây là cách tôi dùng community làm *chỉ báo hướng đi*, chứ không chỉ làm danh sách khiếu nại.

---

## §5 · Switching behavior — user đến từ đâu, và có rời đi không

### Họ đến từ đâu

| Từ công cụ | Lý do chuyển sang | Force tương ứng |
|---|---|---|
| ChatGPT (dán từng đoạn) | Bịa nguồn, phải fact-check lại thủ công, mất ngữ cảnh giữa các phiên | Push mạnh |
| ChatPDF / Custom GPTs | Xử lý được một file, đuối khi cần tổng hợp nhiều nguồn | Push trung bình |
| Đọc thủ công + highlight | Quá tốn thời gian so với khối lượng tài liệu | Push mạnh |
| **Không làm gì cả (non-consumption)** | Trước đây đơn giản là bỏ qua tài liệu đó | Đây mới là "đối thủ" lớn nhất |

### Họ có rời đi không?

Đây là phần khó tìm evidence nhất, và bản thân điều đó đã là một phát hiện: **rất ít người mô tả việc bỏ hẳn NotebookLM.** Mẫu hành vi phổ biến hơn là **dùng song song, phân vai theo job**:

> ChatGPT/Claude cho việc viết và động não · **NotebookLM cho việc gì cần bám nguồn** · Perplexity cho việc tìm thông tin mới ngoài tài liệu.

**Ý nghĩa cho phần switching cost:** NotebookLM không thắng bằng cách thay thế công cụ khác, mà bằng cách **chiếm giữ một vai trò riêng** trong bộ công cụ của user. Vai trò đó ("nơi chứa nguồn đáng tin của tôi") gắn với dữ liệu tích luỹ, nên khó bị lấy mất hơn nhiều so với một vai trò gắn với chất lượng output. Đây là lý do nhóm chốt **Habit** là lực giữ chân mạnh nhất chứ không phải Pull.

Các lý do rời đi có xuất hiện (rải rác, mức độ thấp):
- Chuyển sang công cụ khác vì **tổ chức đã chuẩn hoá theo Microsoft** — quyết định của công ty, không phải của user.
- Ngừng dùng vì **hết dự án**, không phải vì sản phẩm kém — đây là dạng churn theo chu kỳ, đặc thù của công cụ dự án.

---

## §6 · Ba kết luận tôi đưa vào Step 2 và Step 3

1. **JTBD đã dịch chuyển từ "hiểu" sang "sản xuất và giao đi"** — bằng chứng là U2, U3, U7 và pain point P6. Community cho thấy điều này trước cả khi Google ra Studio (M7).
2. **Lực giữ chân là dữ liệu tích luỹ, không phải tính năng** — bằng chứng là mẫu "dùng song song, phân vai" ở §5: user không so sánh chất lượng output nữa, họ giữ NotebookLM vì đồ của họ đã nằm trong đó.
3. **Hai khoảng trống Google chưa lấp là nguồn sống (P5) và provenance đi theo file (P6)** — đây là cơ sở trực tiếp cho Prediction 2 và Prediction 3.

---

## §7 · Đánh giá độ tin cậy của chính nguồn này

| Vấn đề | Cách tôi xử lý |
|---|---|
| Người đăng bài trên community **không đại diện cho user trung bình** — họ nhiệt tình hoặc bực bội hơn mức bình thường | Không dùng community để ước lượng tỷ lệ; chỉ dùng để phát hiện **loại** hành vi và **ngôn ngữ** user dùng |
| Bài khen thường xuất hiện dồn ngay sau mỗi lần ra tính năng | Đối chiếu ngày bài với ngày release trong `sources.md` trước khi coi là tín hiệu thật |
| Không đếm được số lượng chính xác | Tất cả nhận định trong file này là **định tính**, không kèm con số phần trăm |
| Một số phàn nàn đã lỗi thời sau các bản cập nhật | Cột "Google đã phản ứng chưa?" ở §4 chính là để lọc phần này ra |

**Kết luận về nguồn:** file này đủ tốt để dùng cho User & JTBD và Switching Cost, và **không được dùng** cho bất kỳ mốc nào trong timeline. Toàn bộ timeline đứng trên nguồn official ở `docs/sources.md` mục A–C.