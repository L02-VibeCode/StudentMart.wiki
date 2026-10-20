# MVP Scope and Prioritization — Phạm vi MVP và ưu tiên tính năng
## 1. Mục tiêu người dùng

**Tìm được món đồ hoặc người giao dịch phù hợp trong khu vực thuận tiện, sau đó liên hệ để tự thỏa thuận mua, bán hoặc trao đổi.**

StudentMart phục vụ sinh viên học hoặc sinh sống trong Làng Đại học ĐHQG TP.HCM. Một tài khoản có thể vừa đăng tin vừa tìm kiếm và liên hệ với chủ tin khác.

Giá trị cần kiểm chứng là khả năng kết nối hai bên thông qua tin đăng rõ thông tin, tìm kiếm theo nhu cầu và khu vực, cùng hội thoại gắn với món đồ.

Pilot giới hạn trong một cụm trường/KTX/khu trọ. Nguồn tin công nghệ/phụ kiện và gia dụng được ưu tiên chuẩn bị theo khảo sát V1; sách/giáo trình vẫn được giữ trong danh mục.

## 2. Chuỗi giá trị cốt lõi

**Đăng tin → tìm/lọc → xem chi tiết → liên hệ → tự thỏa thuận và giao dịch trực tiếp → cập nhật trạng thái tin.**

Luồng bán là trường hợp kiểm chứng chính:

1. Người bán đăng ảnh, thông tin món đồ, giá và khu vực giao dịch.
2. Người mua tìm kiếm hoặc lọc để chọn tin phù hợp.
3. Người mua xem chi tiết và bắt đầu hội thoại từ tin đăng.
4. Hai bên trao đổi để thống nhất giá, thời gian và địa điểm.
5. Hai bên gặp trực tiếp, kiểm tra hàng và tự thanh toán.
6. Người bán cập nhật trạng thái Đã bán.

Tin tìm mua và trao đổi sử dụng chung luồng đăng tin, tìm kiếm và chat. Không xây dựng quy trình đặt hàng, ghép cặp hoặc quản lý giao dịch riêng.

StudentMart đóng vai trò trung gian C2C. Việc thanh toán, giao nhận và kiểm tra hàng nằm ngoài ứng dụng.

## 3. Chức năng trong MVP

### 3.1. Chức năng trực tiếp tạo giá trị

| Chức năng | Phạm vi tối thiểu | Lý do giữ trong MVP |
|---|---|---|
| Tài khoản | Đăng ký, đăng nhập, đăng xuất và hồ sơ cơ bản; phân quyền chủ tin và người tham gia hội thoại. | Xác định người đăng, quản lý tin và bảo vệ hội thoại riêng. |
| Đăng và quản lý tin | Tạo, sửa, gỡ hoặc đóng tin; chọn loại Bán/Tìm mua/Trao đổi. | Tạo nguồn tin để người dùng tìm và liên hệ. |
| Duyệt, tìm kiếm và lọc | Tìm theo từ khóa; lọc loại tin, danh mục, khu vực và khoảng giá đối với tin có giá/ngân sách. | Hỗ trợ tìm tin phù hợp thay vì đọc toàn bộ danh sách. |
| Chi tiết tin | Hiển thị thông tin món đồ hoặc nhu cầu, khu vực, trạng thái và hồ sơ chủ tin. | Cung cấp căn cứ để quyết định liên hệ. |
| Chat theo tin | Hội thoại riêng giữa hai người; tin nhắn văn bản, lịch sử và trạng thái chưa đọc. | Hỗ trợ hỏi thông tin và thỏa thuận trước khi gặp. |
| Push tin nhắn | Thông báo tin nhắn mới; chạm thông báo mở đúng hội thoại sau khi kiểm tra phiên và quyền truy cập. | Hỗ trợ tiếp tục trao đổi khi ứng dụng không được mở. |
| Trạng thái tin | Đang mở, đã hoàn tất hoặc đã đóng; kết quả hiển thị theo loại tin. | Phân biệt tin còn nhu cầu và tin đã kết thúc. |

### 3.2. Chức năng hỗ trợ kiểm chứng và vận hành

| Chức năng | Phạm vi tối thiểu | Lý do giữ trong MVP |
|---|---|---|
| Verify email trường tùy chọn | Xác thực OTP với miền email được hỗ trợ và hiển thị nhãn xác thực. | Kiểm chứng giá trị của tín hiệu xác thực mà không chặn luồng chính. |
| Báo cáo và chặn | Báo cáo tin/tài khoản; chặn liên hệ; danh sách báo cáo và thao tác xử lý cơ bản cho quản trị viên. | Có cách xử lý nội dung và liên hệ không phù hợp trong pilot. |
| Giữ nội dung khi gián đoạn | Lưu bản nháp tin trên thiết bị; giữ nội dung khi gửi thất bại và cho thử lại. | Hạn chế mất công nhập liệu trong các phiên sử dụng ngắn hoặc mạng không ổn định. |
| Ghi nhận hoạt động tối thiểu | Ghi nhận đăng tin, tìm/xem tin, bắt đầu liên hệ và đóng tin; kết hợp nhật ký pilot. | Đánh giá chuỗi giá trị bằng hành vi thực tế. |

Push tin nhắn bắt buộc được triển khai trong MVP đầu tiên. Người dùng có thể từ chối quyền nhận thông báo; chat và hộp thư vẫn hoạt động.

Verify là lựa chọn của người dùng. Tài khoản chưa verify vẫn được đăng tin và chat. Nhãn xác thực chỉ thể hiện quyền truy cập email trường được hỗ trợ tại thời điểm xác thực, không bảo đảm chất lượng hàng hoặc kết quả giao dịch.

## 4. Giới hạn thiết kế để giữ MVP nhỏ

### Ba loại tin dùng chung một cơ chế

| Loại tin | Thông tin đặc thù | Cách kết thúc |
|---|---|---|
| Bán | Ảnh món đồ, tình trạng, giá bán. | Đã bán hoặc đóng tin. |
| Tìm mua | Món cần tìm, yêu cầu, ngân sách nếu có; ảnh tham khảo không bắt buộc. | Đã tìm được hoặc đóng tin. |
| Trao đổi | Món đang có, ảnh, tình trạng và món/điều kiện muốn đổi. | Đã trao đổi hoặc đóng tin. |

Các loại tin dùng chung danh mục, khu vực, hồ sơ, tìm kiếm và hội thoại. Khoản bù thêm khi trao đổi được thỏa thuận qua chat.

### Giới hạn chức năng

- Khu vực được chọn từ danh sách trong Làng Đại học ĐHQG TP.HCM; không yêu cầu vị trí GPS.
- Chat chỉ hỗ trợ văn bản; không có gọi điện/video, gửi tệp hoặc chat nhóm.
- Hẹn gặp được thỏa thuận trong hội thoại; không có hệ thống đặt lịch hoặc giữ chỗ món hàng.
- Bản nháp chỉ phục vụ biểu mẫu tin trên thiết bị; không xây đồng bộ offline nhiều thiết bị.
- Quản trị chỉ phục vụ xem báo cáo và xử lý cơ bản; không xây dashboard vận hành đầy đủ.
- Kết quả giao dịch do người dùng tự cập nhật, không được xem là giao dịch đã được nền tảng xác minh.

Cách giới hạn này giữ toàn bộ tính năng xoay quanh một chuỗi giá trị, tránh hình thành nhiều hệ thống độc lập trước khi người dùng nhận được lợi ích.

## 5. Những tính năng ngoài MVP

| Tính năng | Lý do chưa triển khai |
|---|---|
| Giỏ hàng, đặt hàng, thanh toán và giữ tiền trung gian | Không cần cho mô hình kết nối và tự giao dịch trực tiếp. |
| Giao hàng hoặc kết nối shipper | Phát sinh quy trình logistics ngoài phạm vi hiện tại. |
| GPS thời gian thực và theo dõi vị trí | Chọn khu vực thủ công đủ cho bước kiểm chứng ban đầu. |
| Ghép trao đổi tự động hoặc trao đổi nhiều bên | Nhu cầu chưa được xác nhận; làm tăng đáng kể độ phức tạp. |
| Rating/Review và điểm uy tín | Chưa có phản hồi mở được đối chiếu hoặc cơ chế xác nhận giao dịch phù hợp. Nhãn verify email vẫn thuộc MVP. |
| Gợi ý sản phẩm bằng AI | Chưa có dữ liệu và bằng chứng cho thấy cần thiết. |
| Lưu yêu thích và chia sẻ tin | Có thể hữu ích nhưng không bắt buộc để tìm và liên hệ. |
| Quảng cáo, đẩy tin, gói trả phí | Chưa phục vụ mục tiêu kiểm chứng giá trị cốt lõi. |
| Dashboard phân tích nâng cao | Dữ liệu sự kiện và nhật ký pilot đủ cho giai đoạn đầu. |
| Mở rộng ngoài Làng Đại học ĐHQG TP.HCM | Cần kiểm chứng nguồn cung và hành vi trong một phạm vi nhỏ trước. |

## 6. Rủi ro và giả định chưa được giải quyết

| Giả định / rủi ro | Ảnh hưởng đến MVP | Cách đánh giá tiếp |
|---|---|---|
| **A1:** Khó khăn trên kênh hiện tại chưa đủ đáng kể. | Sản phẩm hoạt động nhưng không tạo lý do sử dụng rõ ràng. | Phỏng vấn giao dịch gần nhất và quan sát tác vụ tìm/liên hệ. |
| **A2:** Verify ít giá trị hoặc bị hiểu quá mức. | Tăng thao tác hoặc tạo kỳ vọng sai về độ an toàn. | Kiểm tra cách hiểu nhãn và mức tự nguyện xác thực. |
| **A3:** Gặp trực tiếp không phù hợp với một số loại hàng hoặc mức giá. | Người dùng tìm được tin nhưng không tiếp tục giao dịch. | Ghi lý do không hẹn hoặc không hoàn tất. |
| **A4–A5:** Thiếu nguồn tin, khó tuyển người hoặc người dùng không muốn chuyển kênh. | Không đủ tương tác để đánh giá sản phẩm. | Chuẩn bị tin thật và tuyển người có nhu cầu trong một cụm nhỏ. |
| Nhu cầu tin tìm mua/trao đổi chưa rõ. | Phát triển thêm biến thể ít được sử dụng. | Dùng chung cơ chế tin đăng và theo dõi riêng mức sử dụng từng loại. |
| Chat, push và phân quyền có nhiều tình huống lỗi. | Có thể gửi sai thông báo hoặc cho truy cập hội thoại không hợp lệ. | Thử nghiệm kỹ thuật sớm và kiểm thử trên thiết bị thật. |
| Nhu cầu mua/bán xuất hiện thưa. | Tần suất mở app thấp chưa chắc thể hiện sản phẩm không hữu ích. | Đo mức hoàn thành tác vụ và quay lại khi có nhu cầu mới. |

## 7. Điều kiện sẵn sàng thử nghiệm

MVP sẵn sàng pilot khi người dùng có thể hoàn thành chuỗi đăng tin → tìm tin → xem chi tiết → chat → đóng tin, đồng thời đáp ứng các điều kiện sau:

- Người chưa verify vẫn thực hiện được luồng chính.
- Chủ tin quản lý được tin của mình; hội thoại chỉ được truy cập bởi người có quyền.
- Tin đã hoàn tất hoặc đóng được phân biệt rõ; không tạo hội thoại mới từ tin không còn mở.
- Push tin nhắn được kiểm thử trên thiết bị thật trong điều kiện quyền và hệ điều hành cho phép.
- Từ chối quyền thông báo không làm mất khả năng xem và trả lời tin nhắn.
- Đăng xuất hoặc đổi tài khoản không để lộ nội dung hội thoại của tài khoản trước.
- OTP sai hoặc hết hạn không cấp nhãn verify.
- Báo cáo/chặn và xử lý quản trị cơ bản hoạt động.
- Lỗi mạng có phản hồi và cách thử lại; không hiển thị đăng/gửi thành công khi chưa được xác nhận.
- Có dữ liệu và nhật ký để đánh giá việc tìm tin phù hợp, liên hệ và kết quả tự báo cáo.

Đạt điều kiện kỹ thuật cho phép đưa sản phẩm vào thử nghiệm. Giá trị thực tế vẫn cần được đánh giá qua hành vi và phản hồi của người có nhu cầu.

---

[Impact–Effort Matrix](Impact%E2%80%93Effort-Matrix) · [Evidence Evaluation](Evidence-Evaluation) · [Product Decisions](Product-Decisions) · [User Stories](User-Stories) · [Critical User Flows](Critical-User-Flows)