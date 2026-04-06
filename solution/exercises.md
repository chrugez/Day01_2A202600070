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

> _Theo em, khi temperature càng thấp như 0.0 thì câu trả lời sẽ ổn định, an toàn và khá giống nhau giữa nhiều lần chạy. Khi tăng lên 0.5, 1.0 và 1.5 thì câu trả lời bắt đầu đa dạng hơn, văn phong tự nhiên hơn, nhưng cũng dễ lan man hoặc thêm chi tiết sáng tạo không thật sự cần thiết._

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> _Em sẽ đặt khoảng 0.2 đến 0.5, nghiêng về 0.3. Lý do là chatbot hỗ trợ khách hàng cần trả lời nhất quán, rõ ràng và ít bịa thông tin, nên không nên để temperature quá cao vì sẽ làm câu trả lời thất thường hơn._

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> _Theo bảng giá hiện tại, GPT-4o có giá $2.50 / 1M input tokens và $10.00 / 1M output tokens, còn GPT-4o-mini là $0.15 / 1M input tokens và $0.60 / 1M output tokens. Như vậy, xét theo cả input lẫn output thì GPT-4o đều đắt hơn khoảng 16.7 lần so với GPT-4o-mini. Với workload là 10.000 người dùng/ngày × 3 lần gọi × 350 tokens = 10.5 triệu tokens/ngày, tỷ lệ chênh lệch vẫn giữ nguyên ở mức khoảng 16.7x._

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> _Theo em, chi phí cao hơn của GPT-4o là xứng đáng trong các bài toán cần chất lượng trả lời cao, ví dụ như trợ lý phân tích tài liệu quan trọng, tư vấn nghiệp vụ phức tạp, hoặc tình huống mà sai một ý nhỏ cũng ảnh hưởng lớn đến quyết định của người dùng. Vì GPT-4o được mô tả là model có năng lực cao hơn, còn GPT-4o-mini thiên về tác vụ tập trung, nhanh và rẻ hơn.Ngược lại, GPT-4o-mini sẽ phù hợp hơn cho các tác vụ số lượng lớn như FAQ, phân loại ý định khách hàng, tóm tắt ngắn, gắn nhãn dữ liệu hoặc chatbot cơ bản, vì chi phí thấp và tốc độ nhanh sẽ có lợi hơn rất nhiều khi triển khai ở quy mô lớn._

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> _Theo em, streaming quan trọng nhất khi câu trả lời dài hoặc người dùng đang chờ trực tiếp, ví dụ như chatbot hỗ trợ, trợ lý học tập, hoặc AI viết nội dung, vì người dùng sẽ có cảm giác hệ thống phản hồi ngay và ít bị “đứng hình”. Còn non-streaming sẽ phù hợp hơn khi mình chỉ cần kết quả cuối cùng theo dạng gọn, có cấu trúc rõ ràng, ví dụ như trả về JSON, chấm điểm, phân loại, hoặc các tác vụ backend không cần hiển thị từng phần cho người dùng._

## Danh Sách Kiểm Tra Nộp Bài

- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
