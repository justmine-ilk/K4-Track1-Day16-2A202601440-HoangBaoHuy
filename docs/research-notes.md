# Research Notes — Gemini Notebook (NotebookLM)

> File ghi chú thô. Chưa phải nội dung nộp. Nội dung đã chốt nằm ở `timeline.md`, `user-jtbd.md`, `predictions.md`.
>
> **Nhóm:** Nguyễn Phi Hoàng (A) · Hoàng Bảo Huy (B) · Nguyễn Hải Yên (C) · Nguyễn Huy Toàn (D)

## Research question backlog

- [x] Product launch ban đầu giải quyết vấn đề gì? → Hallucination/thiếu trust của AI tổng quát (M1)
- [x] Ai là early adopters? → Researcher/nhà báo xử lý khối tài liệu lớn (`user-jtbd.md` §1)
- [x] 6–8 product decisions lớn nhất là gì? → 8 mốc trong `timeline.md`
- [x] Khi nào positioning/segment/pricing thay đổi? → M4 (segment), M5 (pricing), M8 (positioning)
- [x] Những user complaint nào lặp lại? → 7 pain point, xem `step0-Reddit-*.md` §4
- [x] Điều gì khiến user chuyển sang hoặc rời sản phẩm? → Chuyển sang: từ ChatGPT/ChatPDF/đọc thủ công/không làm gì. Rời đi: hiếm — mẫu phổ biến là **dùng song song, phân vai theo job**
- [x] Roadmap/job posts gần đây signal điều gì? → Hướng team/enterprise, củng cố P1

## Notes by researcher

### Nguyễn Phi Hoàng (A) — Official changelog / Google Blog

**Source:** S01–S14
**Facts:**
- Project Tailwind công bố tại I/O 2023-05-10; đổi tên NotebookLM 2023-07-12.
- 2024-06-06: mở 200+ quốc gia, Gemini 1.5 Pro, nhận Slides/web URL/inline citation.
- 2024-09-11: Audio Overview.
- 2024-10-17 steer audio + Business; 2024-12-18 Plus + Deep Research.
- 2025-05-19 mobile app; 2025-07 Video Overviews; 2025-08 80+ ngôn ngữ; 2025-10 Nano Banana + Explainer/Brief.
- 2026-07 rebrand Gemini Notebook.

**Potential milestone:** Tất cả các mốc trên đều được cân nhắc; 6 mốc bị loại (xem `decision-log.md` D03, D04).

**Interpretation — chưa xác minh:**
- Giả thuyết nhóm: viral của Audio Overview là **ngoài dự kiến** của Google — bằng chứng gián tiếp là steer audio và Business được đẩy ra chỉ ~1 tháng sau. Chưa có nguồn founder nào xác nhận điều này.

### Hoàng Bảo Huy (B) — App Store version history

**Source:** S15
**Facts:** Nhịp release mobile 2025-05 → 2026-08. Các bản đáng chú ý: 1.28.10 tùy biến Video Overview; 1.29.8 sửa slide bằng prompt; 1.32.7 Cinematic Video; 1.37.7–1.38.7 Reports + Drive Picker; 1.40.7 sharing; 1.46.5–1.46.7 Short Video Overviews; 1.49.7 ghi "NotebookLM is now called Gemini Notebook".

**Interpretation — chưa xác minh:**
- Nhịp release mobile rất dày (gần như 2 tuần/bản) → suy đoán đây là kênh phân phối được ưu tiên. Chưa có nguồn xác nhận.
- **Xung đột:** App Store ghi rebrand ở bản 1.49.7 (25/07/2026), Workspace Updates ghi 16/07/2026. Giả thuyết: một bên là ngày công bố, một bên là ngày build mobile ghi nhận.

### Nguyễn Hải Yên (C) — Community / user voice

**Source:** S25–S29. Chi tiết đầy đủ trong `step0-Reddit-Community-Signals-NotebookLM.md`.

**Facts — 7 use case tự phát:** chống trì hoãn đọc (nghe Audio Overview khi di chuyển) · bản tin cá nhân theo chủ đề ngách · mỗi client một notebook · ôn thi có cấu trúc · nghiên cứu học thuật/viết sách · kho tri thức cá nhân (PKM) · biến nội dung dài thành slide/video để dạy lại.

**Facts — 7 pain point:** tên gọi gây hiểu lầm · lo Google khai tử · lo dữ liệu bị dùng để train · muốn kiểm soát output nhiều hơn · phải nạp lại nguồn thủ công · artifact xuất ra mất citation · giới hạn free tier.

**Interpretation — nhận định của tôi:**
- Đọc bảng pain point theo cột "Google đã phản ứng chưa" lộ ra một pattern: **Google phản ứng nhanh với pain point về kiểm soát và bảo mật, chậm với pain point về tự động hoá và tính di động của output.** Hai cái chậm chính là cơ sở cho Prediction 2 và 3.
- Rất ít người mô tả việc **bỏ hẳn** NotebookLM. Mẫu phổ biến hơn là dùng song song, phân vai theo job — ChatGPT/Claude để viết, NotebookLM cho việc cần bám nguồn, Perplexity để tìm thông tin mới. Suy ra: sản phẩm thắng bằng cách **chiếm một vai trò riêng**, không phải bằng cách thay thế công cụ khác.
- Việc user tự làm thủ công tính năng "bản tin hằng tuần" là dấu hiệu kinh điển của nhu cầu chưa được phục vụ → evidence chính cho P2.

**Giới hạn tôi tự nhận:** người đăng bài trên community không đại diện cho user trung bình. Vì vậy tôi chỉ dùng nguồn này để phát hiện **loại hành vi** và **ngôn ngữ user dùng**, không dùng để ước lượng tỷ lệ, và toàn bộ nhận định đều là định tính.

### Nguyễn Huy Toàn (D) — X.com / signals cho prediction

**Source:** S16–S22, S31
**Facts:** Google Labs xác nhận global rollout (2024-06); Google công bố Video Overviews (2025-07); Sundar Pichai post về đổi output language (2025-04).

**Interpretation — chưa xác minh:**
- User voice trên X thiên về creator/educator (S21: dùng tạo slideshow từ video dài) → có thể là nhóm đang tăng nhanh, nhưng mẫu quá nhỏ để kết luận.
- S31 (X trending) **không dùng làm fact**, chỉ ghi nhận là tín hiệu xu hướng.

**Việc còn phải làm:** Tìm job posting của team NotebookLM/Gemini Notebook — nếu có tin tuyển enterprise PM/solutions engineer thì đây là evidence mạnh cho P1.

## Candidate milestone pool

| Candidate | Date | Product decision | Evidence | Keep/Drop | Reason |
|---|---|---|---|---|---|
| C01 | 2023-05 | Project Tailwind | S01 | **Keep → M1** | Quyết định nền tảng: grounding |
| C02 | 2023-07 | NotebookLM + UI 3 cột | S02 | **Keep → M2** | Chọn workspace thay vì chatbox |
| C03 | 2023-12 | Nâng lên Gemini Pro | S03 | **Drop** | Nâng cấp model, trải nghiệm không đổi |
| C04 | 2024-06 | Global + 1.5 Pro + đa nguồn | S04, S16 | **Keep → M3** | Mở rộng định nghĩa "nguồn" |
| C05 | 2024-09 | Audio Overview | S05 | **Keep → M4** | Format arbitrage, điểm gãy segment |
| C06 | 2024-10 | Steer audio + Business | S06 | **Keep → gộp M5** | Cùng mạch monetization |
| C07 | 2024-12 | Plus + Deep Research | S07 | **Keep → gộp M5** | Cùng mạch monetization |
| C08 | 2025-04 | Audio 50+ ngôn ngữ | S24 | **Drop** | Mở rộng phạm vi M4 |
| C09 | 2025-05 | Mobile app | S08, S15 | **Keep → M6** | Điểm vào mới, hai chiều capture/consume |
| C10 | 2025-07 | Video Overviews + Studio | S09, S19 | **Keep → M7** | Chuyển từ hiểu sang sản xuất |
| C11 | 2025-10 | Nano Banana + Explainer/Brief | S11 | **Drop** | Nâng chất lượng trong hướng M7 |
| C12 | 2026-03 | Sửa slide bằng prompt | S15 | **Merge vào M7** | Generation → Iteration, cùng mạch |
| C13 | 2026-05 | Notebook sharing | S15 | **Merge vào M8** | Tiền đề cho shared context |
| C14 | 2026-06 | Short Video Overviews | S15 | **Drop** | Biến thể format |
| C15 | 2026-07 | Rebrand + Gemini Apps | S12, S13 | **Keep → M8** | Đổi vị thế sản phẩm |
| C16 | 2026-08 | Thêm định dạng export | S15 | **Drop** | Changelog |

## Open questions — đã xử lý

| Câu hỏi | Kết luận |
|---|---|
| Deep Research nằm ở gói nào? | Công bố cùng đợt NotebookLM Plus (12/2024). Memo dùng cách diễn đạt "đóng gói cùng đợt Plus", không khẳng định độc quyền gói trả phí — xem V4 |
| Có nguồn nào xác nhận viral Audio Overview ngoài dự kiến của Google? | Không có tuyên bố chính thức. Nhóm giữ đây là **nhận định**, dựa trên bằng chứng gián tiếp: steer audio và Business được đẩy ra chỉ ~1 tháng sau |
| Có ai công khai rời bỏ NotebookLM? | Rất hiếm. Mẫu phổ biến là dùng song song. Hai lý do rời đi có thật nhưng mức thấp: tổ chức chuẩn hoá theo Microsoft, và hết dự án (churn theo chu kỳ) |
| Số liệu user mix 35/27/22 từ báo cáo nào? | Không truy được → **bỏ hẳn**, thay bằng mô tả định tính — xem V7 |

## Câu hỏi để mở cho vòng sau

- [ ] Nếu Google mở API/connector cho notebook, switching cost sẽ thay đổi thế nào? (liên quan trực tiếp tới kịch bản "nếu Habit biến mất" ở `user-jtbd.md` §5)
- [ ] Microsoft Copilot có tính năng tương đương shared notebook chưa? (ảnh hưởng cửa sổ thời gian của P1)