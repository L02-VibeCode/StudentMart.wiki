# User Stories
User Story sử dụng cấu trúc **Là [người dùng], tôi muốn [mục tiêu], để [giá trị]**, tương đương mẫu của đề bài. Các story tập trung vào giá trị người dùng; tiêu chí chấp nhận giúp xác định phạm vi.

Story dưới đây là backlog đề xuất. Khi chưa có bằng chứng người dùng, liên kết tới giả định cần kiểm chứng thay vì trình bày nhu cầu như đã được xác nhận. Tiêu chí chấp nhận hỗ trợ làm rõ phạm vi, không yêu cầu lập trình trong Assignment 1.

## US01 Tạo và truy cập tài khoản

**Là sinh viên, tôi muốn tạo và truy cập tài khoản để quản lý tin đăng và các cuộc trò chuyện của mình.**

Tiêu chí: có thể đăng nhập/đăng xuất; dữ liệu của tài khoản được giữ; khách được xem tin nhưng cần đăng nhập để đăng hoặc liên hệ; sai thông tin có lỗi dễ hiểu.  
Liên kết: A08 → UN01 → R01 → US01 → F01.

## US02 Đăng món đồ cần bán

**Là sinh viên có món đồ không còn sử dụng, tôi muốn đăng ảnh, tình trạng, giá và khu vực gặp để sinh viên quan tâm gần đó có thể quyết định liên hệ.**

Tiêu chí: nhập đủ trường bắt buộc; mô tả lỗi; từ chối camera vẫn chọn ảnh được; máy chủ xác nhận trước khi báo đăng thành công; người khác thấy tin Active.  
Liên kết: A01/A02 → UN02 → R03/R11 → US02 → F02/F07.

## US03 Đăng tìm mua

**Là sinh viên chưa tìm thấy tin phù hợp, tôi muốn mô tả món cần mua và ngân sách để người có món đồ phù hợp có thể liên hệ với tôi.**

Tiêu chí: hiển thị nhãn Tìm mua; có nhu cầu, ngân sách và khu vực; không bắt buộc ảnh hàng đang sở hữu; người có đồ liên hệ được.  
Liên kết: A06 → UN03 → R03 → US03 → F03.

## US04 Đăng trao đổi

**Là sinh viên có món đồ muốn trao đổi, tôi muốn mô tả món đang có và món mong muốn để người khác có thể đề xuất trao đổi phù hợp.**

Tiêu chí: có món đang có, ảnh/tình trạng và mong muốn; không tạo đơn hàng; hai bên thỏa thuận chênh lệch trong chat.  
Liên kết: A06 → UN04 → R03 → US04 → F03.

## US05 Tìm tin phù hợp

**Là sinh viên đang tìm đồ, tôi muốn tìm kiếm và lọc tin theo danh mục, ngân sách và khu vực gặp để tập trung vào những lựa chọn phù hợp.**

Tiêu chí: bộ lọc kết hợp đúng; loại tin rõ; không thấy tin đóng/ẩn/gỡ trong kết quả Active; không có kết quả thì có thể bỏ bớt lọc hoặc đăng tìm mua; khu vực chọn thủ công.  
Liên kết: A01/A03 → UN05 → R05 → US05 → F04/F07.

## US06 Xem thông tin để quyết định liên hệ

**Là người có nhu cầu mua, tôi muốn xem tình trạng, lỗi đã biết của món đồ và hồ sơ người đăng để quyết định hỏi thêm hoặc hẹn gặp.**

Tiêu chí: ảnh, mô tả, tình trạng/lỗi, khu vực và người đăng được hiển thị; trường tự khai không có nhãn xác thực; không hiển thị email hoặc địa chỉ riêng.  
Liên kết: A01/A04 và E04 về giới hạn tín hiệu → UN06 → R02/R06 → US06 → F01/F05.

## US07 Liên hệ theo tin

**Là sinh viên quan tâm đến một tin, tôi muốn nhắn người đăng về đúng tin đó để làm rõ thông tin và thỏa thuận địa điểm gặp thuận tiện.**

Tiêu chí: hội thoại gắn đúng tin; một cặp/tin không tạo hội thoại trùng; người ngoài không đọc được; có thông báo gửi lỗi; bên bị chặn không gửi tin mới; không mở chat mới từ tin đã đóng.  
Liên kết: A01/A08 → UN07 → R07 → US07 → F06.

## US08 Quản lý tình trạng tin

**Là chủ tin, tôi muốn sửa, ẩn hoặc đóng tin để người khác biết tôi còn nhu cầu giao dịch hay không.**

Tiêu chí: chỉ chủ tin thay đổi; có xác nhận đóng; Closed không còn trong kết quả Active; giao diện ghi “Chủ tin đánh dấu hoàn tất”, không chứng nhận giao dịch.  
Liên kết: A02 và E01 như tiền lệ thiết kế → UN08 → R04 → US08 → F02.

## US09 Xác thực email tùy chọn

**Là sinh viên có quyền truy cập email trường được hỗ trợ, tôi muốn xác thực email một cách tùy chọn để người khác nhìn thấy tín hiệu xác thực cụ thể này.**

Tiêu chí: bỏ qua được; OTP hợp lệ mới có nhãn; mã sai/hết hạn xử lý rõ; thay email mất nhãn; giải thích không bảo đảm hàng/giao dịch; email không công khai.  
Liên kết: A04/A07 → UN09 → R10 → US09 → F09, có điều kiện.

## US10 Báo cáo và chặn

**Là sinh viên gặp nội dung đáng ngờ hoặc tương tác không mong muốn, tôi muốn báo cáo tin hoặc tài khoản và chặn tin nhắn để kiểm soát tương tác và yêu cầu quản trị viên xem xét.**

Tiêu chí: chọn lý do, gửi thành công; báo cáo không tự kết tội; chặn có hiệu lực với tin mới; vẫn xem được lịch sử cần cho báo cáo.  
Liên kết: A01/A08 và E04 → UN10 → R08 → US10 → F08.

## US11 Xử lý báo cáo

**Là quản trị viên, tôi muốn xem xét báo cáo và ghi nhận biện pháp xử lý kèm lý do để cộng đồng thử nghiệm có quy trình xử lý nội dung vi phạm nhất quán.**

Tiêu chí: chỉ quản trị có quyền; xem nội dung liên quan theo quyền; có các quyết định không vi phạm/ẩn tin/hạn chế tài khoản; lưu lý do và thời điểm; không cho chủ tin tự khôi phục tin bị gỡ.  
Liên kết: A08 → UN11 → R09 → US11 → F08.

## US12 Tiếp tục bản nháp

**Là sinh viên bị gián đoạn kết nối, tôi muốn giữ bản nháp và thử gửi lại an toàn để không phải nhập lại toàn bộ thông tin.**

Tiêu chí: giữ trường đã nhập; hiện trạng thái chưa đăng; thử lại không tạo bản sao ngoài ý muốn; ảnh lỗi có thể tải lại.  
Liên kết: giả thuyết bối cảnh mobile → UN12 → R11 → US12 → F02.


## Liên kết truy vết


