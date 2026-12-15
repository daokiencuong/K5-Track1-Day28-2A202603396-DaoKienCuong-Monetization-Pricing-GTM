# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI tư vấn học phí, lịch khai giảng và lịch học thử trên Zalo OA, fanpage cho trung tâm tiếng Anh. | Phần mềm / vận hành | Giám đốc trung tâm hoặc chủ trung tâm | Phần mềm chatbot, CRM và phí nền tảng nhắn tin |
| Câu B · nhận một phần việc đang có người làm | Dịch vụ tư vấn viên AI trực tin nhắn buổi tối và cuối tuần, tự trả lời câu hỏi thông tin cơ bản và chuyển ca cần tư vấn viên cho trung tâm tiếng Anh. | Nhân sự ca tối, có thành phần phần mềm vận hành | Giám đốc trung tâm cùng người duyệt ngân sách nhân sự | Hai tư vấn viên ca tối (18 triệu đồng/tháng theo đề) và chất lượng phản hồi ngoài giờ |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Trung tâm hiện chi 18 triệu đồng/tháng cho hai tư vấn viên ca tối/cuối tuần (Đề bài A). Đặt sản phẩm vào túi chi phí nhân sự giúp người mua so trực tiếp với khoản họ đang trả; giá trị còn lại phải được chứng minh bằng hội thoại hoàn thành và lịch học thử, không chỉ bằng việc có chatbot.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời câu hỏi tư vấn ban đầu về học phí, lịch khai giảng, kiểm tra trình độ và đặt lịch học thử vào buổi tối/cuối tuần. |
| 2. Hôm nay ai làm | Hai tư vấn viên ca tối/cuối tuần tại trung tâm. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Đề bài A: 2 × 9.000.000 = 18.000.000 đồng/tháng; lượng yêu cầu giả định 3.000 hội thoại/tháng, trong đó 45% đến 18h–23h và cuối tuần. |
| 4. Ai duyệt khoản đó | Giám đốc/chủ trung tâm cùng người phụ trách ngân sách nhân sự hoặc vận hành. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi có dữ liệu chuẩn về học phí, lịch khai giảng và quy trình kiểm tra trình độ | Sản phẩm nhận | Chỉ trả lời từ bảng thông tin đã được trung tâm duyệt; không suy diễn khi thiếu dữ liệu. |
| Hỏi thông tin ban đầu và đề xuất/đặt lịch học thử | Sản phẩm nhận | Ghi nhận lịch và thông tin tối thiểu theo quy trình đã thống nhất. |
| Khiếu nại, câu hỏi ngoại lệ, tư vấn học thuật sâu, yêu cầu gặp người hoặc trường hợp AI không chắc | Vẫn để người | Chuyển cho tư vấn viên; trung tâm chịu trách nhiệm xử lý ca được chuyển trong biến thể HITL A. |

## Định nghĩa một job

- Một job là: một phiên hội thoại tư vấn được tính hoàn thành khi hệ thống gửi câu trả lời cuối cùng cho câu hỏi thuộc phạm vi đã duyệt, không phát sinh yêu cầu chuyển người và không có tin nhắn tiếp theo cần xử lý trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có; một phiên tư vấn được giải quyết mà không cần nhân viên xử lý là phần việc trung tâm đang mua bằng thời gian ca tối. |
| Đếm tự động được không? Đếm bằng gì? | Có; log phiên hội thoại, dấu thời gian, trạng thái chuyển người và khoảng lặng 24 giờ. |
| Viết thành câu chặt được không? | Có; đạt điều kiện hoàn thành nêu trên thì tính đúng một job, bất kể số lượt gọi mô hình bên trong. |
