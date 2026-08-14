# MEMO TEARDOWN SẢN PHẨM AI: GEMINI NOTEBOOK (NOTEBOOKLM)

> **Sản phẩm teardown:** **Gemini Notebook** (Tiền thân: NotebookLM)  
> **Nguồn nghiên cứu chính:** [Apple App Store - Gemini Notebook / NotebookLM Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)  

---

## §1 · Timeline Version History trên App Store & Revert Nguyên Lý

Dưới đây là 8 cột mốc đáng chú ý trong quá trình phát triển **NotebookLM trên mobile** từ khi ứng dụng chính thức xuất hiện trên iPhone/iPad cho đến khi được đổi tên thành **Gemini Notebook**. Các mốc được chọn ưu tiên những thay đổi có ý nghĩa về trải nghiệm sản phẩm, workflow hoặc định vị; các bản chỉ sửa lỗi/hiệu năng không được dùng làm milestone chính.

---

### Mốc 1: 05/2025 · Ra mắt NotebookLM trên iPhone/iPad
* **Thời điểm:** 19/05/2025
* **Cập nhật:** NotebookLM chính thức có ứng dụng mobile. Người dùng có thể hỏi đáp trên nguồn tài liệu, nghe **Audio Overviews**, tải audio để nghe offline, nghe ở chế độ nền, tương tác với AI hosts và chia sẻ website/PDF/YouTube trực tiếp vào NotebookLM từ điện thoại.
* **Bối cảnh (Context):** Trải nghiệm NotebookLM trước đó chủ yếu gắn với desktop/web, trong khi nhu cầu đọc, nghe và thu thập nguồn thường diễn ra khi người dùng đang di chuyển. Mobile mở rộng sản phẩm khỏi “research desk” sang một AI companion luôn sẵn sàng.
* **Revert về Nguyên lý:** **`Research Anywhere & Mobile Context Capture`**  
  * *Bản chất:* Đưa năng lực hiểu tài liệu của NotebookLM tới nơi tri thức thực sự được tiêu thụ và thu thập. Mobile không chỉ là bản thu nhỏ của web mà trở thành điểm vào mới cho việc capture nguồn và tiêu thụ output dạng audio.
* **Nguồn kiểm chứng:** [Google Blog - NotebookLM app](https://blog.google/innovation-and-ai/products/notebooklm-app/)

---

### Mốc 2: 02/2026 · Tùy biến Video Overviews & Chat Suggestions
* **Thời điểm:** 26/02/2026
* **Version:** 1.28.10
* **Cập nhật:** Cho phép tùy biến **Video Overviews** theo loại đầu ra như Explainer/Brief, lựa chọn nguồn, visual style, chủ đề và audience. Đồng thời bổ sung Chat Suggestions và khả năng mở source bằng ứng dụng Google Drive tương ứng.
* **Bối cảnh (Context):** Khi AI bắt đầu tạo ra nhiều loại artifact, một output mặc định cho mọi người dùng trở nên thiếu linh hoạt. Người dùng cần quyền định hướng cách AI giải thích cùng một tập nguồn cho các mục tiêu khác nhau.
* **Revert về Nguyên lý:** **`User-Steered Generation over One-Click Magic`**  
  * *Bản chất:* Giá trị chuyển từ “AI tự tạo thứ gì đó hay” sang “người dùng kiểm soát cách AI chuyển hóa tri thức”. Khả năng steer output giúp AI phù hợp hơn với audience, mục tiêu và ngữ cảnh sử dụng thực tế.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

### Mốc 3: 03/2026 · Chỉnh sửa Slide Deck bằng prompt
* **Thời điểm:** 05/03/2026
* **Version:** 1.29.8
* **Cập nhật:** Bổ sung **prompt-based Slide Deck revisions**, cho phép người dùng yêu cầu AI chỉnh sửa slide deck đã tạo bằng ngôn ngữ tự nhiên.
* **Bối cảnh (Context):** Output sinh tự động thường chỉ là bản nháp đầu tiên. Nếu mỗi thay đổi đòi hỏi tạo lại toàn bộ artifact, workflow bị gián đoạn và người dùng mất quyền kiểm soát.
* **Revert về Nguyên lý:** **`Generation → Iteration` (Human-AI Co-creation)**  
  * *Bản chất:* AI không còn chỉ là “máy tạo đầu ra một lần” mà trở thành cộng sự để iterate artifact. Đây là bước chuyển quan trọng từ automation sang co-creation: người dùng giữ intent, AI thực thi chỉnh sửa.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

### Mốc 4: 03/2026 · Cinematic Video Overviews & AI đa phương thức
* **Thời điểm:** 27/03/2026
* **Version:** 1.32.7
* **Cập nhật:** Giới thiệu **Cinematic Video Overviews**, kết hợp các mô hình AI nâng cao để tạo video dựa trên source trong notebook; đồng thời hỗ trợ LaTeX trong chat.
* **Bối cảnh (Context):** Audio Overview đã chứng minh rằng chuyển đổi định dạng có thể làm nội dung dễ tiêu thụ hơn. Video là bước mở rộng tự nhiên khi người dùng muốn hiểu và trình bày kiến thức bằng cả hình ảnh lẫn âm thanh.
* **Revert về Nguyên lý:** **`Format Arbitrage → Multimodal Knowledge Transformation`**  
  * *Bản chất:* NotebookLM không chỉ trả lời câu hỏi về nguồn mà biến cùng một knowledge base thành nhiều phương tiện truyền đạt khác nhau. Giá trị cốt lõi nằm ở khả năng “dịch” tri thức sang format phù hợp nhất cho từng tình huống.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

### Mốc 5: 05/2026 · Tạo Reports trên mobile & import nguồn từ Google Drive
* **Thời điểm:** 03/05/2026 – 08/05/2026
* **Version:** 1.37.7 – 1.38.7
* **Cập nhật:** Mobile bắt đầu hỗ trợ tạo **Reports** như Study Guide, Briefing Doc, blog post; ngay sau đó bổ sung **Drive Picker** để thêm file Google Drive làm source trực tiếp trên điện thoại.
* **Bối cảnh (Context):** Mobile ban đầu thiên về consumption. Khi người dùng có thể vừa nạp nguồn vừa tạo work-product trên cùng thiết bị, ứng dụng tiến gần hơn tới một workspace hoàn chỉnh thay vì chỉ là companion app.
* **Revert về Nguyên lý:** **`Capture → Synthesize → Produce in One Flow`**  
  * *Bản chất:* Giảm số lần người dùng phải chuyển app hoặc quay lại desktop. Tích hợp nguồn đầu vào và artifact đầu ra trong cùng workflow tạo ra vòng lặp nghiên cứu khép kín trên mobile.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

### Mốc 6: 05/2026 · Chia sẻ notebook & cộng tác
* **Thời điểm:** 22/05/2026
* **Version:** 1.40.7
* **Cập nhật:** Bổ sung **notebook sharing/collaboration** và tăng khả năng tùy biến trước khi generate artifact.
* **Bối cảnh (Context):** Khi notebook chứa nguồn, insight và artifact có giá trị, nhu cầu tự nhiên tiếp theo là chia sẻ knowledge context cho đồng đội thay vì gửi từng file hoặc copy từng câu trả lời.
* **Revert về Nguyên lý:** **`Personal Intelligence → Shared Context Workspace`**  
  * *Bản chất:* Moat của sản phẩm dịch chuyển từ trải nghiệm cá nhân sang context dùng chung. Notebook không còn chỉ là “bộ não thứ hai của tôi” mà có thể trở thành một không gian tri thức để nhiều người cùng tham chiếu và làm việc.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

### Mốc 7: 06–07/2026 · Short Video Overviews & trải nghiệm mobile-native
* **Thời điểm:** 30/06/2026 – 02/07/2026
* **Version:** 1.46.5 – 1.46.7
* **Cập nhật:** Home được tổ chức lại thành My notebooks/Shared; NotebookLM bổ sung **Short Video Overviews** dạng dọc khoảng 60 giây và cải thiện khả năng xem PDF native gồm text + image.
* **Bối cảnh (Context):** Video Overview dạng dài phù hợp cho học sâu nhưng chưa tối ưu cho hành vi sử dụng điện thoại. Short-form vertical video phù hợp hơn với những khoảng thời gian chú ý ngắn và thói quen tiêu thụ nội dung mobile.
* **Revert về Nguyên lý:** **`Desktop Feature Parity → Mobile-Native Consumption`**  
  * *Bản chất:* Thay vì chỉ bê feature từ desktop xuống mobile, sản phẩm bắt đầu thiết kế output theo hành vi riêng của thiết bị. Format ngắn, dọc và dễ lướt làm NotebookLM gần hơn với một learning companion hàng ngày.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

### Mốc 8: 07–08/2026 · Đổi tên thành Gemini Notebook & tăng provenance của artifact
* **Thời điểm:** 25/07/2026 – 08/2026
* **Version:** 1.49.7 – 1.52.7
* **Cập nhật:** App Store ghi nhận **“NotebookLM is now called Gemini Notebook.”** Các bản sau bổ sung khả năng xem nguồn và prompt đã được dùng để tạo artifact, đồng thời hỗ trợ xem/download/share thêm nhiều định dạng như JPG, PNG, MD, TXT, PDF và DOCX.
* **Bối cảnh (Context):** Khi AI tạo ngày càng nhiều artifact và được đưa sâu hơn vào workflow thực tế, hai nhu cầu nổi lên: định vị sản phẩm rõ trong hệ sinh thái Gemini và giúp người dùng truy ngược output về nguồn/prompt để tăng khả năng kiểm chứng.
* **Revert về Nguyên lý:** **`Ecosystem Consolidation & Verifiable AI Outputs`**  
  * *Bản chất:* Sản phẩm tiến từ một công cụ AI độc lập sang một module trong hệ sinh thái Gemini, đồng thời củng cố provenance của output. Khả năng trace source/prompt giúp giảm “black box effect” và làm artifact AI đáng tin cậy hơn trong công việc thật.
* **Nguồn kiểm chứng:** [Apple App Store - Version History](https://apps.apple.com/vn/app/gemini-notebook/id6737527615)

---

