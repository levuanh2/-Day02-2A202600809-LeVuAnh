# 02 — Group Problem Statement

> Bài nộp nhóm. Ba thành viên: 01-1 (gia sư), 01-2 (sinh viên VinUni), 01-3 (sinh viên đi làm thêm).

## Group convergence

Nhóm 3 người, mỗi người share top 3. Tổng cộng 9 candidates.

| Cluster | Candidate examples | Pattern chung |
|---|---|---|
| Xử lý tài liệu thành nội dung có cấu trúc | Tách câu hỏi từ PDF/Word (01-1), Lab requirement checklist (01-2), Ôn thi 1–2 tối (01-3) | Đọc tài liệu thô rồi tự trích xuất, phân loại hoặc tổng hợp thành output dùng được — tốn thời gian và dễ sai |
| Soạn/tạo nội dung học tập | Soạn đề theo năng lực (01-1), Phát hiện câu trùng (01-1), Tự kiểm tra lúc rảnh ngắn (01-3) | Cần lọc và tổ chức kiến thức để tạo bài kiểm hoặc câu hỏi luyện tập mới |
| Tra cứu thông tin rải rác | Tra cứu dịch vụ VinUni (01-2), Deadline hai nguồn (01-3) | Thông tin nằm nhiều nơi, phải gom thủ công để ra quyết định |
| Hỗ trợ kỹ thuật | Debug log lỗi dài (01-2) | Phân tích log để tìm root cause — domain hẹp, context-sensitive |

## Shortlist và score

Nhóm chấm theo thang 1–5 (1 = yếu, 5 = mạnh) dựa trên bằng chứng thu thập được từ interview và trải nghiệm thực tế.

**Tiêu chí chấm:**
- **Actor rõ**: Ai là người chịu đau? Có gặp rộng không hay chỉ 1 người?
- **Workflow rõ**: Quy trình có lặp lại và có đầu cuối không?
- **Pain có evidence**: Đã hỏi được bao nhiêu người xác nhận? Đo được thời gian chưa?
- **Impact đo được**: Tiết kiệm được bao nhiêu thời gian/tháng? Có metric cụ thể không?
- **Làm trong lab**: Có thể demo/pilot trong thời gian lab không?
- **So sánh R/W/A được**: Đã tìm được tool/case study nào để so sánh chưa?
- **Nhóm hiểu domain**: Có thành viên nào thực sự sống trong bài toán này không?

| Candidate | Actor rõ | Workflow rõ | Pain có evidence | Impact đo được | Làm trong lab | So sánh R/W/A được | Nhóm hiểu domain | Tổng |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Tách câu hỏi từ PDF/Word | **5** — Gia sư, giáo viên, người soạn đề: nhóm hỏi được 3 người, 3/3 xác nhận | **5** — 7 bước lặp lại mỗi lần nhận file; bắt đầu và kết thúc rõ ràng | **5** — 3/3 xác nhận mất hơn 1 tiếng/file; 01-1 đo được 90 phút/file 40 câu | **4** — Tiết kiệm ~60 phút/file; 1 gia sư nhận ~5–8 file/tháng → ~5–8 tiếng/tháng | **5** — Dùng 1 file thật của 01-1, 20–40 câu, đo thời gian trước/sau | **4** — ChatGPT/Claude, Adobe AI đều có bước tách text; có 4 nguồn để so sánh | **5** — 01-1 sống trong bài toán này hàng ngày | **33** |
| Lab requirement checklist | **4** — Sinh viên VinUni đang học lab: nhóm hỏi 2 người trong nhóm, 1 người quen; ít nhất 2 người xác nhận | **5** — Checklist có cấu trúc cố định; bắt đầu và kết thúc rõ | **4** — 2/3 xác nhận phải đọc requirement dài và check thủ công; 1 người nói thường xuyên bỏ sót mục | **3** — Chủ yếu là không bỏ sót — khó đo bằng thời gian; ít file/tháng | **4** — Demo được trên 1 lab cụ thể của 01-2 | **3** — Chưa tìm được tool chuyên dụng cho lab requirement checklist; chủ yếu dùng Excel hoặc Google Docs | **4** — 01-2 có trải nghiệm trực tiếp; 01-3 hỗ trợ từ bên ngoài | **30** |
| Soạn đề theo năng lực | **4** — Gia sư muốn soạn đề phù hợp trình độ học sinh: xác nhận 2/3 người phỏng vấn | **4** — Khái niệm rõ nhưng workflow từ gap → ra đề chưa ai mô tả rõ từng bước | **3** — 1/3 xác nhận đau (01-1); 2 người còn lại chưa gặp trực tiếp; chủ yếu là "muốn làm" chưa phải "đau" | **3** — Khó đo: chất lượng đề phụ thuộc nhiều yếu tố; thời gian soạn đề không có baseline đo được | **3** — Cần ngân hàng câu hỏi đã gắn nhãn tốt → phụ thuộc bài toán #1 | **2** — Chưa tìm được tool/case study nào giải đúng bài toán này | **3** — 01-1 hiểu nhu cầu nhưng chưa có workflow rõ; group thiếu expert về assessment design | **25** |

Nhóm chọn: **Tách và phân loại câu hỏi từ PDF/Word vào ngân hàng kiến thức**

Vì sao chọn:

- Actor rõ và phổ biến: gia sư, giáo viên, người soạn đề — không chỉ một người trong nhóm gặp.
- Workflow rõ từ đầu đến cuối: nhận file → tách câu → sửa format → gắn nhãn → lưu vào ngân hàng.
- Bottleneck đo được chính xác: 40–120 phút cho một file đề 40 câu, xảy ra mỗi lần có tài liệu mới.
- AI phù hợp ở đúng bước khó nhất: đọc hiểu từng câu, gợi ý phân loại kiến thức — đây là bước người thật làm chậm và dễ không đồng nhất.
- Bài toán này là nền của toàn bộ workflow soạn đề: nếu ngân hàng câu hỏi chưa sạch, các bước sau như soạn đề hoặc phát hiện trùng đều khó làm tốt.

Vì sao không chọn các bài khác (dựa trên bảng score):

- **Lab requirement checklist** (30 điểm, kém 3 điểm so với bài chọn):
  - Actor hẹp hơn: chỉ liên quan sinh viên đang học lab, không phải nhóm actor rộng như gia sư/giáo viên.
  - Impact khó đo: pain chủ yếu là không bỏ sót, không đo được bằng thời gian; ít file/tháng nên impact thấp.
  - Không scale: không áp dụng được ra ngoài bối cảnh VinUni.

- **Soạn đề theo năng lực** (25 điểm, kém 8 điểm so với bài chọn):
  - Workflow chưa rõ: từ gap → ra đề chưa ai mô tả được từng bước cụ thể.
  - Pain yếu: chỉ 1/3 người xác nhận đau thực sự; 2 người còn lại "muốn làm" chưa phải "đau".
  - Phụ thuộc bài toán #1: cần ngân hàng câu hỏi đã gắn nhãn tốt → phải giải bài tách câu trước.
  - Không có baseline: thời gian soạn đề không có con số đo được.

- **Tra cứu dịch vụ VinUni**:
  - Ngoài tầm kiểm soát: data chính thức từ trường không thuộc quyền kiểm soát của nhóm.
  - Không validate được: không có cách nào nhóm can thiệp để cải thiện.

- **Debug log lỗi dài**:
  - Domain quá hẹp: chỉ liên quan đến người làm IT, không validate rộng được.
  - Không có bằng chứng: không ai trong nhóm hoặc network xác nhận pain này.


## Quick validation

Nhóm hỏi nhanh 3 người có kinh nghiệm dạy hoặc soạn đề.

| Nguồn | Số người | Tín hiệu xác nhận | Tín hiệu phản bác | Nhóm sửa problem thế nào |
|---|---:|---|---|---|
| Quick interview (gia sư, giáo viên quen) | 3 | 3/3 đều xác nhận phải tách câu thủ công khi nhận file đề mới; 2/3 nói mất hơn 1 tiếng/file nếu đề dài; 2/3 từng gắn nhãn sai rồi phải sửa lại | 1 người nói dùng Word macro để copy nhanh hơn, nhưng vẫn phải đọc và gắn nhãn thủ công | Thu hẹp scope: không cần giải toàn bộ từ scan tới lưu — tập trung vào bước phân loại và gắn nhãn kiến thức là bước đau nhất |
| Trải nghiệm thực tế của 01-1 | 1 | File đề 40 câu mất ~90 phút; bottleneck rõ ở bước sửa format + đọc từng câu để gắn nhãn | — | Dùng làm baseline đo được cho metric |

Insight sau validation:

```
Pain thật không nằm ở việc "copy câu hỏi" đơn thuần. Pain nằm ở đoạn
đọc hiểu từng câu để quyết định nó thuộc chương nào, dạng bài nào,
độ khó nào — việc này cần hiểu ngữ cảnh môn học và không thể làm
nhanh bằng rule thủ công.
```

## Research giải pháp

Nhóm tìm các hướng đã có sẵn, không giả định phải tự build từ đầu. Research được tổ chức theo cấu trúc workflow: từ đọc file → tách câu → gắn nhãn → lưu trữ.

### Bước 1: Đọc và trích xuất nội dung từ file (Document Processing)

| Nguồn / tool / case | Link | Giải quyết phần nào? | Điểm mạnh | Khoảng trống / rủi ro | Bài học cho nhóm |
|---|---|---|---|---|---|
| Adobe Acrobat AI / PDF extract | https://www.adobe.com/acrobat/features/ai-assistant.html | Trích xuất text từ PDF, tóm tắt nội dung | Tốt cho PDF scan, giữ được format tốt hơn copy thủ công | Chỉ extract text, không phân loại câu hỏi theo kiến thức | Rule/extract tool đủ cho bước tách câu, chưa đủ cho phân loại |
| Google Document AI | https://cloud.google.com/document-ai | Trích xuất dữ liệu có cấu trúc từ PDF, scan, form; hỗ trợ OCR | Mạnh ở bước đọc file PDF/scan và chuyển tài liệu không cấu trúc thành dữ liệu có thể xử lý | Là nền tảng document processing tổng quát, không chuyên riêng cho đề thi hoặc phân loại câu hỏi | Học hướng pipeline: PDF/scan → OCR/extract text → chia block → đưa sang AI phân loại |
| Foxit AI PDF Data Extraction | https://www.foxit.com/ai/extract-text-from-pdf/ | Trích xuất text, bảng, form data từ PDF, Word, spreadsheet, ảnh và scan | Phù hợp với nhu cầu đầu vào đa dạng: PDF, Word, ảnh scan | Không tự hiểu taxonomy giáo dục như chương, dạng bài, độ khó; vẫn cần lớp AI/classification riêng | Hệ thống nên hỗ trợ nhiều loại file đầu vào, nhưng bước phân loại kiến thức phải thiết kế riêng |
| ChatGPT / Claude với file upload | https://claude.ai | Upload PDF/Word, hỏi "tách câu hỏi và phân loại theo chủ đề" | Hiểu ngữ cảnh câu hỏi, gợi ý nhãn theo nội dung | Không biết taxonomy nhãn của gia sư; có thể phân loại không đúng hệ thống riêng | Cần cung cấp trước danh sách chương/chủ đề để AI gắn nhãn đúng hệ thống |

### Bước 2: Phân loại câu hỏi theo kiến thức (Knowledge Classification)

| Nguồn / tool / case | Link | Giải quyết phần nào? | Điểm mạnh | Khoảng trống / rủi ro | Bài học cho nhóm |
|---|---|---|---|---|---|
| AI/ML Question Classification (Bloom's Taxonomy research) | https://dl.acm.org/doi/10.1145/3441636.3442305 | Nghiên cứu dùng AI/NLP để phân loại câu hỏi theo mức tư duy Bloom's Taxonomy | Chứng minh việc phân loại câu hỏi bằng AI là hướng khả thi | Bloom phân loại mức tư duy, không trực tiếp phân loại theo chương/chủ đề môn học | Có thể dùng AI gợi ý mức tư duy/độ khó, nhưng nhãn chính nên là taxonomy theo môn/chương/dạng bài |


### Bước 3: Lưu trữ và quản lý ngân hàng câu hỏi (Question Bank)

| Nguồn / tool / case | Link | Giải quyết phần nào? | Điểm mạnh | Khoảng trống / rủi ro | Bài học cho nhóm |
|---|---|---|---|---|---|
| Moodle Question Bank | https://docs.moodle.org/35/en/Question_bank | Quản lý câu hỏi trong ngân hàng theo category; tạo, preview, edit và dùng câu hỏi trong quiz | Có mô hình question bank rõ ràng, phù hợp để lưu câu hỏi sau khi tách và phân loại | Yêu cầu người dùng tự tạo category/import đúng format; không tự động tách câu và phân loại bằng AI | Sau khi AI tách câu hỏi, nên lưu vào database có cấu trúc giống question bank: câu, đáp án, category, tag, độ khó |
| GetMarked Digitaliser | https://digitaliser.getmarked.ai/ | Import đề/quiz từ Word document vào LMS như Canvas, Blackboard, Moodle, Google Forms | Rất gần với bài toán "tách câu hỏi từ Word" và đưa vào question bank | Tập trung chuyển đổi định dạng quiz sang LMS, chưa hỗ trợ phân loại sâu theo chương/chủ đề kiến thức riêng | Tham khảo cách nhận diện cấu trúc câu hỏi từ Word và export sang dạng question bank |
| Moodle Question Bank Tags | https://ncsu.service-now.com/kb_view.do?sys_kb_id=32a4c1c0832e8250a35714326daad30f | Gắn tag cho câu hỏi trong question bank để tìm kiếm, lọc và chọn câu hỏi nhanh hơn | Tag giúp phân loại linh hoạt hơn category: chương, dạng bài, kỹ năng, độ khó | Tag vẫn do người dùng tự nhập; nếu không nhất quán thì question bank khó dùng | AI nên gợi ý tag cho từng câu hỏi, nhưng gia sư cần review để tránh sai hoặc không thống nhất |
| Moodle Question Bank Categories Best Practice | https://bookstack.clarkson.edu/books/moodle/page/quiz-importing-a-quiz-to-moodle | Gợi ý tạo category trước trong question bank; tổ chức câu hỏi theo topic, chapter hoặc week | Phù hợp với bài toán phân loại theo phần kiến thức, chương hoặc chủ đề | Nếu cây category quá phức tạp, gia sư khó quản lý và AI cũng khó phân loại chính xác | Nên thiết kế taxonomy nhỏ và rõ trước, ví dụ: Môn → Lớp → Chương → Chủ đề nhỏ → Dạng bài |
| Moodle Duplicate Finder Plugin | https://github.com/marcusgreen/moodle-qbank_duplicatefinder | Plugin phát hiện câu hỏi trùng tiềm năng trong Moodle question bank | Cho thấy vấn đề duplicate question là có thật trong question bank lớn | Chủ yếu phát hiện duplicate, không giải quyết bước tách câu và phân loại từ PDF/Word | Sau khi tách và lưu câu hỏi, nên có bước kiểm tra câu trùng/gần trùng để giữ ngân hàng sạch |
| ExamView / Import Question Bank flow | https://shawneecc.edu/docs/importing-test-banks-from-examview/ | Export question bank sang định dạng import vào Moodle/Canvas | Có sẵn workflow tạo/quản lý assessment và chuyển question bank giữa hệ thống | Cần file theo format nhất định; không phù hợp nếu gia sư có nhiều đề PDF/Word không chuẩn | Nếu muốn export sau này, nên lưu câu hỏi theo format chuẩn để dễ chuyển sang LMS/Excel |
| Quizlet / Google Forms import | https://quizlet.com | Import câu hỏi từ text, lưu vào bộ thẻ | Tốt cho lưu trữ và ôn tập nhanh | Không tự gắn nhãn chương/dạng bài/độ khó; phụ thuộc người dùng nhập đúng | Pattern tốt: có cấu trúc lưu trữ rõ, nhưng vẫn thiếu bước AI phân loại |
| Kahoot Question Bank | https://kahoot.com/schools-u | Ngân hàng câu hỏi có phân loại theo chủ đề | Có sẵn câu hỏi phân loại, không cần tự làm | Câu hỏi cố định, không thể thêm file đề riêng của gia sư | Pattern: phân loại trước + lưu có nhãn — đúng hướng nhưng không tự động với tài liệu riêng |

### Research takeaway

```
Không có tool nào giải đúng bài toán: tự động tách câu hỏi từ file PDF/Word
của gia sư VÀ gắn nhãn theo hệ thống phân loại riêng (chương, dạng bài, độ
khó). Các tool hiện tại giải được một trong hai bước nhưng không cả hai.

Phân tích theo workflow:
- Document Processing: Adobe, Google Document AI, Foxit → đủ tốt cho bước tách câu
- Knowledge Classification: Research về Bloom → khả thi nhưng cần taxonomy rõ
- Question Bank: Moodle, GetMarked → có cấu trúc lưu trữ tốt để tham khảo

Hướng hợp lý: Workflow — rule/script tách câu theo cấu trúc đề, AI gợi ý
nhãn dựa trên nội dung câu hỏi, gia sư review trước khi lưu chính thức vào
question bank có cấu trúc: câu hỏi, đáp án, chương, dạng bài, độ khó, tag.
```

## Workflow before/after

Nội dung workflow:

```
CURRENT STATE — 7 bước, khoảng 90 phút/file 40 câu


┌──────────────────────────────┐      ┌──────────────────────────────┐      ┌──────────────────────────────┐
│ Bước 1                       │      │ Bước 2                       │      │ Bước 3                       │
│ Nhận / tải file              │ ───▶ │ Mở file và đọc               │ ───▶ │ Copy / tách từng            │
│ PDF hoặc Word                │      │ cấu trúc đề                  │      │ câu hỏi ra file riêng        │
│                              │      │                              │      │                              │
│ Ai: Gia sư                   │      │ Ai: Gia sư                   │      │ Ai: Gia sư                   │
│ ◷ 2'                         │      │ ◷ 5'                         │      │ ◷ 25'                       │
│ In: file đề                  │      │ In: file đề                  │      │ In: đề gốc                   │
│ Out: file đã nhận            │      │ Out: hiểu cấu trúc đề        │      │ Out: danh sách câu hỏi       │
└──────────────────────────────┘      └──────────────────────────────┘      └───────────────┬──────────────┘
                                                                                             │
                                                                                             ▼
┌──────────────────────────────┐      ┌──────────────────────────────┐      ┌──────────────────────────────┐
│ Bước 6                       │      │ Bước 5                       │      │ Bước 4                       │
│ Gắn nhãn chương /            │ ◀─── │ Đọc từng câu để xác định    │ ◀─── │ Sửa format, công thức,       │
│ dạng bài / độ khó            │      │ chủ đề kiến thức             │      │ hình ảnh bị lỗi              │
│                              │      │                              │      │                              │
│ Ai: Gia sư                   │      │ Ai: Gia sư                   │      │ Ai: Gia sư                   │
│ ◷ 10'                        │      │ ◷ 25' 🔴                    │      │ ◷ 20' 🔴                    │
│ In: câu hỏi đã đọc           │      │ In: câu hỏi đã tách          │      │ In: câu hỏi thô              │
│ Out: câu hỏi có nhãn         │      │ Out: chủ đề kiến thức        │      │ Out: câu hỏi sạch hơn        │
└───────────────┬──────────────┘      └──────────────────────────────┘      └──────────────────────────────┘
                │
                ▼
┌──────────────────────────────┐
│ Bước 7                       │
│ Lưu vào ngân hàng            │
│ câu hỏi                      │
│                              │
│ Ai: Gia sư                   │
│ ◷ 3'                         │
│ In: câu hỏi có nhãn          │
│ Out: question bank           │
└──────────────────────────────┘


🔴 = Bottleneck        ◷ Tổng: khoảng 90 phút




FUTURE STATE — 5 bước, khoảng 25–30 phút / file 40 câu

┌──────────────────────────────┐      ┌──────────────────────────────┐      ┌──────────────────────────────┐
│ Bước 1                       │      │ Bước 2                       │      │ Bước 3                       │
│ Upload file                  │ ───▶ │ Tool tách câu hỏi            │ ───▶ │ AI chuẩn hóa format         │
│ PDF hoặc Word                │      │ theo số thứ tự               │      │ và gợi ý nhãn                │
│                              │      │                              │      │                              │
│ 🔵 Rule / script             │      │ 🔵 Rule / script            │      │ 🔵 Workflow step            │
│ ◷ 2'                         │      │ ◷ 3'                        │      │ ◷ 5'                        │
│ In: file đề                  │      │ In: file đã upload           │      │ In: câu hỏi đã tách          │
│ Out: file trong hệ thống     │      │ Out: từng câu hỏi thô        │      │ Out: nhãn gợi ý              │
└──────────────────────────────┘      └──────────────────────────────┘      └───────────────┬──────────────┘
                                                                                             │
                                                                                             ▼
                                    ┌──────────────────────────────┐      ┌──────────────────────────────┐
                                    │ Bước 4                       │      │ Bước 5                       │
                                    │ Gia sư review nhãn           │ ───▶ │ Lưu vào ngân hàng            │
                                    │ và sửa lỗi                   │      │ câu hỏi                      │
                                    │                              │      │                              │
                                    │ 🟢 Human boundary            │     │ 🟢 Human final action        │
                                    │ ◷ 15–18'                     │     │ ◷ 2'                         │
                                    │ In: nhãn AI gợi ý            │      │ In: câu hỏi đã duyệt         │
                                    │ Out: nhãn cuối cùng          │      │ Out: question bank sạch      │
                                    └──────────────────────────────┘      └──────────────────────────────┘


🔵 = AI / Rule xử lý        🟢 = Human boundary        ◷ Tổng: khoảng 25–30 phút




FALLBACK + BOTTLENECK MỚI

                         ┌──────────────────────────────────────┐
                         │ File scan mờ hoặc công thức lỗi nặng? │
                         └───────────────────┬──────────────────┘
                                             │
                         ┌───────────────────┴──────────────────┐
                         │                                      │
                         ▼                                      ▼
              ┌──────────────────────┐              ┌──────────────────────────────┐
              │ Không                │              │ Có                           │
              │ Tiếp tục workflow    │              │ Gia sư xử lý thủ công        │
              │ như bình thường      │              │ các câu bị lỗi               │
              └──────────┬───────────┘              └──────────────┬───────────────┘
                         │                                         │
                         ▼                                         ▼
              ┌──────────────────────┐              ┌──────────────────────────────┐
              │ Lưu vào ngân hàng    │ ◀─────────── │ Bỏ qua gợi ý AI              │
              │ câu hỏi              │              │ cho câu lỗi đó               │
              └──────────────────────┘              └──────────────────────────────┘

```
Bottleneck mới:
Gia sư review nhãn và sửa lỗi.

Lý do chấp nhận được:
Đây là điểm kiểm soát chất lượng cần giữ lại, vì gia sư là người hiểu rõ
hệ thống phân loại riêng của mình và biết câu hỏi đó thuộc chương/dạng bài nào.


Before/after impact:

| Metric | Trước | Sau kỳ vọng | Ghi chú |
|---|---:|---:|---|
| Tổng thời gian/file 40 câu | 90 phút | Dưới 30 phút | Target chính |
| Số bước | 7 | 5 | Giảm effort ở bước tách và phân loại |
| Bước thủ công | 7/7 | 2/5 (review + lưu) | AI và rule xử lý bước đọc và gợi ý nhãn |
| Tỷ lệ nhãn cần sửa lại | Không đo | Dưới 15% sau review | Gia sư chỉ sửa câu AI gắn sai |
| Risk mới | Không có | AI gắn nhãn sai chủ đề | Cần gia sư review trước khi lưu chính thức |

## Problem Statement v0

| Field | Nội dung |
|---|---|
| **Actor** | Gia sư hoặc giáo viên thường xuyên nhận file đề PDF/Word và cần đưa câu hỏi vào ngân hàng kiến thức để soạn đề mới. |
| **Workflow** | Mỗi lần có file đề mới: mở file → tách từng câu → sửa format → đọc từng câu để xác định chủ đề → gắn nhãn chương/dạng bài/độ khó → lưu vào ngân hàng. |
| **Bottleneck** | Bước sửa format và đọc từng câu để gắn nhãn kiến thức — mỗi câu mất 1–3 phút, tổng 40–120 phút cho một file đề 40 câu. |
| **Impact** | Gia sư mất nhiều thời gian xử lý tài liệu thay vì tập trung dạy học; nếu gắn nhãn không đồng nhất thì ngân hàng câu hỏi khó dùng lại khi soạn đề mới. |
| **Success Metric** | Giảm thời gian xử lý một file 40 câu từ ~90 phút xuống dưới 30 phút; tỷ lệ nhãn đúng sau khi gia sư review đạt 85–90%. |
| **Boundary** | AI không tự lưu vào ngân hàng câu hỏi; không tự quyết định nhãn cuối cùng; gia sư vẫn phải review và xác nhận từng nhãn trước khi lưu chính thức. |

## Rule / Workflow / Agent

| Mức | Phương án | Khi nào đủ | Rủi ro | Chọn? |
|---|---|---|---|---|
| **Rule** | Template Excel, quy ước folder theo chương, checklist phân loại thủ công | Đủ nếu số câu ít và chủ đề cố định | Vẫn cần đọc từng câu để gắn nhãn; không giải quyết bước hiểu nội dung câu hỏi | Không chọn làm toàn bộ; dùng cho bước tách câu theo số thứ tự |
| **Workflow** | Script tách câu → AI đọc nội dung và gợi ý nhãn → gia sư review → lưu vào ngân hàng | Hợp vì workflow tuyến tính, AI hỗ trợ đúng bước cần hiểu ngôn ngữ | AI gắn nhãn sai nếu câu hỏi mơ hồ hoặc thiếu context môn học; cần taxonomy rõ | **Chọn** |
| **Agent** | Agent tự đọc file, hỏi thêm về môn học, tự cập nhật ngân hàng câu hỏi | Chỉ cần nếu taxonomy phức tạp, nhiều nguồn, cần hỏi thêm nhiều vòng | Quá phức tạp cho bài toán này; gia sư vẫn phải review nên agent không tiết kiệm thêm được nhiều | Chưa chọn |

Mức chọn:

```
Workflow.
```

Vì sao:

- Bước tách câu theo số thứ tự có thể làm bằng rule/script đơn giản.
- Bước phân loại kiến thức cần hiểu nội dung câu hỏi — đây là đúng chỗ AI có lợi thế.
- Gia sư vẫn review nên rủi ro phân loại sai được kiểm soát.
- Chưa cần Agent vì workflow không có nhánh động; các bước đi theo một chiều rõ.

## Problem Statement v1

| Field | Nội dung |
|---|---|
| **Actor** | Gia sư hoặc giáo viên nhận file đề PDF/Word và cần đưa câu hỏi vào ngân hàng kiến thức có phân loại. |
| **Workflow** | Nhận file → tách từng câu → sửa format → đọc từng câu để xác định chủ đề → gắn nhãn chương/dạng bài/độ khó → lưu vào ngân hàng. |
| **Bottleneck** | Bước sửa format và đọc từng câu để gắn nhãn — 1–3 phút/câu, tổng 40–120 phút/file 40 câu. |
| **Impact** | ~90 phút/file bị hút vào xử lý tài liệu thay vì dạy học; ngân hàng câu hỏi gắn nhãn không đồng nhất → khó soạn đề chính xác sau này. |
| **Success Metric** | Giảm thời gian xử lý xuống dưới 30 phút/file 40 câu; tỷ lệ nhãn đúng sau khi gia sư review đạt 85–90%. |
| **Boundary** | AI không tự lưu vào ngân hàng, không tự quyết định nhãn cuối; gia sư review và xác nhận trước khi lưu chính thức. |
| **AI intervention point** | Sau khi câu hỏi được tách ra theo số thứ tự, trước bước gia sư gắn nhãn — AI đọc nội dung từng câu và gợi ý chủ đề/dạng bài/độ khó. |
| **Mức chọn** | Workflow: rule/script tách câu → AI gợi ý nhãn kiến thức → gia sư review và xác nhận → lưu vào ngân hàng. |
| **Rủi ro & người thật kiểm tra** | Risk: AI gắn nhãn sai chủ đề hoặc sai độ khó nếu câu hỏi mơ hồ. Người thật kiểm tra: gia sư review từng nhãn trước khi lưu chính thức vào ngân hàng câu hỏi. |

## Final decision

Decision:

```text
Go với scope nhỏ — triển khai dưới dạng Workflow, không triển khai Agent.
```

## Lý do quyết định

Nhóm quyết định **Go với scope nhỏ** vì hướng giải pháp phù hợp nhất là một workflow tuyến tính:

```text
Rule/script tách câu theo cấu trúc đề
→ AI gợi ý nhãn dựa trên nội dung câu hỏi
→ Gia sư review và chỉnh sửa
→ Lưu chính thức vào question bank có cấu trúc
```

Bước **tách câu hỏi theo số thứ tự hoặc cấu trúc đề** có thể làm bằng rule/script đơn giản, vì đây là phần có quy luật tương đối rõ. Tuy nhiên, bước **phân loại kiến thức** cần hiểu nội dung câu hỏi để biết câu đó thuộc chương nào, dạng bài nào và độ khó nào. Đây là đúng chỗ AI có lợi thế.

Gia sư vẫn là người review cuối cùng trước khi lưu, nên rủi ro AI phân loại sai được kiểm soát. Nhóm chưa cần Agent vì workflow không có nhánh động; các bước đi theo một chiều rõ ràng và AI không cần tự lập kế hoạch hoặc tự quyết định bước tiếp theo.

## Pilot nhỏ nhất

Pilot nhỏ nhất của nhóm là xử lý một file đề thật của gia sư, khoảng 20–40 câu, trong một môn cụ thể.

Quy trình pilot:

1. Gia sư chọn một file đề PDF/Word thật.
2. Rule/script tách câu hỏi theo số thứ tự hoặc cấu trúc đề.
3. AI đọc từng câu hỏi và gợi ý các trường:

   * câu hỏi,
   * đáp án nếu có,
   * chương,
   * dạng bài,
   * độ khó,
   * tag.
4. Gia sư review từng câu và sửa nhãn nếu cần.
5. Chỉ sau khi gia sư xác nhận, câu hỏi mới được lưu vào question bank chính thức.
6. Nhóm đo thời gian xử lý và số nhãn phải sửa lại.

Cấu trúc question bank đầu ra:

| Field    | Ý nghĩa                                            |
| -------- | -------------------------------------------------- |
| Câu hỏi  | Nội dung câu hỏi sau khi tách                      |
| Đáp án   | Đáp án có sẵn trong file hoặc để trống nếu chưa có |
| Chương   | Chương/phần kiến thức chính                        |
| Dạng bài | Dạng bài cụ thể                                    |
| Độ khó   | Dễ / trung bình / khó                              |
| Tag      | Từ khóa phụ để tìm kiếm và lọc sau này             |

## Success metric

| Metric                                      |                              Mục tiêu |
| ------------------------------------------- | ------------------------------------: |
| Tổng thời gian xử lý file 40 câu            |                          Dưới 30 phút |
| Tỷ lệ nhãn đúng sau khi gia sư review       |                                85–90% |
| Tỷ lệ nhãn phải sửa lại                     |                           Dưới 15–20% |
| Số câu được lưu đúng cấu trúc question bank | 100% câu sau khi được gia sư xác nhận |

## Boundary

AI được phép:

* đọc nội dung câu hỏi đã được tách,
* gợi ý chương,
* gợi ý dạng bài,
* gợi ý độ khó,
* gợi ý tag,
* chuẩn hóa output theo cấu trúc question bank.

AI không được phép:

* tự lưu câu hỏi vào question bank chính thức,
* tự quyết định nhãn cuối cùng,
* tự sửa nội dung câu hỏi nếu không có xác nhận,
* tự tạo đáp án nếu file gốc không có hoặc gia sư chưa yêu cầu,
* thay gia sư quyết định câu hỏi có được dùng trong đề hay không.

## Exit / rollback

Nếu AI gắn sai nhãn hơn 20% câu sau 2 file thử nghiệm liên tiếp, nhóm không triển khai AI classification ngay. Khi đó rollback về phương án đơn giản hơn:

```text
Rule/script tách câu
→ template Excel/question bank có cấu trúc
→ gia sư tự gắn nhãn thủ công
```

Nếu file scan mờ, công thức lỗi nặng hoặc hình ảnh không đọc được, hệ thống chỉ xử lý phần câu hỏi đọc được. Các câu lỗi được đánh dấu để gia sư xử lý thủ công.

Nếu taxonomy chương/dạng bài chưa rõ, nhóm chưa cho AI phân loại ngay mà cần chuẩn hóa taxonomy trước, ví dụ:

```text
Môn → Lớp → Chương → Chủ đề nhỏ → Dạng bài → Độ khó
```

## Decision rationale

* Problem rõ: gia sư mất nhiều thời gian biến file đề PDF/Word thành ngân hàng câu hỏi có nhãn.
* Workflow rõ: tách câu → gợi ý nhãn → review → lưu.
* Rule/script đủ cho bước tách câu theo cấu trúc đề.
* AI phù hợp ở bước cần hiểu nội dung câu hỏi để gợi ý chương, dạng bài, độ khó và tag.
* Human review rõ: gia sư xác nhận trước khi lưu chính thức.
* Chưa cần Agent vì workflow tuyến tính, không có nhánh động và không cần AI tự quyết định bước tiếp theo.

Kết luận:

```text
Go với scope nhỏ: triển khai Workflow gồm rule/script tách câu, AI gợi ý nhãn kiến thức, gia sư review, sau đó lưu vào question bank có cấu trúc.
```
---
