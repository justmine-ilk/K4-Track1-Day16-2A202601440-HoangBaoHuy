# Lab Execution Plan

## 1. Thông tin nhóm

| Trường | Nội dung |
|---|---|
| Sản phẩm phân tích | **Gemini Notebook** (NotebookLM / Project Tailwind) |
| Thành viên A | **Nguyễn Phi Hoàng** — 2A202601818 — Official changelog / Google Blog |
| Thành viên B | **Hoàng Bảo Huy** — 2A202601440 — App Store version history |
| Thành viên C | **Nguyễn Hải Yên** — 2A202601604 — Community / user voice |
| Thành viên D | **Nguyễn Huy Toàn** — 2A202601716 — X.com / signals cho prediction |
| Repo | K4-Track01-Day16-2A202601604-NguyenHaiYen |
| Deadline | 23h59 14/08 |

## 2. Outcome cần đạt

-   Một memo 3--5 trang có 4 phần: Timeline; User & JTBD; 3 Predictions;
    AI Log.
-   Một slide deck phục vụ thuyết trình.
-   Evidence trail rõ ràng để mọi claim quan trọng có thể kiểm chứng.

## 3. Kế hoạch theo phase

| Phase | Output | Owner | Reviewer | Status |
|---|---|---|---|---|
| Step 0 — Chọn sản phẩm | `product-selection.md`, `sources.md`, 4 file step0-* | Cả nhóm | Cả nhóm | 🟩 |
| Step 1 — Timeline | `timeline.md` 8 mốc | Cả nhóm | Cả nhóm | 🟩 |
| Step 1 — Revert nguyên lý | Nguyên lý cho từng mốc | Cả nhóm | Cả nhóm | 🟩 |
| Step 2 — User/JTBD | `user-jtbd.md` | Cả nhóm | Cả nhóm | 🟩 |
| Step 3 — Predictions | `predictions.md` | Cả nhóm | Cả nhóm | 🟩 |
| Step 4 — AI Log | `ai-log.md` | Mỗi người tự khai | Cả nhóm | 🟩 12 hoạt động, 4 model, 3 ca lỗi |
| Verify | V1–V7 trong `sources.md` | A + C + D | Cả nhóm | 🟩 |
| Synthesis | `memo.md` | Cả nhóm | Cả nhóm | 🟩 |
| Presentation | `slides.html` → `slides.pdf` | Cả nhóm | Cả nhóm | 🟩 |

Status: `⬜ TODO` · `🟨 DOING` · `🟩 DONE` · `🟥 BLOCKED`

## 3b. Việc còn lại trước khi nộp

1. Mở `slides.html` bằng trình duyệt → Ctrl+P → chọn Landscape, bật Background graphics → Save as PDF để có `slides.pdf`.

## 4. Timebox gợi ý theo lab

  Thời gian    Công việc
  ------------ ----------------------------------
  0:00--0:10   Chọn sản phẩm + khai phá nguồn
  0:10--0:40   Dựng timeline + revert nguyên lý
  0:40--0:55   Tệp user + JTBD + switching cost
  0:55--1:15   3 dự đoán có evidence
  1:15--1:30   AI log + ghép memo
  1:30--2:00   Slides + review + nộp

## 5. Parallel research cho team 4 người

| Thành viên | Nguồn chính | Nhiệm vụ | Model dùng |
|---|---|---|---|
| **A — Nguyễn Phi Hoàng** | Google Blog, Workspace Updates, Help Center | Tìm product milestones và ngày (S01–S14) | Gemini + NotebookLM |
| **B — Hoàng Bảo Huy** | App Store version history | Tìm nhịp release mobile, launch, strategic shifts (S15) | ChatGPT |
| **C — Nguyễn Hải Yên** | Community, review, blog người dùng lâu năm | Tìm early adopters, pain points, switching behavior (S25–S29) | Claude |
| **D — Nguyễn Huy Toàn** | X.com, founder/team post, signals | Tìm current direction và signals cho prediction (S16–S22) | Grok + Perplexity |

Sau research độc lập, cả nhóm cùng chốt milestone và prediction.

**Quy tắc cross-check:** một claim chỉ vào memo khi có **người khác dùng model khác** kiểm chứng lại, hoặc truy được về nguồn official bậc 1–3. Chính chỗ hai model bất đồng là nơi nhóm tìm ra sai lệch ngày rebrand (V1 trong `sources.md`).

## 6. Quality gates

### CP0 --- Product selection

-   [ ] AI là phần quan trọng của trải nghiệm.
-   [ ] Có khả năng dựng ≥6 milestone.
-   [ ] Có use case và JTBD rõ.
-   [ ] Có ≥3 nguồn timeline đáng tin cậy.

### CP1 --- Timeline

-   [ ] Chỉ 6--8 milestone.
-   [ ] Mỗi milestone có source.
-   [ ] Mỗi milestone là một product decision.
-   [ ] Mỗi nguyên lý có tên và giải thích causal logic.

### CP2 --- User & JTBD

-   [ ] Early adopter đủ cụ thể để hình dung một người thật.
-   [ ] Current user được phân biệt với early adopter.
-   [ ] Segment shift nối với ít nhất một milestone.
-   [ ] JTBD không viết theo tính năng.
-   [ ] Switching cost map đủ 4 forces.

### CP3 --- Predictions

-   [ ] Có đúng 3 prediction.
-   [ ] Mỗi prediction cụ thể và falsifiable.
-   [ ] Mỗi prediction dẫn về evidence ở Step 1/2.
-   [ ] Ghi assumption/risk có thể khiến prediction sai.

### CP4 --- Memo & AI Log

-   [ ] Memo đủ 4 phần.
-   [ ] AI log có ≥3 hoạt động.
-   [ ] Mỗi output AI đều có cách kiểm chứng/phản biện.
-   [ ] Source links không bị mất khi ghép memo.

## 7. Risks

  --------------------------------------------------------------------------------
  Risk                    Dấu hiệu                Mitigation
  ----------------------- ----------------------- --------------------------------
  Sản phẩm thiếu dữ liệu  Không tìm đủ 6 mốc      Đổi sản phẩm ngay ở Step 0
  lịch sử                                         

  Timeline thành          \>10--15 hàng           Chỉ giữ
  changelog                                       decision/pivot/segment/pricing
                                                  lớn

  Nguyên lý quá chung     "để tăng trưởng"        Map vào framework/khái niệm có
                                                  tên

  JTBD thành feature      "user cần AI chatbot"   Viết lại thành công việc user
                                                  cần hoàn thành

  Prediction cảm tính     Không dẫn được evidence Bắt buộc mỗi prediction cite
                                                  milestone/user shift

  AI hallucination        Không tìm thấy source   Loại claim hoặc ghi rõ chưa xác
                          gốc                     minh
  --------------------------------------------------------------------------------
