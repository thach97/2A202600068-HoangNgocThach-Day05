**Problem statement (1 câu):** *Đội hỗ trợ tuyển sinh phải trả lời lặp đi lặp lại các câu hỏi giống nhau từ phụ huynh/học sinh qua chat/call, hiện làm thủ công theo kinh nghiệm cá nhân, AI giúp gợi ý câu trả lời chuẩn hóa từ kho FAQ để giảm thời gian xử lý và tăng tính nhất quán.*

---

## 1. AI Product Canvas

|   | Value | Trust | Feasibility |
|---|-------|-------|-------------|
| **Câu hỏi** | User nào? Pain gì? AI giải gì? | Khi AI sai thì sao? User sửa bằng cách nào? | Cost/latency bao nhiêu? Risk chính? |
| **Trả lời** | *Tư vấn viên tuyển sinh phải trả lời 60-120 câu hỏi/ngày, trong đó 50-70% là câu hỏi lặp (học phí, hồ sơ, deadline, học bổng). AI đọc câu hỏi và gợi ý câu trả lời dựa trên kho FAQ + policy hiện hành, giảm thời gian tra cứu từ 3-5 phút xuống 20-40 giây/câu.* | *AI gợi ý sai hoặc thiếu ngữ cảnh → tư vấn viên luôn thấy nguồn tham chiếu, confidence và có thể sửa/viết lại trước khi gửi. Mỗi lần sửa được lưu thành correction để cập nhật knowledge base.* | *Ước tính ~0.002-0.008 USD/lượt gợi ý, latency mục tiêu <2.5 giây. Risk chính: trả lời sai chính sách mới, hallucination thông tin không tồn tại, và quá tự tin với câu hỏi ngoài phạm vi.* |

**Automation hay augmentation?** ☐ Automation · ☑ Augmentation
Justify: *Augmentation — câu trả lời được AI nháp trước, tư vấn viên duyệt/chỉnh sửa rồi mới gửi; cost of reject gần như bằng 0 và giảm rủi ro gửi sai thông tin chính thức.*

**Learning signal:**

1. User correction đi vào đâu? `answer_correction_log` + pipeline review để cập nhật FAQ canonical answer theo tuần.
2. Product thu signal gì để biết tốt lên hay tệ đi? Tỷ lệ accept suggestion, tỷ lệ sửa lớn (>30% nội dung), thời gian xử lý mỗi ticket, reopen rate do trả lời thiếu/sai.
3. Data thuộc loại nào? ☑ User-specific · ☑ Domain-specific · ☑ Real-time · ☑ Human-judgment · ☐ Khác: