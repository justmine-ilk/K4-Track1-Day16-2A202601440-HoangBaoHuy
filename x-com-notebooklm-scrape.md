# MEMO TEARDOWN SẢN PHẨM AI: GEMINI NOTEBOOK (NOTEBOOKLM)

> **Sản phẩm teardown:** **Gemini Notebook** (Tiền thân: NotebookLM / Project Tailwind)  
> **Nguồn nghiên cứu tôi phụ trách:** **X.com public posts** về NotebookLM, ưu tiên post từ Google, Google Labs, người trong team NotebookLM và một số user voice cộng đồng.  
> **Nguyên tắc xử lý nguồn:** Post trên X.com được dùng làm nguồn phát hiện tín hiệu, sau đó các claim quan trọng được đối chiếu với Google Blog, Workspace Updates hoặc Help Center để tránh dùng nhầm thông tin chưa kiểm chứng.

---

## §1 · Timeline từ dữ liệu X.com & Revert Nguyên Lý

Dưới đây là 8 cột mốc tôi rút ra từ quá trình cào dữ liệu X.com về **NotebookLM / Gemini Notebook**. Các mốc được chọn không chỉ vì có bài đăng công khai, mà vì chúng phản ánh những quyết định sản phẩm lớn: mở rộng phân phối, mở rộng loại source, chuyển đổi format học tập, đưa sản phẩm lên mobile, rồi tích hợp sâu hơn vào hệ sinh thái Gemini.

---

### Mốc 1: 07/2023 · NotebookLM ra đời từ Project Tailwind

* **Thời điểm:** 12/07/2023
* **Cập nhật:** Google bắt đầu roll out Project Tailwind với tên mới là **NotebookLM**, một AI-first notebook cho phép người dùng upload source riêng và hỏi đáp trên chính nguồn đó.
* **Bối cảnh (Context):** Sau làn sóng ChatGPT, vấn đề lớn của AI là hallucination và câu trả lời chung chung. Người dùng cần một AI không "biết tất cả" một cách mơ hồ, mà hiểu đúng bộ tài liệu họ đưa vào.
* **Revert về Nguyên lý:** **`Source-Grounded AI vs. Generic AI`**  
  * *Bản chất:* NotebookLM giới hạn AI trong nguồn người dùng cung cấp để đổi lấy độ tin cậy, citation và khả năng fact-check. Đây là quyết định sản phẩm nền tảng: xây AI như một research assistant có căn cứ, không phải chatbot tổng quát.
* **Nguồn kiểm chứng:** [Google Blog - NotebookLM experimental AI-first notebook](https://blog.google/innovation-and-ai/technology/ai/notebooklm-google-ai/)

---

### Mốc 2: 06/2024 · Mở rộng toàn cầu, Gemini 1.5 Pro và nhiều loại source hơn

* **Thời điểm:** 06/06/2024
* **Cập nhật:** Google Labs đăng trên X rằng NotebookLM đã có mặt ở hơn 200 quốc gia/vùng lãnh thổ, chạy Gemini 1.5 Pro, hỗ trợ Google Slides, web URLs, inline citations, hiểu hình ảnh/chart/diagram và có Notebook Guide.
* **Bối cảnh (Context):** NotebookLM không thể chỉ là một thử nghiệm giới hạn nếu muốn trở thành workflow học tập/nghiên cứu thật. Tri thức của người dùng cũng không chỉ nằm trong PDF/Docs, mà nằm ở slide, website, hình ảnh và biểu đồ.
* **Revert về Nguyên lý:** **`Wedge → Expansion & Format Agnosticism`**  
  * *Bản chất:* Sản phẩm bắt đầu từ một wedge hẹp là "chat với tài liệu", sau đó mở rộng sang nhiều thị trường và nhiều định dạng source. Giá trị không nằm ở một loại file cụ thể, mà ở khả năng gom tri thức rải rác thành một không gian hiểu chung.
* **Nguồn kiểm chứng:** [Google Labs on X](https://x.com/GoogleLabs/status/1798723889830429181), [Google Blog - NotebookLM goes global](https://blog.google/technology/ai/notebooklm-goes-global-support-for-websites-slides-fact-check/)

---

### Mốc 3: 09/2024 · Audio Overview biến tài liệu thành podcast AI

* **Thời điểm:** 11/09/2024
* **Cập nhật:** NotebookLM ra mắt **Audio Overview**, cho phép biến source đã upload thành một cuộc hội thoại/podcast giữa hai AI hosts. Trên X, người trong team NotebookLM như Steven Johnson cũng chia sẻ việc rollout tính năng này.
* **Bối cảnh (Context):** Người dùng bị quá tải đọc. Tóm tắt văn bản giúp tiết kiệm thời gian nhưng vẫn yêu cầu nhìn màn hình và đọc tiếp. Audio Overview mở ra cách tiêu thụ tài liệu khi đi lại, tập thể dục hoặc làm việc khác.
* **Revert về Nguyên lý:** **`Format Arbitrage & Text-to-Audio Learning`**  
  * *Bản chất:* NotebookLM không chỉ trả lời câu hỏi mà chuyển đổi tri thức sang format có khả năng tiêu thụ tốt hơn. Đây là bước nhảy từ "AI hỗ trợ đọc" sang "AI tái đóng gói tài liệu thành trải nghiệm học".
* **Nguồn kiểm chứng:** [Google Blog - Audio Overviews](https://blog.google/innovation-and-ai/products/notebooklm-audio-overviews/), [Steven Johnson on X](https://x.com/stevenbjohnson), [Labs at Google on X](https://x.com/labsdotgoogle)

---

### Mốc 4: 04–05/2025 · Đa ngôn ngữ và mobile app cho nhu cầu học mọi lúc

* **Thời điểm:** 29/04/2025 – 19/05/2025
* **Cập nhật:** Sundar Pichai đăng trên X về việc dùng notebooklm.google và đổi output language trong settings. Sau đó Google ra mắt app NotebookLM trên iOS và Android, tập trung vào nghe Audio Overviews khi di chuyển, hỏi đáp với source và chia sẻ nội dung vào NotebookLM từ mobile.
* **Bối cảnh (Context):** Sau khi Audio Overview thành công, hành vi sử dụng tự nhiên không còn chỉ nằm trên desktop. Người dùng muốn nghe, lưu, chia sẻ và hỏi tiếp ngay trên điện thoại.
* **Revert về Nguyên lý:** **`Research Anywhere & Mobile Context Capture`**  
  * *Bản chất:* Mobile không chỉ là bản thu nhỏ của web, mà là điểm chạm mới cho việc capture source và tiêu thụ output. NotebookLM dịch chuyển từ "research desk tool" sang learning companion có thể dùng trong ngữ cảnh đời sống.
* **Nguồn kiểm chứng:** [Sundar Pichai on X](https://x.com/sundarpichai/status/1917264206052659511), [Google Blog - NotebookLM mobile app](https://blog.google/innovation-and-ai/products/notebooklm-app/)

---

### Mốc 5: 07/2025 · Video Overviews và nâng cấp Studio panel

* **Thời điểm:** 29/07/2025 – 30/07/2025
* **Cập nhật:** Google đăng trên X về **Video Overviews** trong NotebookLM, mô tả đây là lựa chọn visual thay cho Audio Overviews, tạo slide summaries có hình ảnh, diagram, quote và số liệu từ source. Workspace Updates xác nhận rollout Video Overviews và nâng cấp Studio panel.
* **Bối cảnh (Context):** Audio phù hợp cho nghe, nhưng nhiều loại tài liệu cần hình ảnh, biểu đồ, quote và dữ liệu để hiểu sâu hơn. Người dùng cũng cần artifact có thể chia sẻ hoặc trình bày lại, không chỉ nghe cá nhân.
* **Revert về Nguyên lý:** **`Multimodal Knowledge Transformation`**  
  * *Bản chất:* Cùng một knowledge base có thể được chuyển thành nhiều artifact: chat, audio, video, briefing, note. NotebookLM tiến từ công cụ hỏi đáp thành một "studio" biến tài liệu thành output học tập/trình bày.
* **Nguồn kiểm chứng:** [Google on X - Video Overviews](https://x.com/Google/status/1950227556550017430), [Workspace Updates - Video Overviews](https://workspaceupdates.googleblog.com/2025/07/video-overviews-studio-panel-updates-notebooklm.html)

---

### Mốc 6: 08–10/2025 · Mở rộng ngôn ngữ, cá nhân hóa Audio/Video và nâng chất lượng output

* **Thời điểm:** 25/08/2025 – 13/10/2025
* **Cập nhật:** Google công bố Video Overviews hỗ trợ hơn 80 ngôn ngữ và nâng cấp Audio Overviews ở các ngôn ngữ ngoài tiếng Anh. Sau đó Video Overviews được nâng cấp bằng Nano Banana, thêm các style thị giác và hai format **Explainer / Brief**.
* **Bối cảnh (Context):** Khi AI artifact đã chứng minh được giá trị, vấn đề tiếp theo là khả năng điều chỉnh theo ngôn ngữ, mục tiêu học và thời lượng. Một output mặc định không đủ cho mọi audience.
* **Revert về Nguyên lý:** **`User-Steered Generation over One-Click Magic`**  
  * *Bản chất:* Giá trị chuyển từ "AI tự tạo một output hay" sang "người dùng điều khiển cách AI chuyển hóa tri thức". Tùy biến format, style và độ dài giúp NotebookLM phù hợp hơn với nhiều mục tiêu: học nhanh, học sâu, trình bày, hoặc chia sẻ.
* **Nguồn kiểm chứng:** [Google Blog - Audio/Video Overviews in 80 languages](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebook-lm-audio-video-overviews-more-languages-longer-content/), [Google Blog - Video Overviews with Nano Banana](https://blog.google/innovation-and-ai/models-and-research/google-labs/video-overviews-nano-banana/), [NotebookLM on X](https://x.com/NotebookLM/status/1962949985546187120)

---

### Mốc 7: 2026 · NotebookLM kết nối sâu hơn với Gemini Apps

* **Thời điểm:** 2026
* **Cập nhật:** Help Center ghi nhận notebooks của NotebookLM xuất hiện trong Gemini Apps. Người dùng có thể chat với notebook qua Gemini, nhưng có điểm khác biệt quan trọng: NotebookLM trả lời dựa riêng trên notebook sources, còn Gemini có thể dùng thêm web search và công cụ khác.
* **Bối cảnh (Context):** Google cần đưa personal knowledge base của người dùng vào hệ sinh thái Gemini rộng hơn. Tuy nhiên, nếu hòa NotebookLM vào Gemini mà mất tính source-grounded, sản phẩm sẽ mất điểm khác biệt cốt lõi.
* **Revert về Nguyên lý:** **`Ecosystem Bundling without Losing Core Trust`**  
  * *Bản chất:* Tích hợp hệ sinh thái giúp tăng distribution và workflow lock-in, nhưng sản phẩm vẫn phải giữ lời hứa ban đầu: câu trả lời trong NotebookLM cần bám vào source. Đây là cách Google vừa tận dụng Gemini ecosystem vừa giữ moat về trust/provenance.
* **Nguồn kiểm chứng:** [NotebookLM Help - Notebooks in Gemini Apps](https://support.google.com/notebooklm/answer/17003757?hl=en)

---

### Mốc 8: 07/2026 · NotebookLM đổi tên thành Gemini Notebook

* **Thời điểm:** 16/07/2026
* **Cập nhật:** Google Workspace Updates thông báo **NotebookLM is now Gemini Notebook**. Tên mới phản ánh việc sản phẩm sẽ phát triển sâu hơn trong hệ sinh thái Google/Gemini, trong khi vẫn là một standalone research tool.
* **Bối cảnh (Context):** NotebookLM không còn chỉ là một sản phẩm thử nghiệm của Google Labs. Sau nhiều vòng mở rộng source, artifact, mobile và Gemini integration, sản phẩm được định vị lại như một phần chính thức của bộ công cụ Gemini.
* **Revert về Nguyên lý:** **`Ecosystem Consolidation & Platformization`**  
  * *Bản chất:* Sức mạnh cạnh tranh không chỉ nằm ở từng feature riêng lẻ, mà ở vị trí của sản phẩm trong hệ sinh thái Google. Rebrand giúp NotebookLM/Gemini Notebook hưởng distribution, niềm tin và dữ liệu workflow từ Workspace/Gemini.
* **Nguồn kiểm chứng:** [Workspace Updates - NotebookLM is now Gemini Notebook](https://workspaceupdates.googleblog.com/2026/07/notebooklm-now-gemini-notebook.html)

---

## §2 · Nguồn X.com tôi đã lọc

| ID | Nguồn X | Tác giả | Ngày | Dùng cho | Độ tin cậy |
|---|---|---|---|---|---|
| X01 | https://x.com/Google/status/1737972667469254950 | Google | 2023-12-21 | Context Google Labs / AI experiments | Medium |
| X02 | https://x.com/GoogleLabs/status/1798723889830429181 | Google Labs | 2024-06-06 | Mốc global rollout + Gemini 1.5 Pro + source expansion | High |
| X03 | https://x.com/stevenbjohnson | Steven Johnson | 2024-09-11 | Mốc Audio Overview từ người trong team | Medium/High |
| X04 | https://x.com/labsdotgoogle | Labs at Google | 2024-09-11 | Bổ sung evidence Audio Overview | Medium |
| X05 | https://x.com/sundarpichai/status/1917264206052659511 | Sundar Pichai | 2025-04-29 | Context output language / global usage | Medium |
| X06 | https://x.com/Google/status/1950227556550017430 | Google | 2025-07-29 | Mốc Video Overviews | High |
| X07 | https://x.com/NotebookLM/status/1962949985546187120 | NotebookLM | 2025-09-02 | Context tùy biến Audio Overview | Medium |
| X08 | https://x.com/i/trending/2029254970680459771 | X Trending/Grok summary | 2026-03-05 | Chỉ dùng làm tín hiệu xu hướng, không dùng làm fact chính | Low |
| X09 | https://x.com/johnlindquist/status/1992361499151753254 | John Lindquist | 2025-11-22 | User voice: creator dùng NotebookLM tạo slideshow từ video dài | Medium |
| X10 | https://x.com/Iykconic/status/2039251870342848588 | Nkwocha | 2026-04-01 | User voice: NotebookLM như personal research assistant/audio podcast | Low/Medium |

---

## §3 · User voice & JTBD rút ra từ X.com

| Nhóm user | Evidence | JTBD | Cách cũ trước đó |
|---|---|---|---|
| Sinh viên / người học | X10, Audio Overview blog | Khi có tài liệu dài, tôi muốn biến tài liệu thành phần giải thích dễ nghe/dễ hiểu, để nắm ý chính mà không phải đọc toàn bộ. | Đọc thủ công, highlight, hỏi chatbot chung chung. |
| Researcher / knowledge worker | X02, Google Blog | Khi làm việc với nhiều nguồn, tôi muốn hỏi đáp và tổng hợp trên bộ source riêng có citation, để giảm công fact-check. | Google Docs + Search + chat AI ngoài source. |
| Creator / educator | X09, X06 | Khi có video/tài liệu dài, tôi muốn chuyển nó thành slide/audio/video overview, để dạy lại hoặc chia sẻ nhanh hơn. | Cắt video, ghi chú, soạn slide và script thủ công. |
| Business / enterprise team | Gemini Apps Help, Workspace Updates | Khi tri thức nằm rải rác trong Drive/Docs, tôi muốn có một knowledge base có grounding trong hệ sinh thái Google, để cả team truy vấn và tạo artifact đáng tin hơn. | Gửi file qua lại, hỏi người nội bộ, hoặc build RAG custom tốn công. |

---

## §4 · AI Log cho phần nguồn X.com

| Việc | AI làm hay tôi làm? | Tôi kiểm chứng/phản biện lại thế nào? |
|---|---|---|
| Tìm query X.com và gom candidate post | AI hỗ trợ tìm query và lập bảng nguồn ban đầu | Tôi lọc lại nguồn theo độ tin cậy: official/team/community/trending. |
| Chọn mốc timeline từ dữ liệu X | AI gợi ý draft milestone | Tôi giữ các mốc có ý nghĩa quyết định sản phẩm, loại những post chỉ là user reaction hoặc trend chưa kiểm chứng. |
| Đối chiếu claim từ X | Tôi kiểm chứng bằng Google Blog, Workspace Updates, Help Center | Claim quan trọng chỉ được giữ khi có nguồn chính thức khớp nội dung. |
| Viết phần memo theo form nhóm | AI hỗ trợ format lại | Tôi chỉnh lại theo cấu trúc: Thời điểm, Cập nhật, Context, Revert nguyên lý, Nguồn kiểm chứng. |

