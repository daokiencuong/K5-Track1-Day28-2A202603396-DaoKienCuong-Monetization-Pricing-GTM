# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo tình huống giả định của Đề bài A, không phải dữ liệu quan sát của khách hàng thật.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình–cao | Đề bài A giả định containment 70% được đo bằng eval/chạy thử; log có thể kiểm tra dấu chuyển tư vấn viên và phiên hội thoại. Chưa có tập eval hay log thật đính kèm repo nên chưa xác nhận độc lập. Việc đăng ký học thử không thể quy hoàn toàn cho AI từ hội thoại đơn lẻ. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình–cao | Đề bài A giả định 2.100/3.000 hội thoại tự trả lời xong (70%); 900 ca còn lại chuyển tư vấn viên. Con số là đầu vào tình huống, chưa phải hiệu năng đã kiểm chứng trên khách thật. |

## Hai sản phẩm thật để so

Tra trực tiếp trang giá ngày 15/12/2026; sản phẩm không hoàn toàn cùng phạm vi nên so cách đo/đóng gói, không coi là giá thay thế chính xác.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Giám đốc Chốt Đơn AI (chatbot.ai.vn) | Trả lời câu hỏi khách, tư vấn ngoài giờ và bàn giao nhân viên khi cần trên Zalo/Facebook/web | Gói tháng theo lượng khách nhắn/ngày; mức 20–100 khách/ngày là 3.500.000đ/tháng, chưa VAT; triển khai 10.000.000đ nếu trả tháng | 3.500.000đ/tháng (20–100 khách/ngày), chưa VAT | https://chatbot.ai.vn/gia | 15/12/2026 |
| ZaloAI AI Agent Sales | Trả lời khách bằng AI trên Zalo theo tài liệu doanh nghiệp; nền tảng inbox tính riêng | Tin AI trả lời; 150.000đ/2.000 tin khi mua thêm (phí nền tảng và AI Agent riêng) | 150.000đ/2.000 tin mua thêm; nền tảng Đội nhóm 499.000đ/tháng, AI Agent tính riêng | https://zaloai.vn/bang-gia | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage — một phiên hội thoại tư vấn hoàn thành theo định nghĩa Trạm 1, không phải một lượt gọi API; chỉ tính phiên được AI xử lý xong và không chuyển người.
2. Attribution trung bình–cao và autonomy trung bình–cao theo giả định Đề bài A (70% containment); log trạng thái hoàn thành/chuyển người đo được phiên, nhưng chưa có dữ liệu thật trong repo và không đủ để quy kết đăng ký khóa học cho AI.
3. Dùng usage thay vì Outcome vì phiên hoàn thành có thể đếm từ log và gần với chi phí vận hành; kết quả đăng ký phụ thuộc cả tư vấn viên, lịch học và quyết định phụ huynh. Thói quen thị trường cũng có gói theo lượng khách/ngày và theo tin AI như hai ví dụ đã tra.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid.
