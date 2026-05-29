# 03 — Individual Reflection

## 1. Tôi đã tham gia vào phần nào?

| Hoạt động | Tôi đã làm gì? | Kết quả |
|---|---|---|
| Scan vấn đề | Tôi phân tích workflow của gia sư khi nhận file PDF/Word và phải xử lý đề thủ công | Tìm ra vấn đề chính là việc tách câu hỏi và phân loại kiến thức mất nhiều thời gian |
| Chọn problem | Tôi chọn bài toán tách từng câu hỏi từ PDF/Word và phân loại theo danh mục kiến thức | Problem có actor rõ, workflow rõ và bottleneck có thể đo được |
| Viết Problem Card | Tôi mô tả actor, current workflow, bottleneck, impact, success metric và AI hypothesis | Problem cụ thể hơn, không còn chung chung là “AI hỗ trợ gia sư” |
| Vẽ workflow | Tôi mô tả current state 7 bước và future state 5 bước | Thấy rõ bước nào nên dùng rule/script, bước nào dùng AI và bước nào cần gia sư kiểm tra |
| Research | Tôi tìm hiểu các hướng có sẵn như OCR, Document AI, question bank, category/tag | Nhận ra giải pháp không cần build từ đầu, mà có thể kết hợp các hướng đã có |
| Chọn hướng giải pháp | Tôi chọn hướng Workflow thay vì Agent | Vì quy trình khá tuyến tính và vẫn cần gia sư review trước khi lưu chính thức |

---

## 2. Tôi dùng AI như thế nào?

| Phase | Tôi dùng AI để làm gì? | Tôi chỉnh lại gì? |
|---|---|---|
| Scan vấn đề | Gợi ý các vấn đề có thể xuất hiện trong workflow của gia sư | Thu hẹp scope vào tách câu hỏi từ PDF/Word và phân loại theo kiến thức |
| Problem Card | Hỗ trợ viết theo format actor, workflow, bottleneck, impact | Bổ sung rõ các nhãn cần phân loại như chương, dạng bài, độ khó |
| Workflow | Tạo current state và future state | Thêm human boundary và fallback khi file scan mờ, công thức lỗi hoặc AI phân loại sai |
| Research | Gợi ý các hướng như OCR, Document AI, question bank, category/tag | Loại bỏ các hướng quá rộng như soạn đề tự động hoặc chatbot chung |
| Reflection | Hỗ trợ hệ thống hóa lại nội dung đã làm | Viết lại theo góc nhìn cá nhân và quyết định của mình |

---

## 3. Điều tôi học được

Qua bài này, tôi học được rằng khi làm sản phẩm AI không nên bắt đầu bằng câu hỏi “dùng AI làm gì?”, mà phải bắt đầu từ workflow thật của người dùng.

Với bài toán gia sư, vấn đề quan trọng không phải là tạo đề ngay, mà là xây được một ngân hàng câu hỏi sạch. Nếu câu hỏi chưa được tách đúng, chưa được chuẩn hóa format và chưa được phân loại theo chương, dạng bài, độ khó thì các bước sau như soạn đề hoặc cá nhân hóa đề đều khó chính xác.

Tôi cũng học được rằng AI nên đóng vai trò hỗ trợ, không thay thế hoàn toàn gia sư. AI có thể tách câu hỏi, chuẩn hóa format và gợi ý nhãn, nhưng gia sư vẫn phải review trước khi lưu chính thức.

---

## 4. Nếu làm lại tôi sẽ làm gì khác?

Nếu làm lại, tôi sẽ thu hẹp scope ngay từ đầu để bài toán dễ validate hơn:

```text
Upload một file PDF/Word đề học tập
→ tách từng câu hỏi
→ AI gợi ý chương/dạng bài/độ khó
→ gia sư review và chỉnh nhãn
→ lưu vào ngân hàng câu hỏi