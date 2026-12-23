# GCI Academic Review

Hai skill độc lập dùng cùng quy tắc kiểm chứng. Mở thư mục repo trong Codex hoặc sao chép từng thư mục con của .agents/skills vào ~/.agents/skills. Không cần API riêng. Giữ tài liệu mật ngoài repo.

- [$gci-paper-review](.agents/skills/gci-paper-review/SKILL.md) Đánh giá bản thảo của tôi trong paper.pdf.
- [$gci-proposal-review](.agents/skills/gci-proposal-review/SKILL.md) Đối chiếu mục tiêu, phương pháp, tiến độ và ngân sách trong proposal.pdf.

Mặc định trả lời bằng ngôn ngữ người dùng. Ưu tiên tối đa 5 vấn đề, giữ mọi lỗi nghiêm trọng. Chỉ dùng với tài liệu được phép xử lý bằng AI.

## Ví dụ kiểm thử thủ công

| Vấn đề (vị trí) | Lý do | Giải pháp |
|---|---|---|
| Chính — Bảng 2 thay cả mô hình và dữ liệu | Chưa tách được tác động của mô hình | So sánh trên cùng dữ liệu hoặc thu hẹp kết luận |
| Nghiêm trọng — Mốc 1 cần thiết bị trước ngày nhận | Không thể nghiệm thu đúng hạn | Kiểm thử bằng dữ liệu ghi trước rồi xác nhận khi có thiết bị |

Nếu phụ lục đã có đối chứng phù hợp, bỏ nhận xét đầu. Nếu có thiết bị mượn đúng hạn, bỏ nhận xét thứ hai. Với tài liệu trích đoạn, nêu giới hạn thay vì khẳng định nội dung bị thiếu.

## Nguồn tham khảo thiết kế

- [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) đối chiếu kết luận với kết quả.
- [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) kiểm tra phản biện ngược và bản sửa.
- [K-Dense](https://github.com/K-Dense-AI/scientific-agent-skills) kiểm chứng bằng chứng và quyền xử lý.
- [jam-cc](https://github.com/jam-cc/paper-review.skill) so sánh công bằng với nghiên cứu trước.

Hướng dẫn được viết riêng. Đây là bộ chung, chưa tích hợp quy định riêng của từng hội nghị hay quỹ.
