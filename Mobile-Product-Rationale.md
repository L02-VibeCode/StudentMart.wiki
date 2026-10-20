# Mobile Product Rationale — Lý do lựa chọn ứng dụng di động

## 1. Nhiệm vụ và bối cảnh sử dụng

StudentMart hỗ trợ sinh viên trong Làng Đại học ĐHQG TP.HCM đăng tin đồ cũ, tìm đối tác phù hợp và liên hệ để tự thỏa thuận giao dịch.

Các tác vụ thường gắn với món đồ và địa điểm thực tế: chụp ảnh tại phòng trọ, tìm đồ trong thời gian rảnh, trả lời người quan tâm và xem lại hội thoại khi đi gặp.

Khảo sát V1 ghi nhận:

- Q13: 6/11 chụp ảnh rồi đăng ngay; 3/11 lưu ảnh để đăng sau.
- Q14: 10/11 sử dụng Messenger để trao đổi về giao dịch.
- Q15: 6/11 thường phản hồi dưới 15 phút; 4/11 sau vài giờ; 1/11 cuối ngày.

Các kết quả gợi ý sự phù hợp của thiết bị cá nhân luôn sẵn có. Tuy nhiên, chúng chưa chứng minh người dùng cần cài một ứng dụng riêng thay vì tiếp tục dùng kênh hiện tại hoặc mobile web.

## 2. Vai trò của mobile

| Vai trò | Đặc điểm | Đánh giá đối với StudentMart |
|---|---|---|
| **Companion** | Hỗ trợ một phần hoạt động của sản phẩm chính trên nền tảng khác. | Chưa phù hợp với định hướng hiện tại vì mobile dự kiến cung cấp toàn bộ luồng đăng, tìm và liên hệ. |
| **Extension** | Cải thiện khả năng tiếp cận và tương tác trong bối cảnh di động; giá trị cốt lõi vẫn có thể được cung cấp trên web. | Phù hợp nhất với StudentMart ở thời điểm hiện tại. |
| **Essential** | Hoạt động cốt lõi phụ thuộc đáng kể vào khả năng hoặc môi trường thực thi của điện thoại. | Chưa có căn cứ: StudentMart không cần theo dõi vị trí liên tục hoặc cảm biến để hoàn thành giao dịch. |

StudentMart được xem là **Extension về vai trò nền tảng**: mobile giúp thực hiện chuỗi chụp ảnh → đăng tin → trao đổi → mang theo thông tin khi gặp thuận tiện hơn. Cách phân loại này không hàm ý StudentMart đã có website hoặc phải xây website trước.

## 3. Giá trị và chi phí của mobile

| Nhiệm vụ / bối cảnh | Giá trị của mobile | Giới hạn và lựa chọn thiết kế |
|---|---|---|
| Đăng món đồ đang có bên cạnh | Chụp/chọn ảnh và nhập thông tin trên cùng thiết bị. | Biểu mẫu ngắn; không bắt buộc dùng camera nếu có ảnh sẵn. |
| Tìm tin trong phiên sử dụng ngắn | Truy cập nhanh, lọc theo nhu cầu và khu vực. | Màn hình nhỏ; chỉ giữ bộ lọc cốt lõi và thông tin cần cho quyết định hiện tại. |
| Tiếp tục trao đổi khi app không mở | Push hỗ trợ nhận biết tin nhắn mới. | Phụ thuộc quyền người dùng và hệ điều hành; hộp thư vẫn hoạt động khi từ chối thông báo. |
| Bị gián đoạn hoặc mất mạng | Có thể tiếp tục từ nội dung đang nhập. | Giữ bản nháp, thể hiện trạng thái gửi và cho thử lại; không báo thành công khi chưa được xác nhận. |
| Chọn nơi giao dịch thuận tiện | Điện thoại được mang theo khi di chuyển và gặp mặt. | Chọn khu vực thủ công; không thu vị trí chính xác khi chưa cần. |

Camera, chọn ảnh và thông báo không được xem là khả năng độc quyền của native app. Lợi thế cần đánh giá nằm ở trải nghiệm tổng thể và chi phí sử dụng trong bối cảnh cụ thể.

## 4. So sánh phương án nền tảng

| Phương án | Điểm phù hợp | Đánh đổi |
|---|---|---|
| Ứng dụng mobile cài đặt | Hỗ trợ chuỗi tác vụ trên thiết bị cá nhân, tiếp tục hội thoại và quản lý trạng thái ứng dụng. | Cần cài đặt, cấp quyền, kiểm thử thiết bị và chuẩn bị phát hành. |
| Website thích ứng / Web-PWA | Truy cập từ liên kết, có thể phục vụ đăng tin, tìm kiếm và chat trên điện thoại. | Cần đánh giá khả năng tích hợp thiết bị, thông báo và trải nghiệm quay lại trên môi trường mục tiêu. |
| Website desktop | Phù hợp thao tác dài, quản lý nhiều tin hoặc công việc quản trị. | Kém thuận tiện hơn khi chụp món đồ hoặc xem hội thoại trong lúc đi gặp. |
| Tiếp tục dùng Facebook/Messenger | Đã có thói quen và cộng đồng trong mẫu khảo sát. | StudentMart cần chứng minh lợi ích bổ sung đủ rõ để người dùng chấp nhận thêm một nền tảng. |

Mobile web vẫn là phương án đối chứng hợp lý. Không coi mọi website là trải nghiệm trên máy tính hoặc mặc định người dùng web phải chuyển ảnh giữa hai thiết bị.

## 5. Mô hình phát triển dự kiến

**Cross-platform với React Native và Expo** là phương án dự kiến để chuyển sang thiết kế và thử nghiệm kỹ thuật, phù hợp với công cụ thực hành được sử dụng trong môn học.

Lựa chọn này nhằm tập trung vào một luồng sản phẩm thống nhất và hạn chế việc duy trì hai ứng dụng native riêng biệt. Đây là lựa chọn triển khai, không phải bằng chứng rằng mobile tạo giá trị cho người dùng.

Trước khi chốt kỹ thuật cần kiểm tra:

- Chụp/chọn ảnh và xử lý tải ảnh thất bại.
- Push trên thiết bị thật, quyền thông báo và mở đúng hội thoại.
- Lưu và khôi phục nội dung khi ứng dụng bị gián đoạn.
- Tạo bản cài đặt và kiểm thử trên thiết bị mục tiêu.

Phạm vi hệ điều hành phát hành cần phù hợp với thiết bị và khả năng kiểm thử thực tế; không mặc định hỗ trợ đầy đủ Android và iOS chỉ vì sử dụng cross-platform.

## 6. Giả định lớn nhất còn cần kiểm chứng

> Lợi ích của việc đăng, tìm và tiếp tục trao đổi trên StudentMart đủ rõ để sinh viên chấp nhận cài thêm ứng dụng thay vì sử dụng mobile web hoặc các kênh quen thuộc.

Q20 ghi nhận 2/11 người thấy Facebook đã đủ, 2/11 ngại tải vì đầy bộ nhớ và 2/11 ít có nhu cầu. Vì vậy, lựa chọn mobile vẫn cần được đánh giá qua tác vụ và hành vi dùng thử.

Bằng chứng cần thu gồm khả năng hoàn thành tác vụ, lý do bỏ dở, mức sẵn sàng cài đặt khi có tin phù hợp và việc quay lại khi phát sinh nhu cầu mới.

---

[Project Direction](Project-Direction) · [User and Market Research](User-and-Market-Research) · [MVP Scope](MVP-Scope)