# Team Workboard

## Members

| | Họ tên | MHV | Vai trò chính | Secondary role |
|---|---|---|---|---|
| A | **Nguyễn Phi Hoàng** | 2A202601818 | Official changelog / Google Blog (S01–S14) | Timeline owner |
| B | **Hoàng Bảo Huy** | 2A202601440 | App Store version history (S15) | Mobile / release cadence |
| C | **Nguyễn Hải Yên** | 2A202601604 | Community / user voice (S25–S29) | User & JTBD owner |
| D | **Nguyễn Huy Toàn** | 2A202601716 | X.com / founder signals (S16–S22) | Predictions owner |

## Task board

| Task | Owner | Reviewer | Due | Status | Output |
|---|---|---|---|---|---|
| Source discovery | A · B · C · D | All | — | 🟩 | `sources.md` — 31 nguồn, 5 bậc tin cậy |
| Timeline candidates | A (Hoàng) + B (Huy) | All | — | 🟩 | `timeline.md` — 8 mốc, loại 6 candidate |
| User research | C (Yên) | All | — | 🟩 | `user-jtbd.md` + `step0-Reddit-*.md` |
| Predictions | D (Toàn) | All | — | 🟩 | `predictions.md` — 3 predictions |
| AI log merge | C (Yên) | All | — | 🟩 | `ai-log.md` — 12 hoạt động, 4 model |
| Verify claim queue | A (Hoàng) · C (Yên) · D (Toàn) | All | — | 🟩 | V1–V7 trong `sources.md` |
| Memo synthesis | All | All | — | 🟩 | `memo.md` |
| Slides | All | All | — | 🟩 | `slides.html` → in ra `slides.pdf` |

## Sync checkpoints

### Sync 1 — Chốt product

**Decision:** Chọn Gemini Notebook (NotebookLM).
**Reason:** 3 năm dữ liệu công khai đa nguồn, và quan trọng hơn là sản phẩm **có pivot thật** chứ không chỉ cộng dồn feature — đủ chất liệu để revert nguyên lý ở mỗi mốc. Xem `decision-log.md` D01.

### Sync 2 — Chốt 8 milestones

**Kept:** M1 Project Tailwind · M2 UI 3 cột · M3 Global+đa nguồn · M4 Audio Overview · M5 Steer+Business+Plus · M6 Mobile · M7 Video/Studio · M8 Rebrand+Gemini Apps
**Dropped:** Gemini Pro upgrade (12/2023) · Audio 50+ ngôn ngữ · Nano Banana · Short Video Overviews · LaTeX/Drive Picker · Thêm định dạng export
**Reason:** Tiêu chí duy nhất — mốc phải trả lời được "quyết định sản phẩm nào đã xảy ra ở đây?". Nâng cấp năng lực và mở rộng phạm vi trong hướng đã có đều bị loại. Xem `decision-log.md` D03, D04, D05.

### Sync 3 — Chốt 3 predictions

**Selected:** P1 Enterprise/team expansion (High) · P2 Live/agentic sources (Medium) · P3 Provenance hạng nhất (Medium/High)
**Rejected:** Các dự đoán không dẫn ngược được về milestone cụ thể + điểm trong Step 2.
**Tự tin nhất:** P1 — ba lớp bằng chứng cùng hướng, và là điều kiện dẫn tới P3. Xem `decision-log.md` D10.

## Cách nhóm chia model để cross-check chéo

| Thành viên | Mảng nguồn | Model | Lý do |
|---|---|---|---|
| A — Nguyễn Phi Hoàng | Google Blog / Workspace Updates | Gemini + NotebookLM | Hỏi đáp có citation trên chính bài blog gốc |
| B — Hoàng Bảo Huy | App Store version history | ChatGPT | Bóc tách danh sách dài thành bảng có cấu trúc |
| C — Nguyễn Hải Yên | Community / user voice | Claude | Cụm hoá văn bản tự do thành theme, giữ được sắc thái |
| D — Nguyễn Huy Toàn | X.com / signals | Grok + Perplexity | Grok đọc tín hiệu, Perplexity truy nguồn gốc claim |

**Quy tắc:** một claim chỉ vào memo khi có người khác dùng model khác kiểm chứng lại, hoặc truy được về nguồn official bậc 1–3. Chính chỗ hai model bất đồng là chỗ nhóm tìm ra sai lệch ngày rebrand (V1).

## Rủi ro đã xử lý

| Rủi ro | Cách nhóm xử lý | Trạng thái |
|---|---|---|
| Timeline biến thành changelog | Áp câu hỏi lọc "bỏ mốc này thì câu chuyện có đứt không?" → loại 6 candidate | 🟩 |
| Nguyên lý bị đặt tên rỗng nghĩa | Buộc mỗi nguyên lý phải viết được chuỗi nhân quả đầy đủ | 🟩 |
| Prediction cảm tính | Mỗi prediction bắt buộc cite milestone + điểm ở Step 2, kèm điều kiện gãy | 🟩 |
| Dùng số liệu không rõ nguồn | Truy ngược bằng Perplexity, không ra báo cáo gốc → bỏ hẳn con số | 🟩 |
| Nguồn community bị dùng sai chỗ | Giới hạn cứng: chỉ dùng cho User/JTBD, tuyệt đối không dùng cho timeline | 🟩 |