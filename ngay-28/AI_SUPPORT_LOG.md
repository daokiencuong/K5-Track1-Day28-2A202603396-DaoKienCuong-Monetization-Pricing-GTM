# Nhật ký hỗ trợ AI

AI được dùng để phản biện phép tính và lập luận. Quyết định cuối cùng do người nộp chịu trách nhiệm; các số trong mô hình được đối chiếu với công thức và đầu vào của Đề bài A.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| CFO: kiểm tra token math, cache và mẫu số job hoàn thành | Lần tính đầu nêu 0,0263 USD/job; khi cộng lại 5.000 + 2.800 + 8.000 + 10.000 token-đơn-vị, kết quả đúng là 0,0258 USD/job; tiết kiệm cache 48,4%. Chi phí tháng 3.823.392đ chia cho 2.100 job hoàn thành = 1.820,66đ/job. | Chấp nhận | Đã sửa số tính nháp sau khi đối chiếu các thành phần trong công thức workbook; file giữ công thức và giá trị lưu để script kiểm. |
| CFO/GTM: phản biện lựa chọn kênh và mức chia 30% | Sales-led có ngân sách CAC 105.319.296đ, gấp 4,21 lần chi phí bán hàng 25 triệu; nếu chọn EduManager, biên sau chia 30% còn 56,6%. | Chấp nhận | Sales-led phù hợp hơn mục tiêu biên gộp 60%; vẫn cần kiểm chứng CAC thật và chu kỳ bán trong pilot. |
| IT/security: soạn trả lời việc dùng dữ liệu huấn luyện và khôi phục khi đóng dịch vụ | Có thể hứa dữ liệu không dùng huấn luyện và xuất CSV/JSON, xóa sau 30 ngày. | Từ chối | Chưa biết nhà cung cấp mô hình, vùng lưu trữ, chính sách retention/backup hay hợp đồng; chỉ ghi đây là chính sách đề xuất và điều kiện phải xác minh trước pilot. |
| Nhà đầu tư/CFO: diễn giải chênh lệch 18 triệu nhân sự so với 12,6 triệu phí dịch vụ | Có thể nêu 5,4 triệu đồng tiết kiệm mỗi tháng. | Từ chối | Hai tư vấn viên vẫn xử lý 900 ca chuyển theo giả định; 5,4 triệu mới là chênh lệch ngân sách danh nghĩa, chưa tính đầy đủ chi phí nhân sự còn lại nên không gọi là tiết kiệm ròng. |
