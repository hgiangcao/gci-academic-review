# GCI Academic Review — V4.1

Bộ skill review khoa học **tổng quát**, dùng cho mọi lĩnh vực và loại đề tài. Hai skill độc lập dùng chung một framework đánh giá và kiểm chứng, với tiêu chí chuyên biệt cho bài báo khoa học và research proposal. Phần lõi không tích hợp quy định cố định của một hội nghị, journal, quỹ, project hay lĩnh vực riêng. Riêng `gci-proposal-review` có thêm module NSTC (Đài Loan), chỉ được đọc khi proposal nộp cho NSTC.

- [$gci-paper-review](.agents/skills/gci-paper-review/SKILL.md): nghiên cứu đã thực hiện, chất lượng lập luận, writing, tính mới, phương pháp, kết quả, bằng chứng và khả năng tái lập.
- [$gci-proposal-review](.agents/skills/gci-proposal-review/SKILL.md): nghiên cứu dự kiến, lập luận, writing, aims, giải pháp, thiết kế đánh giá, tính khả thi, tiến độ, nguồn lực và rủi ro.

## Cấu trúc và tiêu chí

| Reference | Chức năng |
|---|---|
| `review-protocol.md` | Quy trình review nhiều lớp, tiêu chí xác định trước, phản biện và phân xử, quality gates. |
| `verification.md` | Evidence ledger, bằng chứng có locator rõ, kiểm chứng nguồn/novelty, outcome-to-claim và giới hạn xác minh. |
| `core.md` | Khung review khoa học chung: problem, gap, questions/aims, novelty, contribution, logic, evidence, feasibility. |
| `writing.md` | Chất lượng scientific writing: cấu trúc, lập luận ở cấp đoạn/câu, research story, clarity, citation và figures/tables. |
| `methodology.md` | Tính đúng đắn, mức độ chi tiết, triển khai, thiết kế đánh giá, kiểm chứng, tái lập và rủi ro. |
| `reporting.md` | Các mode, mức độ nghiêm trọng, định dạng nhận xét, comparative review và revision-check. |
| `audit.md` | Tiêu chí riêng cho paper hoặc proposal theo đúng tính chất của tài liệu. Bản proposal có thêm lượt “lý do từ chối mạnh nhất”. |
| `nstc.md` | Chỉ có ở `gci-proposal-review`: năm trọng tâm review của NSTC, nội dung bắt buộc và giới hạn trang của CM03 (khối Engineering). |

Sáu reference chung được giữ **giống hệt nhau** ở hai thư mục để mỗi skill có thể được cài và sử dụng độc lập. Khi cập nhật tiêu chí chung, cập nhật đồng nhất cả hai bản. File `audit.md` được chuyên biệt theo loại tài liệu.

## Cài đặt / sử dụng

Mở thư mục repo trong Codex hoặc sao chép từng thư mục con của `.agents/skills` (cả thư mục `references`) vào `~/.agents/skills`. Không cần API riêng. Chỉ review tài liệu được phép xử lý bằng AI và giữ tài liệu mật ngoài repo.

Ví dụ:
- `$gci-paper-review Review toàn diện bản thảo, tập trung vào novelty, logic và bằng chứng.`
- `$gci-paper-review Chỉ đánh giá scientific writing và cấu trúc Introduction.`
- `$gci-proposal-review Review proposal, kiểm tra alignment giữa mục tiêu, phương pháp, đánh giá và tính khả thi.`
- `$gci-proposal-review Full review bản CM03 này cho NSTC, khối Engineering, đề tài cá nhân nhiều năm.`
- `$gci-proposal-review So sánh với các accepted proposals được cung cấp, chỉ rõ khác biệt có ý nghĩa và cách cải thiện.`

Các mode: full-review, quick-review, section-review, writing-review, logic-review, technical-review, novelty-review, feasibility-review, experiment-review, comparative-review, mock-reviewer, revision-check và submission-readiness.
Mặc định trả lời bằng ngôn ngữ người dùng. Full review bao phủ các vấn đề quan trọng có bằng chứng, không giới hạn số lượng tùy ý; quick review ưu tiên tối đa năm vấn đề và không bỏ sót blocker. Mỗi nhận xét phải xác định vị trí, bằng chứng, hệ quả và giải pháp có thể kiểm chứng. Không chấm điểm khi không cần, không dự đoán acceptance/funding, không bịa kết quả hoặc nguồn.

## V4: kiểm chứng thiết kế với các skill bên ngoài

Xem [SOURCE_COMPARISON.md](SOURCE_COMPARISON.md) để thấy nguồn GitHub đã đọc, nội dung V3 đã bao phủ, các cơ chế được bổ sung vào V4 và những quyết định không sao chép. Đây là đối chiếu nội dung/quy trình, không phải benchmark hiệu suất hoặc xác nhận chất lượng review ngang bằng bằng thực nghiệm.

## Nguồn tham khảo thiết kế

- [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep): kiểm tra lập luận, refinement kỹ thuật và đối chiếu kết luận với kết quả.
- [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills): các góc nhìn review, phản biện ngược và revision verification.
- [K-Dense](https://github.com/K-Dense-AI/scientific-agent-skills): kiểm chứng bằng chứng, critical thinking và grant review.
- [HKUST Supervisor Skills](https://github.com/HKUSTDial/Supervisor-Skills): tư duy nghiên cứu, research story, novelty và scientific writing.
- [DeerFlow](https://github.com/bytedance/deer-flow): đọc hiểu bài và đối chiếu claim–evidence.
- [jam-cc](https://github.com/jam-cc/paper-review.skill): so sánh công bằng với nghiên cứu trước.

Hướng dẫn viết riêng, không ghép nguyên văn các repo. Kiểm tra license nguồn khi tái sử dụng nội dung trực tiếp. Đây là framework hỗ trợ review, không phải official rubric; nếu cần kiểm tra một venue hoặc funding call, sử dụng nguồn chính thức phù hợp với năm, track và loại tài liệu. Chưa benchmark chất lượng review trên corpus nghiên cứu.
