# Step 0 — Product Selection

## Candidate products

| Product | AI có vai trò lớn? | Dữ liệu cho ≥6 mốc? | JTBD rõ? | Nguồn ban đầu | Verdict |
|---|---|---|---|---|---|
| **NotebookLM / Gemini Notebook** | ✅ AI là toàn bộ core experience | ✅ 3 năm lịch sử, changelog + App Store + X + community | ✅ "hiểu tài liệu của tôi" rất rõ | S01–S31 | ✅ **CHỌN** |
| Perplexity | ✅ | ✅ | 🟨 JTBD gần với search engine, ranh giới mờ | Blog + PH | Loại — trùng nhiều với search, ít pivot format |
| ChatGPT | ✅ | ✅ | 🟨 quá rộng, JTBD phân mảnh | Nhiều | Loại — quá lớn, khó gói trong 6–8 mốc |
| Claude Projects | ✅ | 🟨 lịch sử ngắn hơn | ✅ | Anthropic docs | Loại — chưa đủ 6 mốc quyết định lớn |

## Product được chọn

**Tên sản phẩm:** Gemini Notebook (tiền thân: **NotebookLM**, ban đầu là **Project Tailwind**)
**Website:** https://notebooklm.google
**Category:** AI research assistant / knowledge workspace (source-grounded RAG)
**Ngày/period bắt đầu phân tích:** 05/2023 (Google I/O) → 08/2026 (hiện tại)

### Vì sao chọn sản phẩm này?

> Sản phẩm có lịch sử 3 năm với **dữ liệu công khai dày và đa nguồn** (Google Blog, Workspace Updates, App Store version history, X chính chủ, community), và quan trọng hơn: nó **thực sự đổi hướng nhiều lần** — từ prototype nghiên cứu → công cụ đọc tài liệu → hiện tượng viral nhờ Audio Overview → sản phẩm có gói trả phí → module trong hệ sinh thái Gemini. Mỗi lần đổi hướng là một quyết định sản phẩm rõ ràng, đủ để "revert nguyên lý", chứ không phải chỉ thêm feature.

### AI đóng vai trò gì trong trải nghiệm?

> AI **là** sản phẩm, không phải tính năng gắn thêm. Nếu bỏ lớp LLM, cái còn lại chỉ là một folder file. Cụ thể AI đảm nhận 3 việc: (1) đọc–hiểu–trả lời có trích dẫn trên tập nguồn người dùng upload (source-grounded RAG); (2) tổng hợp tài liệu thành artifact mới — Study Guide, Briefing Doc, Audio Overview, Video Overview, Slide Deck; (3) chuyển hoá tri thức sang định dạng khác (text → audio/video) — đây là phần tạo khác biệt lớn nhất.

### Core use case ban đầu (2023)

> "Tôi có một tập tài liệu tôi tin tưởng. Hãy trả lời câu hỏi **chỉ dựa trên tập đó**, và cho tôi biết câu trả lời đến từ đoạn nào." — Chống hallucination bằng cách thu hẹp context, đổi độ sáng tạo lấy độ tin cậy.

### Core use case hiện tại (2026)

> "Tôi có một knowledge base. Hãy giúp tôi **hiểu nó, rồi biến nó thành thứ tôi cần** — bản tóm tắt, podcast để nghe khi đi đường, video giải thích, slide để trình bày, report để gửi team — và cho cả team cùng dùng chung context đó."
>
> **Dịch chuyển cốt lõi:** từ *đọc–hỏi–đáp* (consumption) sang *tổng hợp–sản xuất–chia sẻ* (production + collaboration).

## Source sanity check

- [x] Official changelog/blog tồn tại — Google Blog + Workspace Updates (S01–S14).
- [x] Có launch archive tương đương — App Store version history 2025-05 → 2026-08 (S15).
- [x] Có founder/team/official social — Sundar Pichai, Google Labs, Steven Johnson, @NotebookLM (S16–S20).
- [x] Có review/community evidence về user/JTBD — media + blog + forum (S21–S29).
- [ ] ⚠️ **Thiếu:** user voice trực tiếp từ Reddit (tool bị chặn) — xem giới hạn ở `sources.md`.

## Quality gate CP0

- [x] AI là phần quan trọng của trải nghiệm.
- [x] Có khả năng dựng ≥6 milestone → dựng được 8.
- [x] Có use case và JTBD rõ, và **có dịch chuyển** giữa early/current.
- [x] Có ≥3 nguồn timeline đáng tin cậy → có 14 nguồn official.