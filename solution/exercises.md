# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> *Em thấy khi temperature thấp như 0.0 thì câu trả lời khá ổn định, rõ ràng và ít thay đổi. Khi tăng lên 0.5, 1.0 và 1.5 thì câu trả lời bắt đầu đa dạng hơn, sáng tạo hơn, nhưng cũng có lúc dài hơn và hơi lan man. Nhìn chung, em thấy có sự đánh đổi: giá trị thấp ưu tiên tính chính xác và nhất quán, trong khi giá trị cao ưu tiên sự đa dạng và sáng tạo, nhưng dễ làm giảm độ tập trung của câu trả lời*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Em nhận thấy chatbot hỗ trợ khách hàng cần câu trả lời rõ ràng, ổn định và nhất quán. Do đó, em sẽ chọn mức 0.2 - 0.5. Mức này giúp giảm rủi ro trả lời sáng tạo quá mức, đồng thời vẫn giữ được cách diễn đạt tự nhiên.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Theo kịch bản trên, tổng token trên một ngày là 10.500.00 token/ngày. Theo bảng giá trong bài, gpt - 4o và gpt-4o-mini lần lượt là 0.010 và 0.0006 cho 1K OUTPUT tokens (USD). Nếu giữ nguyên bảng giá này và kịch bản trên, tổng số tiền sẽ tăng theo đúng tỷ lệ 0.010/0.006 = 16.67 lần*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Bằng trải nghiệm cá nhân, em thấy chi phí cao hơn của GPT-4o là xứng đáng trong các tác vụ cần chất lượng lập luận cao, ví dụ như trong trường hợp một nhân viên phải trả lời email của khách hàng doanh nghiệp đang phàn nàn vì hệ thống giao hàng bị trễ 3 ngày và yêu cầu giải thích rõ nguyên nhân. Lúc này câu trả lời không chỉ cần lịch sự mà còn phải sắp xếp ý hợp lý, giải thích rõ vấn đề và đưa ra hướng xử lý phù hợp. Còn GPT 4o - mini đặc biệt phù hợp để trả lời các câu hỏi thường gặp FAQs, lặp lại rất nhiều lần như “đơn hàng bao lâu thì tới?”, “có được đổi trả không?” hoặc “ship cod không?”, vì những câu này ngắn, quen thuộc và không cần lập luận quá sâu.*
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Em thấy streaming quan trọng nhất khi câu trả lời dài (từ vài câu trở lên) và người dùng cần cảm giác hệ thống đang phản hồi ngay lập tức, ví dụ như chatbot hỗ trợ khách hàng, trợ lý học tập, hoặc công cụ viết nội dung. Streaming giúp giảm độ trễ cảm nhận, người dùng không phải chờ đợi lâu và có thể đọc dần kết quả. Ngược lại, non-streaming phù hợp hơn khi câu trả lời rất ngắn (chỉ một câu, một con số, hoặc một lựa chọn đúng/sai), vì khi đó thời gian chờ không đáng kể. Non-streaming cũng tốt hơn khi ứng dụng cần toàn bộ phản hồi trước khi xử lý tiếp (ví dụ lưu log, gửi sang API khác, hoặc kiểm duyệt nội dung), hoặc khi mạng không ổn định dễ làm gián đoạn luồng streaming*


## Danh Sách Kiểm Tra Nộp Bài
- [v] Tất cả tests pass: `pytest tests/ -v`
- [v] `call_openai` đã triển khai và kiểm thử
- [v] `call_openai_mini` đã triển khai và kiểm thử
- [v] `compare_models` đã triển khai và kiểm thử
- [v] `streaming_chatbot` đã triển khai và kiểm thử
- [v] `retry_with_backoff` đã triển khai và kiểm thử
- [v] `batch_compare` đã triển khai và kiểm thử
- [v] `format_comparison_table` đã triển khai và kiểm thử
- [v] `exercises.md` đã điền đầy đủ
- [v] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
