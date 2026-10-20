## Những điều nhóm cần làm rõ
StudentMart hướng đến việc hỗ trợ sinh viên trong Làng Đại học ĐHQG TP.HCM mua, bán và trao đổi đồ cũ. Tuy nhiên, có nhu cầu mua bán đồ cũ chưa đồng nghĩa với việc sinh viên cần thêm một ứng dụng mới.

Facebook Group, Marketplace và Chợ Tốt đã là những lựa chọn quen thuộc. Trước khi phát triển sản phẩm, nhóm cần hiểu các kênh này đang đáp ứng tốt điều gì, còn khó khăn nào đáng giải quyết và StudentMart có thể tạo thêm giá trị ở đâu.

## Các giả định quan trọng
Nhóm sử dụng khảo sát sàng lọc và hành vi tự báo cáo để kiểm chứng ba giả định dưới đây. Toàn bộ câu hỏi được thu thập thông qua [Google Form khảo sát](https://forms.gle/sPy4KpHRhiewLGqE6).

Khảo sát V1, ký hiệu SV1, ghi nhận 13 phản hồi sàng lọc và 11 người
tiếp tục trả lời. Kết quả được sử dụng để đánh giá năm giả định A1–A5,
trong đó A1 được ưu tiên nghiên cứu bổ sung.

Các câu hỏi được tham chiếu theo mã SV1-Q01 đến SV1-Q22; câu sàng lọc
được ký hiệu SV1-SCR. Quyết định D01–D07 được trình bày tại
[Product Decisions](Product-Decisions), với căn cứ và giới hạn riêng.

| Mã | Giả định cần kiểm chứng | Ảnh hưởng đến sản phẩm |
|---|---|---|
| A1 | Sinh viên gặp khó khăn đáng kể khi tìm món đồ hoặc người giao dịch phù hợp ở khu vực thuận tiện trên các kênh hiện tại. | Quyết định vấn đề cốt lõi, đối tượng ưu tiên và giá trị khác biệt của StudentMart. |
| A2 | Xác thực email trường tùy chọn cung cấp thông tin hữu ích khi lựa chọn người giao dịch. | Quyết định cách triển khai xác thực và hiển thị nhãn verify. |
| A3 | Khoảng cách gần và hình thức tự hẹn gặp phù hợp với nhu cầu giao dịch đồ cũ của sinh viên. | Quyết định phạm vi phục vụ, bộ lọc khu vực và luồng thỏa thuận giao dịch. |
| A4 | Nguồn tin phù hợp có thể tạo động lực dùng thử StudentMart dù người dùng đã quen với Facebook hoặc Chợ Tốt. | Quyết định cách chuẩn bị nguồn cung và tổ chức pilot. |
| A5 | Có thể tuyển được người có nhu cầu và tin đăng thật trong một cộng đồng sinh viên nhỏ. | Quyết định quy mô, địa bàn và tính khả thi của pilot. |

## 2. Căn cứ từ khảo sát V1

Khảo sát ghi nhận **13 phản hồi sàng lọc và 11 người tiếp tục trả lời**. Các kết quả liên quan đến giả định sản phẩm gồm:

| Câu hỏi | Kết quả | Nhận định |
|---|---|---|
| Q4 — Tần suất nhu cầu | 6/11 khoảng mỗi năm; 3/11 rất hiếm; 2/11 mỗi học kỳ; không có lựa chọn hàng tháng. | Nhu cầu chủ yếu xuất hiện theo thời điểm, chưa hỗ trợ giả định sử dụng thường xuyên. |
| Q9 — Kênh mua/bán chính | 9/11 chọn group Facebook; Marketplace và Chợ Tốt mỗi kênh 1/11. | Kênh hiện tại đã hình thành thói quen; sản phẩm mới cần có lợi ích bổ sung rõ ràng. |
| Q10 — Khó khăn khi bán | 4/11 chọn tin bị trôi; 4/11 chọn hỏi rồi không phản hồi. | Có khó khăn được ghi nhận, nhưng chưa xác định mức độ ảnh hưởng đến giao dịch. |
| Q17 — Chấp nhận OTP email trường | 7/11 sẵn lòng; 3/11 chấp nhận nếu thao tác nhanh; 1/11 không muốn. | Có tín hiệu chấp nhận thao tác. Tuy nhiên, cách hỏi hứa “100% sinh viên thật” có thể làm tăng mức đồng ý. |
| Q18 — Đánh đổi giá và khoảng cách | 7/11 chọn món đồ ở gần hơn. | Gợi ý giá trị của sự thuận tiện; chưa chứng minh lựa chọn trong giao dịch thực tế. |
| Q20 — Rào cản cài app | 5/11 lo ít tin; 2/11 thấy Facebook đã đủ; 2/11 ngại tải vì đầy bộ nhớ; 2/11 ít có nhu cầu. | Nguồn cung, thói quen sử dụng và tần suất nhu cầu đều ảnh hưởng đến khả năng dùng thử. |

Q10 là câu nhiều lựa chọn; không cộng các số đếm để suy ra tổng số người gặp khó khăn. Mẫu khảo sát tập trung vào sinh viên năm 3–4, chưa xác minh đầy đủ phạm vi địa lý và chưa phản ánh hành vi sử dụng StudentMart.

## 3. Giả định ưu tiên kiểm chứng

**A1 được lựa chọn để điều tra trước:**

> Sinh viên trong Làng Đại học ĐHQG TP.HCM gặp khó khăn đáng kể khi tìm món đồ hoặc người giao dịch phù hợp ở khu vực thuận tiện trên các kênh hiện tại; khó khăn đó làm phát sinh công sức tìm kiếm, thay đổi phương án hoặc bỏ dở giao dịch.

“Khó khăn đáng kể” được nhận diện qua tình huống cụ thể và hệ quả:

- Phải tìm kiếm hoặc đăng lại trên nhiều kênh.
- Phải liên hệ nhiều tin không còn phù hợp.
- Không tìm được người giao dịch trong khu vực thuận tiện.
- Phải thay đổi lựa chọn hoặc bỏ dở nhu cầu mua/bán.

Các nhận xét chung về sự bất tiện hoặc mức độ yêu thích ý tưởng chưa đủ để xác nhận A1.

### Lý do ưu tiên

A1 quyết định sự cần thiết của sản phẩm. Nếu sinh viên có thể hoàn thành giao dịch thuận lợi bằng các kênh hiện tại, việc bổ sung chức năng đăng tin, tìm kiếm và chat chưa tạo ra khác biệt đủ rõ.

Khảo sát V1 mới xác định được một số biểu hiện của vấn đề, chưa giải thích nguyên nhân, mức độ mất công và cách người dùng khắc phục. Đây là khoảng trống cần làm rõ trước khi quyết định phạm vi giải pháp.

## 4. Tác động của kết quả kiểm chứng

| Kết quả | Hướng điều chỉnh sản phẩm |
|---|---|
| Khó khăn chủ yếu nằm ở việc tìm tin và xác định khu vực phù hợp. | Ưu tiên tin có cấu trúc, tìm kiếm và bộ lọc khu vực. |
| Khó khăn tập trung ở một loại hàng hoặc tình huống như chuyển trọ. | Thu hẹp đối tượng, danh mục và phạm vi pilot. |
| Vấn đề chủ yếu liên quan đến chất lượng hàng hoặc thương lượng. | Điều chỉnh vấn đề ưu tiên; đánh giá lại vai trò của bộ lọc và xác thực. |
| Kênh hiện tại đáp ứng tốt, ít phát sinh bất tiện đáng kể. | Xem xét lại giá trị khác biệt hoặc lựa chọn một nhu cầu cụ thể hơn. |
| Chưa có đủ tình huống để kết luận. | Bổ sung nghiên cứu theo đúng khoảng trống còn lại. |

A2–A5 tiếp tục được theo dõi trong các bước nghiên cứu sau. Việc giữ verify tùy chọn và push tin nhắn trong MVP là quyết định phạm vi; hiệu quả của các tính năng này chưa được xác nhận từ khảo sát V1.

---

[Evidence Plan](Evidence-Plan) · [User and Market Research](User-and-Market-Research) · [Evidence Evaluation](Evidence-Evaluation)