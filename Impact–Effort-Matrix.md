# Impact–Effort Matrix — Ma trận tác động và công sức

## 1. Cơ sở ưu tiên

Việc ưu tiên tính năng dựa trên mức đóng góp vào chuỗi giá trị:

**Đăng tin → tìm/lọc → xem chi tiết → liên hệ → tự giao dịch → cập nhật trạng thái.**

Hai tiêu chí được sử dụng:

- **Impact:** Mức đóng góp vào mục tiêu người dùng, khả năng kiểm chứng giả định và vận hành pilot.
- **Effort:** Công sức thiết kế, triển khai, tích hợp, kiểm thử và vận hành; bao gồm kỹ năng, phụ thuộc kỹ thuật và khả năng tiếp cận dịch vụ.

Các mức đánh giá là ước lượng phục vụ lựa chọn phạm vi, chưa phải kết quả đo tác động hoặc dự toán hoàn chỉnh.

## 2. Ma trận ưu tiên

| | Công sức thấp hoặc vừa | Công sức cao |
|---|---|---|
| **Tác động dự kiến cao** | Tin có cấu trúc; danh sách và chi tiết; tìm/lọc cơ bản; chọn khu vực thủ công; trạng thái tin; ghi nhận hoạt động tối thiểu. | Tài khoản và phân quyền; chat theo tin; push tin nhắn; báo cáo/chặn và quản trị tối thiểu. |
| **Tác động bổ sung hoặc chưa được xác nhận** | Biến thể tin tìm mua/trao đổi; verify email trường tối giản; bản nháp cục bộ; lưu yêu thích; chia sẻ tin. | Thanh toán/giữ tiền; giao vận; GPS thời gian thực; ghép trao đổi tự động; Rating/Review phức tạp; AI recommendation. |

Phân loại công sức giả định các chức năng sử dụng dịch vụ và thành phần phù hợp, đồng thời giữ đúng giới hạn MVP. Verify có thể chuyển sang nhóm công sức cao nếu xuất hiện khó khăn về gửi email, kiểm soát OTP hoặc danh sách miền hỗ trợ.

“Tác động chưa được xác nhận” không có nghĩa tính năng vô ích. Nó thể hiện mức độ bằng chứng hiện có, cần được xem xét cùng vai trò của tính năng trong sản phẩm.

## 3. Giải thích quyết định ưu tiên

| Tính năng | Căn cứ và vai trò | Quyết định |
|---|---|---|
| Tin có cấu trúc, danh sách và chi tiết | Tạo nguồn thông tin để đánh giá món đồ. Q10 ghi nhận tin trôi, nhưng hiệu quả của cấu trúc mới vẫn cần kiểm chứng. | **Giữ:** nền tảng của chuỗi giá trị. |
| Tìm kiếm, lọc và khu vực | Trực tiếp hỗ trợ A1; Q18 cung cấp tín hiệu ban đầu về sự thuận tiện của khoảng cách gần. | **Giữ:** giới hạn ở từ khóa, loại tin, danh mục, khu vực và giá phù hợp. |
| Trạng thái tin | Giúp phân biệt tin còn nhu cầu và tin đã kết thúc; hỗ trợ ghi nhận kết quả tự báo cáo. | **Giữ:** không phát triển thành hệ thống đơn hàng. |
| Tài khoản và phân quyền | Cần để quản lý tin, hội thoại và quyền xử lý dữ liệu. | **Giữ dù công sức cao:** là phụ thuộc của luồng chính. |
| Chat theo tin | Hai bên cần hỏi thêm và thỏa thuận trước khi gặp. | **Giữ dù công sức cao:** chỉ hỗ trợ hội thoại văn bản giữa hai người. |
| Push tin nhắn | Hỗ trợ tiếp tục hội thoại khi app không mở; là yêu cầu đã chốt cho phiên bản đầu. Q15 chưa chứng minh tác động của push. | **Giữ:** triển khai và kiểm thử cùng chat, không hoãn sang phiên bản sau. |
| Verify email trường | Giá trị của nhãn còn chưa rõ do hạn chế Q17, nhưng cần một cơ chế tối giản để kiểm chứng A2. | **Giữ có giới hạn:** người dùng tự chọn; không chặn đăng tin hoặc chat. |
| Tin tìm mua/trao đổi | Thuộc định hướng sản phẩm, nhưng nhu cầu sử dụng riêng chưa được xác nhận. | **Giữ có giới hạn:** dùng chung tin đăng và chat, không có ghép cặp tự động. |
| Báo cáo/chặn | Cần có cách xử lý nội dung và liên hệ không phù hợp trong pilot. | **Giữ có giới hạn:** quản trị thủ công, không tự động hóa phức tạp. |
| Bản nháp và xử lý lỗi mạng | Phù hợp với phiên dùng ngắn và kết nối gián đoạn trên mobile; Q13 có người chụp ảnh để đăng sau. | **Giữ có giới hạn:** lưu nội dung cục bộ, không đồng bộ offline nhiều thiết bị. |
| Ghi nhận hoạt động | Cần đánh giá A1, A4 và chuỗi giá trị bằng hành vi. | **Giữ:** sự kiện tối thiểu và nhật ký, không xây dashboard nâng cao. |
| Lưu yêu thích và chia sẻ | Hỗ trợ sử dụng nhưng không bắt buộc để hoàn thành luồng tìm và liên hệ. | **Hoãn**, dù công sức có thể thấp. |
| Thanh toán, giao vận, AI, hệ thống đánh giá phức tạp | Tạo thêm quy trình và phụ thuộc; chưa có bằng chứng đủ mạnh cho MVP hiện tại. | **Loại khỏi MVP**. |

Ma trận không được dùng như quy tắc “dễ thì làm, khó thì bỏ”. Chat, push và phân quyền có công sức cao nhưng giữ vai trò quan trọng. Ngược lại, lưu yêu thích có thể dễ triển khai nhưng vẫn được hoãn để tập trung hoàn thiện luồng chính.

## 4. Thứ tự triển khai và phụ thuộc

| Ưu tiên triển khai | Nội dung | Phụ thuộc chính |
|---|---|---|
| 1. Nền tảng và thử nghiệm kỹ thuật | Tài khoản, phân quyền, dữ liệu tin, danh sách khu vực; thử tích hợp OTP và push. | Dịch vụ xác thực, lưu trữ và khả năng chạy trên thiết bị thật. |
| 2. Đăng và tìm tin | Tạo/quản lý tin, danh sách, chi tiết, bộ lọc và trạng thái. | Tài khoản, dữ liệu và quyền quản lý tin. |
| 3. Liên hệ và thông báo | Chat, hộp thư, trạng thái chưa đọc, push và mở hội thoại từ thông báo. | Quyền truy cập hội thoại, lưu tin nhắn và quản lý thiết bị. |
| 4. Hoàn thiện để pilot | Verify tùy chọn, báo cáo/chặn, bản nháp, xử lý lỗi và đo lường. | Luồng chính đã tích hợp; các tình huống lỗi đã được xác định. |
| 5. Nghiệm thu | Kiểm thử toàn bộ chuỗi giá trị và chuẩn bị nguồn tin thật. | Các chức năng trong phạm vi MVP đã hoàn tất. |

Đây là thứ tự triển khai nội bộ. Tất cả chức năng đã giữ trong MVP, bao gồm push và verify tùy chọn, phải được nghiệm thu trước khi phát hành pilot.

## 5. Điều kiện xem xét lại ưu tiên

Ưu tiên được rà lại khi:

- Nghiên cứu A1 cho thấy vấn đề chính khác với tìm kiếm và khu vực.
- Công sức tích hợp cao hơn ước lượng hoặc có phụ thuộc chưa tiếp cận được.
- Một chức năng phát sinh quy trình riêng vượt khỏi chuỗi giá trị.
- Không có đủ người hoặc nguồn tin thật để đánh giá tính năng.
- Kiểm thử cho thấy luồng chính chưa ổn định hoặc chưa thể phục hồi sau lỗi.

Trước khi thêm tính năng, cần xác định nhu cầu được hỗ trợ, bằng chứng liên quan và phần công sức tăng thêm. Nếu vượt khả năng triển khai và kiểm thử, ưu tiên giảm độ sâu của tính năng hỗ trợ và hoãn các mở rộng ngoài phạm vi; không cắt các điều kiện phân quyền hoặc phục hồi cần thiết của luồng chính.

Mọi thay đổi phạm vi được cập nhật đồng thời tại MVP Scope, Product Decisions, User Stories và Project Plan.

---

[MVP Scope](MVP-Scope) · [Evidence Evaluation](Evidence-Evaluation) · [Product Decisions](Product-Decisions) · [Project Plan](Project-Plan) · [Traceability](Traceability)