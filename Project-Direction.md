# Project Direction — Định hướng dự án

## 1. Tổng quan

StudentMart là ứng dụng di động kết nối sinh viên mua, bán và trao đổi đồ đã qua sử dụng trong Làng Đại học ĐHQG TP.HCM.

Sản phẩm tổ chức tin đăng theo nhu cầu, danh mục và khu vực giao dịch, giúp người dùng tìm lựa chọn phù hợp và liên hệ trực tiếp với chủ tin. Hai bên tự thỏa thuận, kiểm tra hàng và thanh toán hoặc trao đổi ngoài ứng dụng.

StudentMart hoạt động theo mô hình **C2C**, không sở hữu hàng hóa và không đóng vai trò người bán.

## 2. Vấn đề trọng tâm

**Khi phát sinh nhu cầu mua hoặc bán đồ cũ, sinh viên có thể mất công tìm tin, kiểm tra thông tin và xác định người giao dịch phù hợp trong khu vực thuận tiện.**

Các khó khăn được ghi nhận trong khảo sát V1 gồm tin đăng bị trôi, liên hệ không được phản hồi và hàng không đúng mô tả. Tuy nhiên, chưa xác định được mức độ ảnh hưởng của các vấn đề này đến việc hoàn thành giao dịch.

| Kết quả khảo sát | Hàm ý đối với định hướng |
|---|---|
| Q9: 9/11 chọn group Facebook làm kênh mua/bán chính. | Sản phẩm phải tạo thêm giá trị so với thói quen và cộng đồng đã có. |
| Q10: 4/11 chọn tin bị trôi; 4/11 chọn hỏi rồi không phản hồi. | Cần tìm hiểu khả năng cải thiện việc tìm tin và duy trì trao đổi. |
| Q4: 6/11 có nhu cầu khoảng mỗi năm; 3/11 rất hiếm; 2/11 mỗi học kỳ. | Ưu tiên hoàn thành nhu cầu khi phát sinh, không mặc định người dùng mở app hằng ngày. |
| Q20: 5/11 lo ứng dụng mới ít tin đăng. | Nguồn cung phù hợp là điều kiện quan trọng khi tổ chức pilot. |

Khảo sát có 13 phản hồi sàng lọc và 11 người tiếp tục. Kết quả mang tính khám phá ban đầu, chưa chứng minh sinh viên sẽ chuyển sang StudentMart.

## 3. Người dùng mục tiêu

| Đối tượng | Mục tiêu | Bối cảnh sử dụng |
|---|---|---|
| Sinh viên cần bán | Thanh lý món đồ không còn sử dụng và tìm người quan tâm trong khu vực thuận tiện. | Nâng cấp thiết bị, chuyển trọ, trả KTX hoặc dọn đồ. |
| Sinh viên cần mua | Tìm món đồ đáp ứng nhu cầu, ngân sách và điều kiện đi xem/nhận hàng. | Bổ sung thiết bị, giáo trình hoặc đồ dùng sinh hoạt. |
| Sinh viên đăng tìm mua | Công khai nhu cầu khi chưa tìm được tin phù hợp. | Cần một loại thiết bị, phiên bản sách hoặc món đồ cụ thể. |
| Sinh viên muốn trao đổi | Tìm người có nhu cầu đổi phù hợp với món đang có. | Thay đổi nhu cầu sử dụng sách, thiết bị hoặc đồ dùng. |

Một tài khoản có thể thực hiện tất cả các hoạt động trên. Người mua và người bán không phải hai loại tài khoản cố định.

Quản trị viên là vai trò vận hành, phụ trách xem xét báo cáo và xử lý nội dung hoặc tài khoản vi phạm.

Nhu cầu sử dụng riêng tin tìm mua và trao đổi chưa được khảo sát xác nhận trực tiếp. Hai loại tin được giữ ở mức tối giản, sử dụng chung cơ chế đăng tin, tìm kiếm và chat.

## 4. Bối cảnh sử dụng

Hoạt động có thể bắt đầu ngay tại nơi đang có món đồ: chụp ảnh ở phòng trọ, lưu nội dung để đăng sau hoặc trả lời khi có người quan tâm.

Người tìm đồ cần xem thông tin trong các phiên sử dụng ngắn và có thể quay lại hội thoại khi đi gặp. Ứng dụng cần hỗ trợ gián đoạn, lỗi mạng và việc từ chối quyền thông báo.

Khảo sát Q13 ghi nhận 6/11 người chụp ảnh rồi đăng ngay và 3/11 lưu ảnh để đăng sau. Đây là căn cứ ban đầu cho luồng chụp/chọn ảnh và bản nháp, chưa chứng minh ứng dụng cài đặt vượt trội hơn mobile web.

## 5. Các phương án hiện tại

Những lựa chọn liên quan gồm:

- Group Facebook của trường hoặc KTX.
- Facebook Marketplace.
- Chợ Tốt.
- Zalo và nhóm lớp.
- Hỏi trực tiếp bạn bè hoặc nhờ giới thiệu.

Các phương án này đã hỗ trợ tìm tin và liên hệ, đồng thời có lợi thế về thói quen hoặc quan hệ sẵn có. StudentMart cần kiểm chứng lợi ích bổ sung trong một nhu cầu cụ thể thay vì mặc định mọi kênh hiện tại đều không đáp ứng tốt.

Phân tích chi tiết tại [Existing Solutions and Alternatives](Existing-Solutions-and-Alternatives).

## 6. Hướng giải pháp

StudentMart tập trung vào một chuỗi giá trị:

**Đăng tin → tìm/lọc → xem chi tiết → liên hệ → tự giao dịch trực tiếp → cập nhật trạng thái tin.**

Các thành phần chính:

- Tin Bán/Tìm mua/Trao đổi có thông tin phù hợp với từng loại.
- Tìm kiếm và lọc theo danh mục, khu vực, loại tin và giá khi áp dụng.
- Hồ sơ chủ tin và trạng thái tin rõ ràng.
- Chat văn bản gắn với tin đăng.
- Push tin nhắn trong MVP đầu tiên.
- Xác thực email trường tùy chọn.
- Báo cáo, chặn và quản trị tối thiểu.

**Giá trị đề xuất cần kiểm chứng:** giúp sinh viên tìm tin phù hợp và kết nối với người giao dịch trong khu vực thuận tiện, với thông tin đủ rõ để chủ động quyết định liên hệ.

## 7. Phạm vi và giới hạn

| Nội dung | Định hướng |
|---|---|
| Địa bàn | Làng Đại học ĐHQG TP.HCM; pilot tại một cụm trường/KTX/khu trọ. |
| Nguồn hàng ban đầu | Ưu tiên tiếp cận tin công nghệ/phụ kiện và gia dụng theo tín hiệu khảo sát; vẫn giữ sách/giáo trình. |
| Xác thực | Chức năng verify email trường có trong MVP; người dùng được bỏ qua và vẫn đăng tin, chat. |
| Ý nghĩa nhãn verify | Xác nhận quyền truy cập email trường được hỗ trợ tại thời điểm xác thực; không bảo đảm danh tính sinh viên hiện tại, chất lượng hàng hoặc sự trung thực. |
| Thông báo | Push tin nhắn bắt buộc được triển khai; quyền nhận thông báo do người dùng lựa chọn. |
| Khu vực giao dịch | Chọn thủ công; không bắt buộc GPS hoặc theo dõi vị trí. |
| Giao dịch | Hai bên tự thỏa thuận, gặp, kiểm tra hàng và thanh toán hoặc đổi đồ. |
| Ngoài phạm vi | Giỏ hàng, thanh toán/giữ tiền trung gian, giao vận, ghép trao đổi tự động và hệ thống đánh giá phức tạp. |

## 8. Điều cần kiểm chứng tiếp

A1 là giả định ưu tiên: khó khăn tìm tin và người giao dịch phù hợp có đủ đáng kể để cần một giải pháp bổ sung hay không.

Hướng sản phẩm có thể thay đổi khi:

- Khó khăn thực tế tập trung vào một nhóm hàng hoặc tình huống hẹp hơn.
- Các kênh hiện tại đã đáp ứng tốt và lợi ích bổ sung chưa đủ rõ.
- Người dùng không đánh giá cao verify hoặc hiểu sai ý nghĩa nhãn.
- Không tuyển được nguồn tin và người có nhu cầu trong cùng khu vực.
- Có tin phù hợp nhưng người dùng vẫn không muốn thử ứng dụng.

Tiến độ sản phẩm được đánh giá qua khả năng hoàn thành tác vụ và phản hồi thực tế, không chỉ qua số chức năng được triển khai.

---

[Mobile Product Rationale](Mobile-Product-Rationale) · [Critical Assumptions](Critical-Assumptions) · [User and Market Research](User-and-Market-Research) · [MVP Scope](MVP-Scope)