# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Trả lời theo tình huống giả định của bài A; không coi chính sách dự kiến là bằng chứng đã triển khai.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

AI chỉ được trả lời câu hỏi trong phạm vi học phí, lịch khai giảng, kiểm tra trình độ và đặt lịch học thử bằng nội dung trung tâm đã duyệt. Nếu thiếu dữ liệu, mâu thuẫn hoặc độ tin cậy thấp, hệ thống phải nói chưa có thông tin và chuyển cho tư vấn viên; không tự suy đoán học phí/lịch, cam kết đầu ra hay đưa lời khuyên ngoài phạm vi. Trung tâm duyệt nguồn thông tin, có quyền dừng bot và sửa câu trả lời; hiện chưa có báo cáo eval thật đính kèm nên chưa thể cam kết tỷ lệ chính xác thương mại.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Hội thoại có thể chứa tên/số liên hệ phụ huynh, câu hỏi về lịch học, trình độ và lịch hẹn. Đề bài chưa xác định nhà cung cấp mô hình, cấu hình lưu trữ hay điều khoản xử lý dữ liệu, vì vậy hiện chưa thể xác nhận dữ liệu không được dùng huấn luyện hoặc công bố thời hạn lưu. Chính sách đề xuất trước pilot: chỉ thu trường dữ liệu tối thiểu để tư vấn/đặt lịch; loại dữ liệu nhận diện khỏi log dùng cho QA; cấu hình nhà cung cấp không dùng dữ liệu khách để huấn luyện; ký DPA và xác minh thời gian lưu/xóa trước khi đưa dữ liệu thật vào.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Hiện chưa có kiến trúc lưu trữ/khôi phục đã được kiểm chứng nên chưa thể cam kết dữ liệu đang ở vùng nào hoặc có thể xuất ngay. Điều khoản pilot đề xuất: trung tâm là chủ dữ liệu; xuất hội thoại và lịch hẹn dạng CSV/JSON khi yêu cầu; khi chấm dứt, cung cấp cửa sổ 30 ngày để tải bản xuất rồi xóa dữ liệu vận hành và xác nhận lịch xóa bản sao lưu. Chỉ ký cam kết sau khi nhà cung cấp hạ tầng xác nhận thời hạn và quy trình xóa/khôi phục.

## Bộ bằng chứng

Trạng thái dưới đây phản ánh file có trong repo Day 28 hiện tại, không khẳng định tài liệu không tồn tại ở workspace khác.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có trong repo này | Phụ trách QA/AI: đính kèm tập kiểm thử, mẫu số, accuracy theo nhóm câu hỏi và quy tắc handoff; hoàn thành 22/12/2026. 70% containment hiện chỉ là giả định Đề bài A. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có trong repo này | Phụ trách sản phẩm + đại diện trung tâm: lập ma trận lỗi, người duyệt nội dung, xử lý khiếu nại và nút dừng bot; hoàn thành 23/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có trong repo này | Phụ trách kỹ thuật: viết runbook rollback, ngưỡng tạm dừng và cách khôi phục hội thoại; hoàn thành 24/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có (mô hình tình huống) | Workbook có 4 lớp chi phí, 1.821đ/job hoàn thành, biên gộp 69,7% và ngưỡng containment 53,1%; chưa có hóa đơn hạ tầng/API hoặc phí tin nhắn thực tế. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có trong repo này | Phụ trách vận hành: đính kèm dashboard thật với containment, handoff, đặt lịch, khiếu nại và cảnh báo sớm; hoàn thành 30/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có (bản mẫu giả định ở dưới) | Mẫu báo cáo tháng dùng số tình huống Đề bài A; cần thay bằng log pilot trước khi gửi khách. |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---:|---|
| Hội thoại được AI tự xử lý xong | 2.100/3.000 (70%, giả định) | Thể hiện lượng câu hỏi ngoài giờ được xử lý mà không cần nhân viên vào phiên đó. |
| Ca chuyển tư vấn viên | 900/3.000 (30%, giả định) | Cho biết phần việc còn lại và nhân lực trung tâm vẫn phải bố trí. |
| Lịch học thử được đặt | 180 (giả định) | Gắn với phễu tuyển sinh; không quy toàn bộ 54 lượt đăng ký khóa giả định cho chatbot. |
| Phí dịch vụ mô hình | 12.600.000đ/tháng | So với 18 triệu đồng tiền hai tư vấn viên theo đề; chênh 5,4 triệu là so sánh ngân sách danh nghĩa, chưa phải khoản tiết kiệm ròng vì nhân sự vẫn xử lý ca chuyển. |
