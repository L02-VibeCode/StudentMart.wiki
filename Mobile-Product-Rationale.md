# Mobile Product Rationale — Lý do chọn ứng dụng di động

## 1. Vì sao StudentMart phù hợp với mobile?

StudentMart hỗ trợ sinh viên mua bán, tìm mua và trao đổi đồ cũ trong Làng Đại học ĐHQG TP.HCM. Nhóm lựa chọn ứng dụng di động vì chuỗi nhiệm vụ dự kiến gắn với món đồ và bối cảnh di chuyển: chụp ảnh tại phòng trọ hoặc ký túc xá, đăng tin, tìm sản phẩm trong thời gian rảnh và tiếp tục trao đổi trước khi gặp trực tiếp.

Giá trị dự kiến của mobile là giúp người dùng thực hiện chuỗi nhiệm vụ này trên cùng một thiết bị cá nhân:

**Chụp ảnh → Đăng tin → Tìm kiếm → Liên hệ → Xem lại thông tin khi gặp.**

Tuy nhiên, sự phù hợp của thiết bị chưa đủ chứng minh sinh viên sẽ cài một ứng dụng mới. Nhóm cần kiểm chứng lợi ích này so với website và các kênh người dùng đang sử dụng.

## 2. Liên hệ nhiệm vụ, bối cảnh và khả năng của mobile

| Nhiệm vụ | Bối cảnh dự kiến | Mobile hỗ trợ thế nào? | Lựa chọn trong MVP |
|---|---|---|---|
| Đăng bán hoặc trao đổi món đồ | Người dùng ở phòng trọ/KTX và có món đồ bên cạnh | Chụp ảnh, nhập thông tin và đăng tin trên cùng thiết bị | Biểu mẫu ngắn; hỗ trợ camera và chọn ảnh có sẵn |
| Đăng tìm mua, duyệt và tìm tin | Người dùng tranh thủ thời gian giữa lịch học và sinh hoạt | Tiếp cận nhanh danh sách, bộ lọc và chi tiết tin | Tìm theo từ khóa, loại tin, danh mục, giá và khu vực |
| Chọn khu vực giao dịch | Hai bên muốn gặp tại nơi thuận tiện trong Làng Đại học | Gắn tin với bối cảnh địa điểm quen thuộc | Chọn khu vực thủ công; không bắt buộc GPS hoặc công khai vị trí chính xác |
| Tiếp tục trao đổi | Người dùng không liên tục mở ứng dụng khi chờ phản hồi | Push notification giúp nhận biết tin nhắn mới và quay lại hội thoại | **Push notification cho tin nhắn có trong phiên bản đầu**, kèm hộp thư và trạng thái chưa đọc |
| Xem lại thông tin trước buổi gặp | Người dùng đang di chuyển hoặc chuẩn bị kiểm tra món đồ | Mang theo thông tin tin đăng và hội thoại trên thiết bị cá nhân | Truy cập lại tin và chat; hai bên tự thỏa thuận việc gặp |
| Soạn tin khi mạng gián đoạn | Kết nối chập chờn trong lúc nhập nội dung hoặc tải ảnh | Lưu tạm nội dung để tiếp tục thao tác | Giữ bản nháp, báo lỗi và cho thử lại; chỉ báo đăng thành công sau xác nhận từ máy chủ |

Các bối cảnh trên là giả thuyết sản phẩm cần kiểm tra bằng nghiên cứu người dùng. Nhóm không giả định sinh viên mua bán đồ cũ hằng ngày; các phiên tương tác có thể tập trung trong thời gian có nhu cầu tìm đồ, thanh lý hoặc đang trao đổi.

## 3. Giới hạn của mobile và cách xử lý

| Giới hạn | Cách xử lý trong MVP |
|---|---|
| Cài ứng dụng và tạo tài khoản làm tăng công sức ban đầu | Giữ luồng tham gia ngắn; xác thực email trường là tùy chọn; nghiên cứu mức sẵn sàng cài app |
| Người dùng có thể từ chối quyền camera | Cho phép chọn ảnh có sẵn; không chặn toàn bộ ứng dụng |
| Người dùng có thể từ chối quyền nhận thông báo | Chat và hộp thư vẫn hoạt động; hiển thị tin chưa đọc khi mở ứng dụng |
| Push notification có thể chậm hoặc không đến | Không dùng push làm nguồn dữ liệu duy nhất; tin nhắn được lưu và đọc lại trong hội thoại |
| Màn hình nhỏ và thao tác dễ bị gián đoạn | Ưu tiên thông tin chính, biểu mẫu ngắn và lưu bản nháp |
| Kết nối không ổn định | Phân biệt đang gửi, gửi thành công và gửi lỗi; thử lại không tạo tin trùng |
| Thông tin vị trí và nội dung cá nhân cần được bảo vệ | Chỉ chọn khu vực trong phạm vi phục vụ; nội dung push tối thiểu; kiểm tra quyền khi mở hội thoại |

Lưu bản nháp không có nghĩa toàn bộ ứng dụng hoạt động offline. Đăng tin, tìm dữ liệu mới và gửi tin nhắn vẫn cần kết nối với máy chủ.

**Bắt buộc triển khai push notification không đồng nghĩa bắt buộc người dùng cấp quyền nhận thông báo.** Người từ chối quyền vẫn sử dụng được các chức năng cốt lõi.

## 4. Cân nhắc các phương án thay thế

| Phương án | Điểm phù hợp | Hạn chế hoặc câu hỏi cần kiểm chứng | Vai trò trong quyết định |
|---|---|---|---|
| **Ứng dụng di động** | Kết nối chuỗi chụp ảnh, đăng tin, nhận phản hồi và tiếp tục trao đổi trên thiết bị cá nhân | Có đủ lợi ích để người dùng chấp nhận cài đặt và cấp quyền không? | Nền tảng được chọn cho MVP |
| **Website có giao diện thích ứng** | Mở trực tiếp từ liên kết; sử dụng trên điện thoại; giảm rào cản cài đặt | Trải nghiệm đăng tin, quay lại hội thoại và nhận phản hồi có đáp ứng tương đương không? | Phương án đối chiếu quan trọng; có thể phù hợp hơn nếu nhu cầu sử dụng thưa |
| **Website trên máy tính** | Phù hợp thao tác dài, tổng hợp dữ liệu và quản trị | Kém thuận tiện hơn khi cần chụp món đồ hoặc đang di chuyển đến điểm gặp | Có thể phục vụ quản trị ở giai đoạn sau |
| **Facebook, Zalo và các kênh hiện có** | Có sẵn cộng đồng và thói quen sử dụng | Người dùng còn gặp khó khăn đáng kể nào về tìm tin, thông tin sản phẩm hoặc khu vực giao dịch? | Phương án thay thế thực tế mà StudentMart cần chứng minh giá trị bổ sung |

Mobile web cũng có thể hỗ trợ chọn hoặc chụp ảnh trên điện thoại. Vì vậy, nhóm không xem camera, chat hay thông báo là lợi thế độc quyền của ứng dụng mobile.

Lý do lựa chọn nằm ở mức thuận tiện của **toàn bộ chuỗi nhiệm vụ** trong bối cảnh sinh viên, so với công sức cài đặt và chuyển sang nền tảng mới. Nhóm không bổ sung GPS, cảm biến hoặc các tính năng khác chỉ để tạo lý do sử dụng mobile.

## 5. Quyết định hiện tại

Nhóm chọn mobile cho MVP vì thiết bị cá nhân phù hợp dự kiến với việc:

- Tạo tin tại nơi có món đồ.
- Tìm kiếm và trao đổi trong các phiên sử dụng ngắn.
- Nhận biết phản hồi khi không mở ứng dụng.
- Xem lại thông tin và hội thoại khi chuẩn bị gặp trực tiếp.

Các lựa chọn phạm vi liên quan:

- **Push notification cho tin nhắn:** triển khai ngay trong phiên bản đầu.
- **Khu vực giao dịch:** chọn thủ công trong Làng Đại học ĐHQG TP.HCM; chưa cần GPS.
- **Xác thực email trường:** tùy chọn; không là điều kiện sử dụng các chức năng chính.
- **Thanh toán và giao nhận:** hai bên tự thực hiện ngoài ứng dụng.

Đây là quyết định sản phẩm hiện tại, chưa phải kết luận rằng mobile chắc chắn tốt hơn mọi phương án thay thế.

## 6. Kế hoạch kiểm chứng

| Phương pháp | Nội dung cần kiểm chứng | Ảnh hưởng tới quyết định |
|---|---|---|
| Phỏng vấn về trải nghiệm gần nhất | Thiết bị và kênh sinh viên đã dùng; cách chụp, đăng ảnh; việc chờ phản hồi và các bước gây bất tiện | Xác định nhiệm vụ nào thực sự được mobile hỗ trợ tốt hơn |
| Thử nghiệm tác vụ | Khả năng tạo tin, tìm món phù hợp và quay lại hội thoại; ghi nhận lỗi, công sức và phản hồi | Điều chỉnh biểu mẫu, bộ lọc và luồng liên hệ |
| Pilot trong cộng đồng nhỏ | Mức sẵn sàng cài app khi có nhu cầu thật, hành vi quay lại và trải nghiệm notification | Đánh giá lợi ích có đủ để vượt rào cản cài đặt và chuyển nền tảng hay không |
| Kiểm thử trên thiết bị thật | Camera, quyền thông báo, nhận và mở push, lỗi mạng và khôi phục bản nháp | Xác nhận tính khả thi kỹ thuật; không dùng thay bằng chứng về nhu cầu |

Nhóm phân biệt **ý định sử dụng** với **hành vi thực tế**, đồng thời phân biệt **kiểm thử chức năng** với **kiểm chứng giá trị sản phẩm**.

Nếu website hoặc kênh hiện có đáp ứng nhiệm vụ tương đương với ít công sức hơn, nhóm sẽ ghi nhận kết quả và điều chỉnh phạm vi hoặc cách tiếp cận sản phẩm. Lựa chọn mobile phải được giải thích bằng lợi ích đối với nhiệm vụ và bối cảnh người dùng, không dựa vào tên môn học.