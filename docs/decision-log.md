# Decision Log

Ghi các quyết định do **nhóm** đưa ra để phân biệt với output do AI gợi ý.

**Thành viên:** Nguyễn Phi Hoàng (A) · Hoàng Bảo Huy (B) · Nguyễn Hải Yên (C) · Nguyễn Huy Toàn (D)

| ID | Date | Decision | Options considered | Evidence | Why chosen | Participants |
|---|---|---|---|---|---|---|
| D01 | 2026-08 | Chọn **NotebookLM / Gemini Notebook** làm sản phẩm teardown | NotebookLM / Perplexity / ChatGPT / Claude Projects | S01–S31 | Đủ 3 năm dữ liệu công khai đa nguồn; **có pivot thật** (grounding → viral audio → monetize → ecosystem), không chỉ cộng dồn feature; JTBD rõ và có dịch chuyển đo được | Hoàng · Huy · Yên · Toàn |
| D02 | 2026-08 | Chia research theo **4 loại nguồn**, mỗi người một mảng | Chia theo giai đoạn thời gian / chia theo loại nguồn | — | Chia theo nguồn giúp mỗi người thành thạo một hệ nguồn và dễ cross-check chéo; chia theo thời gian dễ tạo điểm mù ở nguồn nào đó | Hoàng · Huy · Yên · Toàn |
| D03 | 2026-08 | **Loại** mốc nâng cấp Gemini Pro (12/2023) khỏi timeline | Giữ làm M3 / Loại | S03 | Là nâng cấp năng lực model, **trải nghiệm và định vị sản phẩm không đổi** → không đủ tư cách product decision. Giữ lại sẽ biến timeline thành changelog | Hoàng · Huy · Yên · Toàn |
| D04 | 2026-08 | Loại thêm 5 candidate: mở rộng ngôn ngữ Audio, Nano Banana, Short Video Overviews, LaTeX/Drive Picker, thêm định dạng export | Giữ / Loại | S10, S11, S15 | Đều là mở rộng phạm vi hoặc cải tiến trong hướng đã có (M4, M7), không mở hướng mới | Hoàng · Huy · Yên · Toàn |
| D05 | 2026-08 | Gộp Steer Audio + Business + Plus thành **một mốc M5** | Tách 3 mốc / gộp 1 | S06, S07 | Ba việc xảy ra trong ~2 tháng và phục vụ **cùng một quyết định**: chuyển viral thành doanh thu bằng cách bán quyền kiểm soát. Tách ra sẽ làm loãng nguyên lý | Hoàng · Huy · Yên · Toàn |
| D06 | 2026-08 | **Không bịa** dữ liệu Reddit khi tool không truy cập được | Để AI viết theo suy đoán / ghi rõ giới hạn | — | Vi phạm nguyên tắc AI log và rủi ro cao nhất là bằng chứng người dùng giả. "Không tìm thấy" là kết quả research hợp lệ | Hoàng · Huy · Yên · Toàn |
| D07 | 2026-08 | **Loại** claim "Gemini 3.5" và "Cloud Code Execution" khỏi memo | Giữ kèm chú thích unverified / loại hẳn | — | Chỉ xuất hiện ở một file step0, không cross-check được với nguồn official nào. Giữ lại kèm chú thích vẫn khiến người đọc mặc định là fact | Hoàng · Huy · Yên · Toàn |
| D08 | 2026-08 | Giữ nguyên **xung đột ngày rebrand** (16/07 vs 25/07/2026), memo dùng "07/2026" | Chọn một ngày / ghi nhận xung đột | S13, S15 | Chọn bừa một ngày là che giấu điểm chưa chắc chắn. Ghi nhận xung đột trung thực hơn và không ảnh hưởng lập luận | Hoàng · Huy · Yên · Toàn |
| D09 | 2026-08 | Chọn **Habit** là lực giữ user mạnh nhất, không phải Pull | Pull (Audio/Video Overview) / Habit (accumulated context) | `user-jtbd.md` §5 | Pull mạnh nhưng **bắt chước được** — đối thủ đã làm text-to-podcast. Khối tri thức user tự nạp mới là thứ không sao chép được, và timeline cho thấy Google bồi đắp nó nhất quán qua M2→M8 | Hoàng · Huy · Yên · Toàn |
| D10 | 2026-08 | Chọn **P1 (enterprise expansion)** là prediction tự tin nhất | P1 / P2 / P3 | `predictions.md` | P1 có 3 lớp bằng chứng cùng hướng (tiền lệ M5, hạ tầng M8, động cơ kinh tế) và là điều kiện dẫn tới P3 | Hoàng · Huy · Yên · Toàn |

## Quyết định còn để mở

| Vấn đề | Trạng thái | Ghi chú |
|---|---|---|
| Nếu Google mở API/connector cho notebook, switching cost đổi thế nào? | 🟨 Để mở | Liên quan trực tiếp tới kịch bản "nếu Habit biến mất" ở `user-jtbd.md` §5 — nhóm ghi nhận là câu hỏi mở, không đưa vào prediction vì chưa có tín hiệu nào |
| Microsoft Copilot đã có shared notebook tương đương chưa? | 🟨 Để mở | Ảnh hưởng **cửa sổ thời gian** của P1 chứ không ảnh hưởng hướng của P1 |