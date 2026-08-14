# Step 3 — Three Predictions (6–12 tháng tới, tính từ 08/2026)

> **Nguyên tắc:** mỗi prediction phải (a) cụ thể tới mức 6–12 tháng sau kiểm tra được đúng/sai, (b) dẫn ngược về ít nhất một milestone ở Step 1 và một điểm ở Step 2, (c) nêu rõ giả định nào gãy thì prediction sai.

---

## Prediction 1 — Segment expansion (B2B / Enterprise)

**Loại:** Segment expansion + Monetization
**Dự đoán 6–12 tháng:**

> Trong 12 tháng tới (đến ~08/2027), Google sẽ đẩy Gemini Notebook sâu hơn vào **hướng team/enterprise**, với ít nhất **hai trong ba** dấu hiệu sau: (1) quyền quản trị cấp tổ chức cho notebook — phân quyền, audit, admin console trong Workspace; (2) notebook tự động đồng bộ với một nguồn sống (Drive folder / Shared Drive / connector nội bộ) thay vì phải nạp thủ công từng file; (3) Gemini Notebook được đóng gói thành một phần tính phí rõ ràng trong gói Workspace Business/Enterprise thay vì chỉ là gói Plus cho cá nhân.

**Evidence chain:**
- **Timeline evidence:** **M5** (2024-10 → 12) — NotebookLM Business ra đời ngay sau viral, cho thấy B2B đã nằm trong kế hoạch từ sớm và rào cản được nhận diện là *data governance*, không phải tính năng. **M8** (2026-07) — sharing/collaboration + rebrand vào hệ Gemini là bước hạ tầng bắt buộc phải có trước khi bán cho tổ chức.
- **User/JTBD evidence:** JTBD phụ ở Step 2 ("tri thức của team nằm rải rác trong Drive... cần không gian nguồn dùng chung") vừa mới xuất hiện cùng M8 — nhu cầu đã có nhưng công cụ mới chỉ đáp ứng ở mức chia sẻ thủ công. Khoảng trống rõ: chia sẻ được rồi nhưng chưa quản trị được.
- **External signal:** Định vị cạnh tranh trực diện với Microsoft Copilot ở mảng team knowledge (S23 đã bắt đầu khung so sánh "beats ChatGPT for team projects").

**Lập luận:** `Past decision pattern → Current pressure → Likely next move`

Pattern lặp lại xuyên timeline: Google luôn **dùng free tier để tạo thói quen, rồi bán thứ mà tổ chức cần chứ cá nhân không cần** — chính xác là những gì xảy ra ở M5 (steer + cam kết không train + Deep Research). Áp lực hiện tại: consumer AI đang bị commodity hoá dữ dội, biên lợi nhuận nằm ở hợp đồng doanh nghiệp; đồng thời Google đã có sẵn kênh phân phối Workspace mà đối thủ độc lập không có. M8 vừa đặt xong hai viên gạch cuối (shared context + thương hiệu thống nhất). Bước tiếp theo hợp lý nhất là **biến shared notebook thành managed asset** — vì không có admin/audit thì phòng IT không phê duyệt được, và không phê duyệt được thì không có hợp đồng.

**Assumption quan trọng:** Google tiếp tục coi Gemini Notebook là sản phẩm có tên riêng, có đường doanh thu riêng, chứ không hoà tan thành một nút bấm trong Gemini.
**Điều gì nếu sai sẽ làm prediction "gãy":** Nếu Google quyết định Notebook chỉ là **tính năng đính kèm miễn phí** để giữ chân người dùng Workspace (không tính phí riêng), thì phần monetization của dự đoán sai — dù phần quản trị/đồng bộ vẫn có thể đúng.
**Confidence:** **High**

---

## Prediction 2 — Từ nguồn tĩnh sang nguồn sống (Live / Agentic sources)

**Loại:** Feature expansion (thay đổi bản chất "source")
**Dự đoán 6–12 tháng:**

> Gemini Notebook sẽ phá vỡ giả định "source là file tĩnh do người dùng upload" bằng cách hỗ trợ **nguồn tự cập nhật**: notebook kết nối tới một folder Drive / feed / connector và **tự nạp nội dung mới**, kèm khả năng thông báo hoặc sinh bản cập nhật định kỳ (kiểu "có gì mới trong nguồn của bạn tuần này"). Dấu hiệu kiểm chứng: xuất hiện tính năng có tên gọi kiểu *auto-sync source*, *notebook updates*, *scheduled brief*, hoặc Deep Research chạy định kỳ thay vì chạy một lần.

**Evidence chain:**
- **Timeline evidence:** **M3** (2024-06) — lịch sử sản phẩm là một chuỗi liên tục **nới rộng định nghĩa "nguồn"**: PDF → Docs → YouTube → Slides → web URL. Trục mở rộng còn lại chưa chạm tới chính là *thời gian* (nguồn tĩnh → nguồn sống). **M5** — Deep Research đã cho AI quyền chủ động đi tìm nguồn mới ngoài tập user upload; đây là tiền lệ trực tiếp về mặt sản phẩm lẫn kỹ thuật.
- **User/JTBD evidence:** Use case "theo dõi chủ đề ngách" trong `step0-Reddit-Community-Signals` — người dùng đang **tự làm thủ công**: transcribe YouTube channel hàng tuần rồi nạp vào để lấy briefing. Đây là dấu hiệu kinh điển của một job đã tồn tại nhưng sản phẩm chưa phục vụ: user tự dựng quy trình chắp vá quanh công cụ. Tương tự với use case client management (mỗi client một notebook, phải tự nạp transcript sau mỗi cuộc họp).
- **External signal:** Xu hướng chung của ngành trong 2025–2026 là chuyển từ chat thụ động sang agent chủ động chạy nền.

**Lập luận:**

Nhìn theo pattern: mỗi lần Google gỡ một loại ma sát nạp nguồn (M3), tệp user lại mở rộng. Ma sát lớn nhất còn lại **không phải là định dạng mà là tính lặp lại** — user phải nạp lại mỗi khi có nội dung mới, khiến notebook về bản chất là ảnh chụp một thời điểm. Sức ép hiện tại: khi đã có shared team notebook (M8), một knowledge base đứng yên sẽ lỗi thời rất nhanh và mất giá trị đúng vào lúc nó cần đáng tin nhất. Nước đi tiếp theo hợp logic là để notebook **tự sống**.

Thêm một lý do chiến lược: nguồn sống làm switching cost tăng vọt. Notebook tĩnh có thể export đi; notebook đang gắn với luồng dữ liệu đang chảy của bạn thì rời đi tốn kém hơn nhiều — đúng hướng bồi đắp Habit force đã phân tích ở Step 2 §5.

**Assumption quan trọng:** Chi phí tính toán cho việc re-index/re-summarize định kỳ đủ rẻ để triển khai ở quy mô lớn (ít nhất trong gói trả phí).
**Điều gì nếu sai sẽ làm prediction "gãy":** Nếu Google coi việc này thuộc về Gemini/Workspace Flows chứ không thuộc Notebook (tức phân vai: Gemini làm phần chủ động, Notebook giữ vai trò kho tĩnh có grounding chặt), thì tính năng sẽ ra đời **ở sản phẩm khác** và prediction sai về địa chỉ. Rủi ro này có thật vì M8 cho thấy Google đang cố ý giữ ranh giới hành vi giữa hai sản phẩm.
**Confidence:** **Medium**

---

## Prediction 3 — Provenance trở thành tính năng hạng nhất

**Loại:** Feature expansion / Trust & compliance
**Dự đoán 6–12 tháng:**

> Google sẽ nâng **khả năng truy vết và kiểm chứng output** từ một chi tiết phụ thành một trụ tính năng rõ ràng: ít nhất một trong các dấu hiệu — (1) artifact xuất ra (video, slide, report, PDF/DOCX) mang theo citation hoặc metadata nguồn ngay trong file khi share ra ngoài; (2) có chế độ đánh dấu/cảnh báo phần nội dung AI suy luận thêm so với phần bám sát nguồn; (3) có báo cáo/kiểm tra mức độ "grounded" của một artifact trước khi người dùng gửi đi.

**Evidence chain:**
- **Timeline evidence:** **M1** — grounding + citation là lời hứa gốc và là moat của sản phẩm. **M8** — Google **vừa mới** thêm khả năng xem source + prompt đã dùng để tạo artifact (S15). Đây là bước đầu tiên và rõ ràng chưa hoàn chỉnh: hiện chỉ xem được *trong* app, chưa đi theo file khi share ra ngoài.
- **User/JTBD evidence:** Step 2 §4 — Anxiety "không chắc output AI đủ tin để giao đi" là rào cản còn lại. Và JTBD hiện tại là **giao deliverable cho người khác** (M7): khoảnh khắc user gửi một slide deck AI-generated cho sếp là khoảnh khắc họ chịu trách nhiệm cá nhân về nội dung đó — nhu cầu chứng minh nguồn đạt đỉnh đúng lúc đó, nhưng sản phẩm hiện bỏ trống.
- **External signal:** Áp lực quy định về minh bạch nội dung AI (EU AI Act và các khung tương đương) tăng dần trong giai đoạn này; nhóm khách hàng enterprise ở P1 là nhóm nhạy cảm nhất với yêu cầu audit.

**Lập luận:**

Pattern xuyên suốt timeline: **mỗi khi Google mở rộng khả năng sinh nội dung, một vòng sau đó họ bồi lại phần trust.** M4 mở Audio Overview → M5 thêm steer để user kiểm soát. M7 mở Video/Studio sản xuất hàng loạt artifact → M8 thêm hiển thị source+prompt. Nếu P1 đúng (đẩy vào enterprise), áp lực này tăng gấp bội: cá nhân dùng sai thì tự chịu, tổ chức dùng sai thì thành rủi ro pháp lý — và phòng compliance sẽ đòi audit trail trước khi ký hợp đồng.

Nói cách khác, P3 gần như là **hệ quả bắt buộc của P1**. Đây cũng là lý do nhóm xếp P1 là dự đoán tự tin nhất — nó là mắt xích mà hai dự đoán còn lại đều móc vào.

**Assumption quan trọng:** Google tiếp tục coi grounding/verifiability là điểm khác biệt cốt lõi cần bảo vệ, thay vì đánh đổi lấy sự mượt mà khi hoà vào Gemini.
**Điều gì nếu sai sẽ làm prediction "gãy":** Nếu cuộc cạnh tranh 12 tháng tới xoay quanh **tốc độ và độ đẹp của output** thay vì độ tin cậy, Google có thể ưu tiên thêm format mới (nhiều kiểu video/artifact hơn) và để provenance dừng ở mức hiện tại. Tín hiệu sớm cho thấy nhóm sai: các bản cập nhật liên tiếp chỉ xoay quanh style/format mà không chạm tới citation trong file export.
**Confidence:** **Medium/High**

---

## Prediction comparison

| Prediction | Evidence strength | Uncertainty chính | Confidence | Nhóm tự tin nhất? |
|---|---|---|---|---|
| **P1 — Enterprise/team expansion** | Mạnh — có tiền lệ trực tiếp (M5 Business) + hạ tầng vừa hoàn thiện (M8) + động cơ doanh thu rõ | Hình thức đóng gói/tính phí | **High** | ✅ |
| **P2 — Live/agentic sources** | Trung bình–mạnh — pattern mở rộng nguồn rất nhất quán (M3), Deep Research là tiền lệ (M5), user đang tự chắp vá | Có thể ra đời ở Gemini/Workspace Flows thay vì trong Notebook | **Medium** | ⬜ |
| **P3 — Provenance hạng nhất** | Trung bình–mạnh — bám đúng moat gốc (M1) và bước đi mới nhất (M8), cộng áp lực quy định | Có thể bị ưu tiên sau các format mới | **Medium/High** | ⬜ |

**Dự đoán nhóm tự tin nhất:** **P1**.
**Vì sao:** P1 có ba lớp bằng chứng cùng chỉ một hướng — tiền lệ hành vi (Google đã từng làm đúng như vậy ở M5), hạ tầng vừa được xây xong (M8 sharing + rebrand), và động cơ kinh tế rõ ràng (biên lợi nhuận nằm ở B2B). Ngoài ra P1 là điều kiện dẫn tới P3, nên nếu P1 sai thì phần lớn khung phân tích của nhóm cần xem lại.

**Giả định chung nếu gãy sẽ ảnh hưởng cả 3 dự đoán:**
> Gemini Notebook vẫn tồn tại như một sản phẩm có tên riêng và có lộ trình riêng. Nếu Google hoà tan hoàn toàn nó thành một chế độ bên trong Gemini (điều mà rebrand M8 đã hé ra khả năng), thì cả ba dự đoán đều mất địa chỉ — tính năng có thể vẫn xuất hiện, nhưng không phải dưới dạng sản phẩm mà nhóm đang phân tích.

## Quality gate CP3

- [x] Đúng 3 prediction.
- [x] Mỗi prediction cụ thể, có dấu hiệu kiểm chứng đúng/sai trong 6–12 tháng.
- [x] Mỗi prediction dẫn về evidence ở Step 1 (milestone) và Step 2 (user/JTBD/switching).
- [x] Ghi rõ assumption + điều kiện làm prediction gãy + confidence.