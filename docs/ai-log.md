# Step 4 — AI Log

> Mục tiêu: khai báo trung thực AI đã hỗ trợ gì và nhóm đã kiểm chứng/phản biện thế nào.

## 0. Cách nhóm phân bổ model — và vì sao

Nhóm cố ý **không dùng một model duy nhất**. Lý do: mỗi model mạnh ở một khâu khác nhau, và quan trọng hơn — dùng nhiều model cho phép **cross-check chéo output của nhau**, biến chính sự bất đồng giữa các model thành tín hiệu cảnh báo.

| Thành viên | MHV | Mảng nguồn | Model chính | Vì sao chọn model này cho mảng đó |
|---|---|---|---|---|
| **A — Nguyễn Phi Hoàng** | 2A202601818 | Official changelog / Google Blog | **Gemini + NotebookLM** | Nạp thẳng toàn bộ bài blog Google vào NotebookLM để hỏi đáp có citation — dùng chính sản phẩm đang teardown để nghiên cứu nó, và mọi câu trả lời đều truy được về đoạn gốc |
| **B — Hoàng Bảo Huy** | 2A202601440 | App Store version history | **ChatGPT** | Việc chính là bóc tách và chuẩn hoá một danh sách release dài thành bảng có cấu trúc; đây là task xử lý dữ liệu lặp, không cần suy luận sâu |
| **C — Nguyễn Hải Yên** | 2A202601604 | Community / user voice | **Claude** | Việc chính là đọc khối lượng lớn văn bản người dùng viết tự do rồi cụm hoá thành theme; cần khả năng giữ sắc thái và không tự tin thái quá khi dữ liệu mỏng |
| **D — Nguyễn Huy Toàn** | 2A202601716 | X.com / signals cho prediction | **Grok + Perplexity** | Grok để đọc tín hiệu trên X; Perplexity để truy nguồn gốc của một claim (nó trả link trực tiếp, tiện cho việc bác bỏ) |
| **Cả nhóm** | — | Tổng hợp, phản biện, ghép memo | **Claude (Sonnet 5) qua Claude Code** | Giữ toàn bộ file trong repo cùng lúc để kiểm tra tính nhất quán chéo giữa các bước |

**Quy tắc bắt buộc của nhóm:** một claim chỉ được vào memo khi **ít nhất một người khác, dùng một model khác, kiểm chứng lại được** — hoặc khi truy được về nguồn official bậc 1–3.

---

## 1. Bảng khai báo chi tiết

| ID | Việc | Ai làm | Tool/Model | Prompt/Task tóm tắt | AI output dùng để làm gì | Nhóm kiểm chứng/phản biện thế nào | Kết quả |
|---|---|---|---|---|---|---|---|
| AI01 | Gom changelog official | **Hoàng (A)** | NotebookLM (Gemini) | Nạp 14 bài Google Blog + Workspace Updates, hỏi "các thay đổi lớn theo thứ tự thời gian là gì" | Danh sách mốc thô kèm citation | Hoàng mở từng link gốc đối chiếu ngày và nội dung. **NotebookLM ghi nhầm thứ tự 2 mốc cuối 2024** do hai bài đăng gần nhau — phát hiện khi đối chiếu và sửa lại | S01–S14 |
| AI02 | Bóc tách version history | **Huy (B)** | ChatGPT | Dán toàn bộ version history App Store, yêu cầu lập bảng version–ngày–thay đổi | Bảng 30+ bản release | Huy **loại 2/3 số dòng** vì chỉ là bug fix. ChatGPT có xu hướng coi mọi dòng đều đáng kể — Huy phải tự áp tiêu chí "có đổi trải nghiệm không" | S15 |
| AI03 | Đối chiếu chéo changelog vs App Store | **Hoàng + Huy** | Gemini vs ChatGPT | Mỗi người tự dựng timeline từ nguồn của mình rồi ghép | Hai timeline độc lập | **Phát hiện lệch ngày rebrand** (16/07 vs 25/07/2026) — chính nhờ dùng hai nguồn + hai model độc lập. Kết luận: không mâu thuẫn, là độ trễ release. Xem V1 trong `sources.md` | V1 |
| AI04 | Cụm hoá user voice | **Yên (C)** | Claude | Đưa các bài viết/thảo luận người dùng, yêu cầu nhóm thành theme về use case và pain point | 7 use case + 7 pain point | Yên **bác bản draft đầu** vì gộp "muốn kiểm soát output" và "muốn tự động cập nhật" thành một theme, trong khi đây là hai job khác nhau và Google phản ứng khác nhau với từng cái. Tách ra mới lộ được pattern ở §4 | `step0-Reddit-*.md` |
| AI05 | Truy nguồn số liệu user mix | **Yên + Toàn** | Perplexity | "Số liệu 35% researcher / 27% marketing của NotebookLM đến từ báo cáo nào?" | Không truy được về báo cáo gốc | Nhóm **bỏ hẳn con số**, thay bằng mô tả định tính. Đây là ví dụ dùng AI để **bác bỏ** một claim, không phải để tìm claim | V7 |
| AI06 | Lọc tín hiệu X | **Toàn (D)** | Grok | Tìm post chính chủ Google/Labs/team về NotebookLM | 10 nguồn X | Toàn **không dùng post X làm fact chính**. Mọi claim phải khớp Google Blog/Workspace Updates mới giữ. X trending (S31) bị hạ xuống mức Low, chỉ ghi nhận là tín hiệu | S16–S22, S31 |
| AI07 | Chọn 8 mốc từ 16 candidate | Cả nhóm | Claude | "Mốc nào là product decision, mốc nào chỉ là changelog?" | Đề xuất phân loại | Nhóm **quyết định cuối cùng, không theo AI hoàn toàn**. AI đề xuất giữ bản nâng Gemini Pro 12/2023; nhóm loại vì trải nghiệm và định vị không đổi. Tổng cộng loại 6 candidate | `decision-log.md` D03–D05 |
| AI08 | Đặt tên nguyên lý | Cả nhóm | Claude + Gemini | "Quyết định này tối ưu điều gì, theo nguyên lý nào?" | Draft tên nguyên lý + causal chain | **Đây là chỗ nhóm sửa nhiều nhất.** Bản đầu toàn nhãn chung chung ("cải thiện UX", "để tăng trưởng"). Nhóm yêu cầu mỗi nguyên lý phải là khái niệm có tên và viết được chuỗi nhân quả từ context đến hành vi user | `timeline.md` |
| AI09 | Viết JTBD | **Yên (C)** | Claude | Viết JTBD cho early adopter và current user | Draft JTBD | Yên **viết lại toàn bộ** vì bản draft nhắc tên tính năng ("tôi muốn có Audio Overview"). Áp lại template và bỏ mọi tên feature khỏi câu JTBD | `user-jtbd.md` §3 |
| AI10 | Brainstorm prediction | **Toàn (D)** | Grok + Claude | "6–12 tháng tới sản phẩm sẽ đi hướng nào?" | ~8 candidate prediction | Loại các dự đoán không dẫn ngược được về milestone cụ thể. Grok thiên về dự đoán giật gân (kiểu "Google sẽ mua lại đối thủ"); Claude thiên về dự đoán an toàn. Nhóm chốt 3 cái **có evidence chain đầy đủ** | `predictions.md` |
| AI11 | Phản biện chính prediction của nhóm | Cả nhóm | ChatGPT (đóng vai phản biện) | "Hãy chỉ ra vì sao 3 dự đoán này có thể sai" | Danh sách rủi ro | Từ đây nhóm bổ sung mục **"Điều gì nếu sai sẽ làm prediction gãy"** cho cả 3 — phần này ban đầu không có | `predictions.md` |
| AI12 | Kiểm tra tính nhất quán toàn bộ | Cả nhóm | Claude Code | "Có chỗ nào trong các file mâu thuẫn nhau không?" | Danh sách điểm lệch | Phát hiện memo còn dùng con số user mix đã bị loại ở V7, và một mốc bị đánh số khác nhau giữa 2 file. Nhóm sửa lại cho khớp | Toàn repo |

---

## 2. Ba lần AI sai và nhóm phải sửa

### Lần 1 — AI coi mọi cập nhật đều là "quyết định sản phẩm"

**Vấn đề:** Khi được hỏi "các mốc lớn là gì", cả Gemini lẫn ChatGPT đều trả về danh sách kiểu changelog: nâng model, thêm ngôn ngữ, thêm định dạng export. Nếu nhóm nhận nguyên, timeline sẽ có 16 dòng và **vi phạm đúng điều lab yêu cầu tránh**.

**Vì sao AI sai:** model tối ưu cho "liệt kê đầy đủ", trong khi bài này cần "chọn lọc có tiêu chí". Đầy đủ và đúng là hai việc khác nhau.

**Nhóm sửa:** Áp một câu hỏi lọc cho từng candidate — *"Nếu bỏ mốc này đi, câu chuyện sản phẩm có đứt không?"* Bản nâng Gemini Pro 12/2023 trượt bài kiểm tra này: bỏ đi thì mạch chuyện vẫn liền, vì trải nghiệm không đổi. Loại 6 candidate theo cách này.

### Lần 2 — AI đặt tên nguyên lý nghe hay nhưng rỗng

**Vấn đề:** Bản draft đầu gắn cho mốc Audio Overview nhãn *"cải thiện trải nghiệm người dùng"*. Nghe hợp lý, nhưng không giải thích được gì — mốc nào cũng có thể dán nhãn đó.

**Vì sao AI sai:** model sinh ra thứ *nghe giống* một phân tích sản phẩm, vì nó đã đọc hàng triệu bài viết dùng đúng những cụm từ đó. Sự trôi chảy không đồng nghĩa với nội dung.

**Nhóm sửa:** Đặt lại thành `Format Arbitrage` và buộc phải viết được chuỗi nhân quả: *tóm tắt text đã commodity → khác biệt phải đến từ trục khác → đổi định dạng đầu ra sang audio hội thoại → mở khung giờ tiêu thụ mới → viral loop*. Chỉ khi viết được chuỗi này thì tên nguyên lý mới có giá trị. Áp lại cho cả 8 mốc.

### Lần 3 — AI đưa con số cụ thể không có nguồn

**Vấn đề:** Một tỷ lệ user mix (≈35% researcher / 27% marketing–product / 22% educator–student) xuất hiện trong bản tổng hợp, trông rất thuyết phục và rất tiện để đưa vào memo.

**Vì sao nguy hiểm:** con số cụ thể tạo cảm giác đáng tin hơn hẳn mức nó xứng đáng. Đây là dạng lỗi khó phát hiện nhất vì nó không "nghe sai".

**Nhóm sửa:** Toàn dùng Perplexity truy ngược, không tìm được báo cáo gốc nào. Nhóm **bỏ hẳn con số**, thay bằng mô tả định tính ba nhóm user. Từ đó nhóm đặt thêm một quy tắc: *mọi con số vào memo đều phải chỉ được ra báo cáo gốc, không chấp nhận "theo tổng hợp"*.

---

## 3. Nhóm dùng AI để phản biện chính mình

Ngoài việc dùng AI để tạo nội dung, nhóm dùng nó theo hai chiều ngược lại — và đây là phần mang lại giá trị lớn nhất:

**(a) Cho model đóng vai người chấm khó tính.** Nhóm đưa bản draft prediction cho ChatGPT với yêu cầu "chỉ ra vì sao ba dự đoán này có thể sai". Kết quả sinh ra toàn bộ mục *"Điều gì nếu sai sẽ làm prediction gãy"* — phần mà bản đầu của nhóm không có, và cũng là phần rubric yêu cầu.

**(b) Để hai model bất đồng nhau.** Khi Hoàng (Gemini) và Huy (ChatGPT) dựng hai timeline độc lập rồi ghép lại, chỗ hai bên lệch nhau chính là chỗ cần kiểm tra. Cách này tìm ra sai lệch ngày rebrand mà một model đơn lẻ sẽ không bao giờ tự báo.

---

## 4. AI usage principles của nhóm

1. AI có thể: tìm pattern, tóm tắt, brainstorm, critique, format.
2. **AI không phải source gốc.**
3. Claim quan trọng phải quay về nguồn kiểm chứng được.
4. Nếu AI đưa thông tin không xác minh được: **loại bỏ**, không giữ kèm chú thích.
5. Mọi con số phải chỉ được ra báo cáo gốc.
6. Một claim quan trọng phải được **một người khác, dùng model khác** kiểm chứng lại.
7. Nhóm chịu trách nhiệm cuối cùng cho milestone, nguyên lý và prediction.

---

## 5. Reflection

**AI làm thay nhóm nhiều nhất ở đâu?**
Ở khâu **gom và chuẩn hoá dữ liệu thô** — đọc 14 bài blog, 30+ dòng version history, hàng chục bài viết người dùng rồi xếp thành bảng theo thời gian. Đây là việc tốn thời gian nhưng ít đòi hỏi phán đoán. Nếu làm tay, nhóm sẽ tiêu gần hết thời gian ở đây và không còn sức cho phần phân tích — mà phần phân tích mới là phần được chấm.

**Phần nào nhóm phải phản biện/sửa AI nhiều nhất?**
Hai chỗ, và cả hai đều nằm ở **phán đoán chứ không phải thông tin**:
- *Phân biệt "cập nhật" với "quyết định sản phẩm".* AI liệt kê giỏi nhưng không tự biết đâu là ranh giới quan trọng — vì ranh giới đó do khung phân tích của bài này quy định, không nằm trong dữ liệu.
- *Đặt tên nguyên lý.* AI dễ sinh ra ngôn ngữ product nghe rất chuẩn nhưng rỗng nghĩa. Nhóm phải liên tục hỏi lại "câu này giải thích được điều gì mà câu khác không giải thích được?".

**Một ví dụ output AI sai/hời hợt và cách nhóm sửa:**
Xem **Lần 2** ở mục 2 — nhãn *"cải thiện trải nghiệm người dùng"* cho mốc Audio Overview. Đây là ví dụ điển hình nhất vì nó không sai về mặt sự thật, chỉ vô dụng về mặt phân tích. Bài học lớn nhất nhóm rút ra sau bài này: **rủi ro của AI không nằm ở chỗ nó nói sai, mà ở chỗ nó nói đúng nhưng nhạt** — và loại lỗi đó chỉ có người đọc kỹ mới bắt được, vì nó không kích hoạt bất kỳ cảnh báo nào.

## Quality gate CP4

- [x] AI log có ≥3 hoạt động → **12 hoạt động** + 3 ca lỗi được phân tích.
- [x] Mỗi output AI đều có cách kiểm chứng/phản biện cụ thể.
- [x] Có khai báo model khác nhau theo từng thành viên và lý do chọn.
- [x] Có ví dụ dùng AI để **bác bỏ** claim, không chỉ để tạo claim.
- [x] Source links được giữ nguyên khi ghép memo.