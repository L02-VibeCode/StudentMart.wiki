# Product Decisions — Các quyết định sản phẩm

## 1. Cơ sở quyết định

Các quyết định dưới đây sử dụng kết quả khảo sát V1 và đánh giá tại [Evidence Evaluation](Evidence-Evaluation).

Quyết định dựa trên khảo sát được phân biệt với yêu cầu phạm vi đã chốt. Việc một tính năng tiếp tục nằm trong MVP không có nghĩa hiệu quả của tính năng đó đã được kiểm chứng.

## 2. Quyết định từ kết quả nghiên cứu

### D01 — Điều chỉnh trọng tâm vấn đề

**Trạng thái: Revise**

**Căn cứ:** Q9, Q10 và đánh giá A1.

Khảo sát ghi nhận tin bị trôi và liên hệ không được phản hồi, nhưng chưa xác định mức nghiêm trọng hoặc ảnh hưởng đến giao dịch. Đồng thời, Facebook vẫn là kênh chính trong mẫu.

**Quyết định**

Tập trung nghiên cứu việc tìm món đồ và người giao dịch phù hợp trong khu vực thuận tiện. Chưa sử dụng các nhận định “thay thế Facebook” hoặc “giải quyết lừa đảo” làm giá trị đã được chứng minh.

**Thay đổi**

- Project Direction mô tả rõ vấn đề cần kiểm chứng.
- Phỏng vấn bổ sung ưu tiên tình huống giao dịch và hệ quả thực tế.
- Mọi thay đổi lớn về phạm vi dựa trên kết quả điều tra A1.

**Công việc:** [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13), [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3).

### D02 — Thiết kế cho nhu cầu theo thời điểm

**Trạng thái: Revise**

**Căn cứ:** Q4–Q5.

Nhu cầu trong mẫu chủ yếu xuất hiện theo năm hoặc đột xuất; các tình huống nổi bật là nâng cấp thiết bị và chuyển chỗ ở.

**Quyết định**

Ưu tiên khả năng đăng tin, tìm kiếm và liên hệ khi có nhu cầu. Không lấy việc mở app hằng ngày làm giả định sử dụng chính.

**Thay đổi**

- Tuyển pilot theo nhu cầu hiện tại, như đang thanh lý hoặc tìm mua.
- Đánh giá mức hoàn thành tác vụ và quay lại khi có nhu cầu mới.
- Tránh bổ sung tính năng chỉ nhằm tăng số lần mở app.

**Công việc:** [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9), [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26).

### D03 — Ưu tiên nguồn tin công nghệ và gia dụng

**Trạng thái: Revise**

**Căn cứ:** Q6–Q7.

Công nghệ và gia dụng được chọn nhiều ở cả câu hỏi mua và bán. Kết quả chỉ phản ánh mẫu hiện tại.

**Quyết định**

Ưu tiên tìm hiểu và chuẩn bị nguồn tin thuộc hai nhóm này trong pilot. Sách/giáo trình và các danh mục đã chốt vẫn được giữ; chưa mở rộng thêm danh mục chỉ dựa vào một vài lựa chọn khảo sát.

**Thay đổi**

- Kế hoạch tuyển người đăng tập trung trước vào các nhóm hàng có tín hiệu rõ.
- Theo dõi nhu cầu không tìm được tin để điều chỉnh danh mục và nguồn cung.
- Không diễn giải số lựa chọn thành quy mô thị trường.

**Công việc:** [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9).

### D04 — Giữ giao dịch gần và tự hẹn gặp

**Trạng thái: Keep**

**Căn cứ:** Q18–Q19 và đánh giá A3.

**Quyết định**

Tiếp tục thử nghiệm luồng tìm tin → liên hệ → tự hẹn gặp, kiểm tra hàng và thanh toán hoặc trao đổi ngoài ứng dụng.

**Thay đổi và giới hạn**

- Tin đăng có khu vực giao dịch rõ ràng.
- Tìm kiếm hỗ trợ lọc khu vực trong Làng Đại học ĐHQG TP.HCM.
- Chọn khu vực thủ công; chưa yêu cầu GPS.
- Theo dõi trở ngại theo loại hàng và giá trị món đồ, không mặc định mọi giao dịch đều phù hợp.

**Công việc:** [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7).

### D05 — Giới hạn rõ ý nghĩa của verify

**Trạng thái: Revise**

**Căn cứ:** Hạn chế của Q17 và đánh giá A2.

**Quyết định**

Giữ xác thực email trường tùy chọn theo phạm vi đã chốt. Nhãn verify chỉ xác nhận quyền truy cập email trường được hỗ trợ tại thời điểm xác thực.

**Thay đổi**

- Bỏ thông điệp “100% sinh viên thật” hoặc bảo đảm giao dịch an toàn.
- Tài khoản chưa verify vẫn được đăng tin và chat.
- Kiểm tra riêng cách hiểu nhãn và mức sẵn sàng xác thực.
- Điều kiện OTP nhanh trong khảo sát được xem là phản hồi về sự thuận tiện, chưa chuyển thành cam kết hoàn tất dưới 30 giây.

**Công việc:** [TASK-10](https://github.com/L02-VibeCode/StudentMart/issues/11), [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13), [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19).

### D06 — Chuẩn bị nguồn cung trước khi mở rộng pilot

**Trạng thái: Revise**

**Căn cứ:** Q20 và đánh giá A4–A5.

**Quyết định**

Tổ chức pilot trong một cụm trường/KTX/khu trọ, có người đăng và người đang tìm mua thật. Chuẩn bị nguồn tin phù hợp trước khi tuyển người dùng rộng hơn.

**Thay đổi**

- Lập danh sách người tham gia và nhu cầu hiện tại.
- Chỉ sử dụng tin thật với sự đồng ý của chủ tin làm nguồn cung pilot.
- Ghi nhận cả lý do từ chối cài app hoặc bỏ dở.
- Không dùng số tin đăng để tự kết luận rủi ro cold-start đã được giải quyết.

**Công việc:** [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9), [TASK-09](https://github.com/L02-VibeCode/StudentMart/issues/10), [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26).

### D07 — Chưa mở rộng tính năng từ phản hồi chưa được đối chiếu

**Trạng thái: Investigate further**

**Căn cứ:** Chưa có câu trả lời gốc Q21–Q22.

**Quyết định**

Chưa đưa Rating/Review hoặc tính năng mở rộng vào MVP với lý do “được đề xuất nhiều nhất”. Các đề xuất cần được kiểm tra nguồn, bối cảnh sử dụng và mức liên quan đến vấn đề ưu tiên.

**Thay đổi**

- Bổ sung phản hồi mở gốc trước khi xếp hạng chủ đề.
- Phân biệt mong muốn tính năng với vấn đề thực tế.
- Giữ phạm vi hiện tại cho đến khi có căn cứ điều chỉnh.

**Công việc:** [TASK-01](https://github.com/L02-VibeCode/StudentMart/issues/2), [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3).

## 3. Các yêu cầu phạm vi tiếp tục được giữ

Các nội dung sau là lựa chọn thiết kế và phạm vi đã thống nhất, chưa phải kết quả được khảo sát xác nhận đầy đủ.

| Nội dung | Phạm vi hiện tại | Điều cần kiểm chứng |
|---|---|---|
| Địa bàn | Làng Đại học ĐHQG TP.HCM; pilot tại một cụm nhỏ. | Khả năng tuyển đủ người và nguồn tin phù hợp. |
| Loại tin | Bán, tìm mua và trao đổi. | Nhu cầu sử dụng riêng tin tìm mua và trao đổi. |
| Vai trò ứng dụng | Kết nối người dùng; giao dịch ngoài ứng dụng. | Khả năng hoàn thành chuỗi tìm kiếm, liên hệ và tự thỏa thuận. |
| Verify | Email trường tùy chọn. | Cách hiểu nhãn và giá trị khi quyết định liên hệ. |
| Chat và push | Chat theo tin; push tin nhắn có trong MVP đầu tiên. | Độ tin cậy kỹ thuật và hiệu quả đối với việc tiếp tục hội thoại. |
| Báo cáo/chặn | Có báo cáo, chặn và quản trị tối thiểu. | Tình huống sử dụng và khả năng xử lý trong pilot. |
| Ngoài MVP | Thanh toán/giữ tiền, giao vận, GPS thời gian thực, AI và hệ thống đánh giá phức tạp. | Chỉ xem xét lại khi có nhu cầu và nguồn lực phù hợp. |

Push là yêu cầu của phiên bản đầu tiên. Q15 về tốc độ phản hồi chỉ cung cấp bối cảnh; chưa chứng minh push sẽ làm người dùng trả lời nhanh hơn.

## 4. Cập nhật tài liệu và công việc

Các quyết định được phản ánh vào:

| Tài liệu | Nội dung cần đồng bộ |
|---|---|
| Project Direction | Vấn đề ưu tiên và giới hạn của giá trị dự kiến. |
| Business Canvas | Nhu cầu theo thời điểm, nhóm hàng ưu tiên, rào cản nguồn cung và chỉ số phù hợp. |
| MVP Scope | Verify tùy chọn, push bắt buộc, phạm vi địa lý và các chức năng chưa mở rộng. |
| User Stories / Critical User Flows | Quyền sử dụng khi chưa verify, lọc khu vực, chat và giao dịch ngoài ứng dụng. |
| Project Plan / Project Board | Nghiên cứu A1, chuẩn bị nguồn tin và công việc đo lường. |
| Traceability | Nguồn khảo sát → đánh giá giả định → quyết định → yêu cầu và Issue liên quan. |

Các cập nhật tài liệu được theo dõi tại [TASK-02 — Cập nhật đánh giá bằng chứng và quyết định](https://github.com/L02-VibeCode/StudentMart/issues/3) và [TASK-14 — Hoàn thiện Organization Wiki Board và liên kết](https://github.com/L02-VibeCode/StudentMart/issues/15).

---

[Evidence Evaluation](Evidence-Evaluation) · [MVP Scope](MVP-Scope) · [Project Plan](Project-Plan) · [Traceability](Traceability)