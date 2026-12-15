# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Công thức và nguồn đầu vào nằm trong [`3-cost-price.xlsx`](3-cost-price.xlsx), các tab `cost` và `price`.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.820,66đ (≈ 1.821đ) | cost, B40 |
| Giá sàn (3 ×) | 5.461,99đ (≈ 5.462đ) mỗi hội thoại hoàn thành | price, B24 |
| Giá trần (theo nhân công) | 6.000đ mỗi hội thoại; 12.600.000đ/tháng tại 2.100 hội thoại | price, B30/B29 |
| Giá bán đề xuất | 6.000đ mỗi hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 69,66% (≈ 69,7%) | price, B21 |
| Ngưỡng sống còn | containment ≥ 53,10%; eval giả định hiện tại 70,0%, cao hơn 16,90 điểm % | price, B34/B33 |

## Số đi kèm và phép tính

- Chi phí AI một hội thoại không cache: 0,0500 USD; có cache: 0,0258 USD; tiết kiệm 48,4%. Có cache: 4.000 token được ghi một lần, đọc lại ở 7 lượt còn lại; mỗi lượt thêm 1.000 token đầu vào mới và 250 token đầu ra.
- 3.000 hội thoại thử/tháng × 70% containment = 2.100 hội thoại hoàn thành. Tổng chi phí tháng 3.823.392đ gồm API 2.012.400đ + retry 160.992đ + hạ tầng 1.200.000đ + QA 450.000đ + chuyển người 0đ ở biến thể A.
- Nếu chia cho hội thoại thử thì ra 1.274,46đ; đó không phải giá vốn của job khách nhận được. Chia đúng cho 2.100 job hoàn thành ra 1.820,66đ.
- Trần nhân công: 18.000.000đ/tháng × 50–70% = 9.000.000–12.600.000đ. Trần giá trị tham khảo: 180 lịch × 30% đăng ký × 6.000.000đ/học phí = 324.000.000đ giá trị gộp; 10–25% là 32.400.000–81.000.000đ. Chọn trần nhân công vì 18 triệu tiền trực ca hiện tại dễ kiểm tra hơn giá trị học phí quy gán cho chatbot.
- Mức giá 6.000đ nằm trên sàn 5.461,99đ và bằng trần đã chọn theo nhân công (12.600.000đ ÷ 2.100 hội thoại). Doanh thu mô hình 12.600.000đ/tháng, chi phí 3.823.392đ, lãi gộp 8.776.608đ.

## Biến thể HITL

- Chọn: A, khớp cost!B31.
- Lý do: Trung tâm tự tiếp nhận 900 ca không đạt containment; startup chịu 5% QA nội bộ. Nếu startup nhận luôn ca chuyển (B), 900 × 6 phút × 60.000đ/giờ = 5.400.000đ/tháng chi phí bổ sung, cần định giá lại dịch vụ trọn gói.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công là 9–12,6 triệu/tháng; theo giá trị lịch học thử là 32,4–81 triệu/tháng. Dùng mức cao theo nhân công 12,6 triệu/tháng vì khoản 18 triệu nhân sự hiện tại là mốc bên mua có thể tự xác nhận; không lấy doanh thu khóa học giả định làm giá trị do AI trực tiếp tạo ra.

## Ngưỡng sống còn

- Với giá 6.000đ/job, 3.000 job thử/tháng và chi phí vận hành 3.823.392đ/tháng, containment cần ít nhất 53,1% để đạt biên lãi gộp 60%; giả định eval 70% cao hơn ngưỡng 16,9 điểm phần trăm. Nếu containment giảm, trước hết giảm lỗi để nâng tỷ lệ hoàn thành; kiểm tra lại giá API, phí tin nhắn Zalo và chi phí QA trước khi mở rộng.

## Giới hạn mô hình

Toàn bộ số lượng, giá mô hình, retry, nhân công, hạ tầng và eval là số tình huống của Đề bài A, không phải chi phí đo được trong hệ thống thật. Phí tin nhắn ngoài gói của nền tảng (nếu phát sinh) chưa được tách riêng khỏi giả định hạ tầng 1,2 triệu/tháng; cần đo số tin tính phí và cập nhật trước pilot thương mại.
