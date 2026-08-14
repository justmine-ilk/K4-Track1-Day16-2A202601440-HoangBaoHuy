# AI Product Teardown Lab

Repo dùng chung cho nhóm 4 thành viên thực hiện bài **Track 1 -- AI
Product: Teardown sản phẩm AI**.

## Mục tiêu bài lab

Phân tích một sản phẩm AI như một **chuỗi quyết định sản phẩm**, thay vì
chỉ liệt kê feature/changelog.

Kết quả cuối cần trả lời được:

1.  Sản phẩm đã thay đổi như thế nào qua 6--8 cột mốc lớn?
2.  Mỗi cột mốc phản ánh nguyên lý/quyết định sản phẩm nào?
3.  Early adopters là ai, user hiện tại là ai, JTBD thay đổi ra sao?
4.  Switching cost nào đang giữ user?
5.  Từ dữ liệu lịch sử, có thể đưa ra 3 dự đoán có căn cứ nào cho 6--12
    tháng tới?
6.  AI đã được dùng ở đâu trong quá trình làm bài và nhóm đã kiểm chứng
    như thế nào?

## Deliverables

-   `memo.md` --- file nộp chính theo cấu trúc lab.
-   `slides.pdf` --- slide thuyết trình.
-   `docs/sources.md` --- source registry, dùng để kiểm chứng từng
    claim.
-   `docs/research-notes.md` --- ghi chú nghiên cứu thô.
-   `docs/team-work.md` --- phân công và tiến độ.
-   `docs/decision-log.md` --- log các quyết định quan trọng của nhóm.
-   `docs/ai-log.md` --- khai báo việc sử dụng AI.

## Workflow

`Chọn sản phẩm → Khai phá nguồn → Timeline 6–8 mốc → Revert nguyên lý → Tệp user & JTBD → Switching cost → 3 dự đoán → AI log → Memo → Slides`

## Definition of Done

-   [ ] Sản phẩm thỏa 3 tiêu chí: AI có vai trò đủ lớn; có dữ liệu công
    khai cho ít nhất 6 mốc; use case/JTBD đủ rõ.
-   [ ] Có ít nhất 3 nguồn đủ tốt để dựng timeline.
-   [ ] Timeline chỉ có 6--8 **cột mốc quyết định sản phẩm lớn**, không
    phải changelog dài.
-   [ ] Mỗi mốc có thời điểm, cập nhật, context, nguyên lý và link nguồn
    gốc.
-   [ ] Mỗi nguyên lý là một khái niệm có tên, không phải nhãn chung
    chung như "để tăng trưởng".
-   [ ] Early adopters và current users đủ cụ thể.
-   [ ] JTBD viết theo "việc user cần hoàn thành", không viết theo
    feature.
-   [ ] Switching cost được map theo 4 forces.
-   [ ] 3 dự đoán đều có evidence quay về timeline/user analysis.
-   [ ] AI log ghi rõ AI làm gì và nhóm kiểm chứng/phản biện thế nào.
-   [ ] `memo.md` và `slides.pdf` hoàn chỉnh trước khi nộp.

## Cấu trúc repo đề xuất

``` text
.
├── README.md
├── PLAN.md
├── memo.md
├── docs/
│   ├── product-selection.md
│   ├── sources.md
│   ├── research-notes.md
│   ├── timeline.md
│   ├── user-jtbd.md
│   ├── predictions.md
│   ├── ai-log.md
│   ├── team-work.md
│   └── decision-log.md
└── templates/
    └── source-evidence-card.md
```

## Quy tắc làm việc nhóm

1.  Mỗi claim quan trọng phải có source hoặc được đánh dấu rõ là **nhận
    định của nhóm**.
2.  Không copy output AI trực tiếp vào memo mà chưa kiểm chứng.
3.  Mỗi thành viên có thể research độc lập, nhưng việc **chốt sản phẩm,
    chốt milestone và chốt prediction** phải do cả nhóm thống nhất.
4.  Ưu tiên nguồn gốc: official changelog/blog/docs → Product
    Hunt/archive → founder interview/tweet/podcast → review/community.
5.  Mỗi milestone phải trả lời được câu hỏi: **"Quyết định sản phẩm nào
    đã xảy ra ở đây?"**
