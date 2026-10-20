# MVP Scope and Prioritization — Phạm vi MVP và ưu tiên tính năng

## 1. Mục tiêu MVP

**Giúp sinh viên trong Làng Đại học ĐHQG TP.HCM đăng tin đồ cũ, tìm đối tác phù hợp ở khu vực thuận tiện và liên hệ để tự thỏa thuận giao dịch.**

Giá trị cần kiểm chứng là khả năng tìm tin phù hợp và kết nối hai bên thông qua thông tin có cấu trúc, bộ lọc khu vực và hội thoại gắn với tin đăng.

StudentMart hoạt động theo mô hình trung gian C2C. Việc kiểm tra hàng, thanh toán hoặc đổi đồ diễn ra trực tiếp giữa người dùng, ngoài ứng dụng.

Pilot tập trung vào một cụm trường/KTX/khu trọ trong phạm vi phục vụ. Nguồn tin công nghệ/phụ kiện và gia dụng được ưu tiên chuẩn bị theo kết quả khảo sát; sách/giáo trình vẫn nằm trong danh mục.

## 2. Người dùng và mục tiêu chính

| Người dùng | Mục tiêu |
|---|---|
| Người có đồ cần bán hoặc trao đổi | Đăng thông tin rõ ràng và tiếp cận người quan tâm trong khu vực thuận tiện. |
| Người cần mua hoặc tìm đồ để trao đổi | Tìm được tin phù hợp, đánh giá thông tin và liên hệ chủ tin. |

Một tài khoản có thể thực hiện cả hai vai trò. Không xây dựng hệ thống cửa hàng hoặc tài khoản người bán chuyên nghiệp trong MVP.

## 3. Chuỗi giá trị cốt lõi

**Đăng tin → tìm/lọc → xem chi tiết → liên hệ qua chat → tự thỏa thuận và gặp trực tiếp → cập nhật kết quả tin.**

Luồng bán được dùng làm trường hợp kiểm chứng chính:

1. Người bán đăng ảnh, tình trạng, giá và khu vực giao dịch.
2. Người mua tìm kiếm hoặc lọc để chọn tin phù hợp.
3. Người mua xem chi tiết và gửi tin nhắn từ tin đăng.
4. Hai bên thỏa thuận giá, thời gian và địa điểm.
5. Hai bên tự kiểm tra hàng và thanh toán khi gặp.
6. Người bán đánh dấu đã bán.

Tin **tìm mua** và **trao đổi** sử dụng cùng cấu trúc đăng tin, tìm kiếm và chat. Không bổ sung hệ thống ghép cặp, đặt hàng hoặc quản lý giao dịch riêng cho từng loại tin.

## 4. Phạm vi chức năng tối thiểu

| Chức năng | Phạm vi MVP | Lý do cần có |
|---|---|---|
| Tài khoản và phân quyền | Đăng ký, đăng nhập, đăng xuất; hồ sơ cơ bản; chỉ chủ tin được sửa hoặc đóng tin của mình. | Xác định người đăng, bảo vệ dữ liệu và quyền truy cập hội thoại. |
| Đăng và quản lý tin | Tạo, sửa, gỡ hoặc đóng tin; chọn loại Bán/Tìm mua/Trao đổi; nhập thông tin phù hợp từng loại. | Tạo nguồn thông tin để người dùng tìm và liên hệ. |
| Duyệt, tìm kiếm và lọc | Từ khóa, loại tin, danh mục, khu vực; lọc giá với tin có thông tin giá/ngân sách. | Hỗ trợ tìm tin phù hợp mà không phải đọc toàn bộ danh sách. |
| Chi tiết tin và hồ sơ chủ tin | Ảnh, mô tả, tình trạng, giá hoặc nhu cầu trao đổi, khu vực, trạng thái tin và trạng thái verify. | Cung cấp thông tin trước khi quyết định liên hệ. |
| Chat theo tin | Hội thoại riêng giữa hai người, tin nhắn văn bản, lịch sử và trạng thái chưa đọc; chủ đề gắn với tin đăng. | Cho phép hỏi thêm và tự thỏa thuận giao dịch. |
| Push tin nhắn | Xin quyền nhận thông báo, đăng ký thiết bị, gửi thông báo tin nhắn mới và mở đúng hội thoại khi chạm. | Hỗ trợ tiếp tục trao đổi khi ứng dụng không được mở. Bắt buộc trong MVP đầu tiên. |
| Xác thực email trường tùy chọn | Gửi và kiểm tra OTP cho miền email được hỗ trợ; hiển thị nhãn verify sau khi thành công. | Cho phép kiểm chứng giá trị của tín hiệu xác thực mà không chặn luồng chính. |
| Trạng thái tin | Đang mở, đã hoàn tất hoặc đã đóng; hiển thị kết quả phù hợp như Đã bán, Đã tìm được, Đã trao đổi. | Giảm liên hệ với tin không còn nhu cầu và ghi nhận kết quả tự báo cáo. |
| Báo cáo, chặn và quản trị tối thiểu | Báo cáo tin/tài khoản, chặn liên hệ; người quản trị xem báo cáo và xử lý nội dung hoặc tài khoản vi phạm. | Cung cấp cách xử lý tình huống không phù hợp trong pilot. |
| Bản nháp và xử lý lỗi mạng | Giữ nội dung biểu mẫu khi gián đoạn; hiển thị gửi/đăng thất bại và cho thử lại; không tạo trùng khi thử lại. | Tránh mất dữ liệu và tránh hiển thị thành công khi máy chủ chưa xác nhận. |
| Ghi nhận kết quả sử dụng | Các sự kiện tối thiểu về đăng tin, tìm/xem tin, bắt đầu liên hệ và đóng tin; nhật ký pilot. | Đánh giá chuỗi giá trị bằng hành vi thay vì chỉ số đăng ký. |

### Thông tin theo loại tin

| Loại tin | Thông tin chính |
|---|---|
| Bán | Ảnh món đồ, tên, danh mục, tình trạng, giá, mô tả và khu vực giao dịch. |
| Tìm mua | Món cần tìm, danh mục, yêu cầu tình trạng, ngân sách nếu có và khu vực mong muốn; ảnh tham khảo không bắt buộc. |
| Trao đổi | Ảnh và thông tin món đang có, món hoặc điều kiện muốn đổi và khu vực giao dịch. Khoản bù thêm được thỏa thuận qua chat. |

### Giới hạn triển khai

- Tài khoản chưa verify vẫn được đăng tin và chat.
- Nhãn verify chỉ xác nhận quyền truy cập email trường được hỗ trợ tại thời điểm xác thực.
- Người dùng có thể từ chối push; hộp thư và chat vẫn hoạt động.
- Khu vực được chọn từ danh sách trong phạm vi phục vụ; không bắt buộc GPS.
- Chat chỉ hỗ trợ văn bản trong MVP, chưa có gọi điện/video, gửi tệp hoặc chat nhóm.
- Việc ghi nhận kết quả giao dịch dựa trên cập nhật của người dùng, không phải xác nhận độc lập của nền tảng.
- Bản nháp không bao gồm hệ thống đồng bộ offline nhiều thiết bị.

## 5. Impact–Effort Matrix

### Cách đánh giá

**Impact** được xét theo mức đóng góp vào chuỗi giá trị, khả năng kiểm chứng giả định và nhu cầu vận hành pilot.

**Effort** bao gồm thiết kế, triển khai, tích hợp, kiểm thử và vận hành. Các mức dưới đây là ước lượng tương đối, cần rà lại sau thiết kế kỹ thuật.

| | Công sức thấp hoặc vừa | Công sức cao |
|---|---|---|
| **Tác động dự kiến cao** | Tin có cấu trúc; danh sách và chi tiết; tìm/lọc cơ bản; trạng thái tin; khu vực thủ công; ghi nhận sự kiện tối thiểu. | Tài khoản và phân quyền; chat theo tin; push tin nhắn; báo cáo/chặn và xử lý quản trị tối thiểu. |
| **Tác động bổ sung hoặc chưa được xác nhận** | Tin tìm mua/trao đổi dùng chung luồng; verify email trường ở mức tối giản; bản nháp cục bộ; lưu yêu thích; chia sẻ tin. | Thanh toán/giữ tiền; giao vận; GPS thời gian thực; ghép trao đổi tự động; Rating/Review phức tạp; gợi ý bằng AI. |

Mức công sức của verify phụ thuộc vào dịch vụ email, danh sách miền hỗ trợ và xử lý OTP. Nếu tích hợp khó hơn dự kiến, cần cập nhật ước lượng thay vì giữ nguyên phân loại.

### Giải thích ưu tiên

**Đăng tin, tìm kiếm, chi tiết và trạng thái tin** được ưu tiên vì trực tiếp hình thành chuỗi giá trị. Q10 ghi nhận tin trôi và liên hệ không hiệu quả, nhưng tác động của các chức năng này vẫn cần được kiểm chứng bằng tác vụ thực tế.

**Chat được giữ dù công sức cao** vì người dùng cần hỏi thêm và thỏa thuận trước khi gặp. MVP giới hạn ở hội thoại văn bản theo tin để giảm chi phí phát triển và kiểm thử.

**Push được giữ trong phiên bản đầu** theo phạm vi đã chốt. Q15 cung cấp bối cảnh về nhịp phản hồi, chưa chứng minh push làm giao dịch hiệu quả hơn. Kiểm thử kỹ thuật và đánh giá hiệu quả sản phẩm được thực hiện riêng.

**Verify tùy chọn vẫn thuộc MVP**, dù giá trị chưa được xác nhận, để kiểm tra cách hiểu và mức sử dụng của một tín hiệu xác thực đơn giản. Tính năng không trở thành điều kiện đăng tin hoặc chat.

**Tin tìm mua và trao đổi được giới hạn thành biến thể của tin đăng**, sử dụng chung hạ tầng tìm kiếm và chat. Việc giữ hai loại tin này không kéo theo hệ thống ghép cặp hay quy trình giao dịch độc lập.

**Báo cáo/chặn được giữ ở mức tối thiểu** để có phương án vận hành pilot. Không xây hệ thống kiểm duyệt tự động hoặc trung tâm giải quyết tranh chấp.

**Lưu yêu thích và chia sẻ tin được hoãn**, dù công sức có thể thấp, vì chưa cần thiết để hoàn thành hoặc đánh giá chuỗi giá trị chính.

## 6. Những tính năng chủ động loại khỏi MVP

| Tính năng | Lý do |
|---|---|
| Giỏ hàng, đặt hàng, thanh toán online và giữ tiền trung gian | Thay đổi vai trò từ kết nối sang xử lý giao dịch; chưa cần cho luồng tự hẹn gặp. |
| Giao hàng hoặc kết nối shipper | Phát sinh bài toán logistics ngoài phạm vi giao dịch gần. |
| GPS thời gian thực, bản đồ theo dõi | Chọn khu vực thủ công đủ cho bước kiểm chứng ban đầu. |
| Ghép trao đổi tự động hoặc trao đổi nhiều bên | Tạo thêm quy trình độc lập trước khi nhu cầu trao đổi được xác nhận. |
| Rating/Review và điểm uy tín phức tạp | Chưa có căn cứ từ phản hồi mở đã đối chiếu; chưa có cơ chế xác nhận giao dịch phù hợp. Nhãn verify email vẫn nằm trong MVP. |
| AI recommendation | Chưa có dữ liệu sử dụng để xác định giá trị và đánh giá chất lượng gợi ý. |
| Gọi điện/video, chat nhóm, gửi tệp | Chat văn bản đủ cho nhu cầu hỏi thông tin và thỏa thuận ban đầu. |
| Quảng cáo, đẩy tin và gói trả phí | Chưa phải mục tiêu kiểm chứng nhu cầu và khả năng kết nối. |
| Hệ thống đặt lịch hoặc giữ chỗ món hàng | Hai bên tự thỏa thuận qua chat trong MVP. |
| Dashboard phân tích nâng cao | Nhật ký và dữ liệu sự kiện tối thiểu đủ phục vụ pilot. |
| Mở rộng ngoài Làng Đại học ĐHQG TP.HCM | Cần tập trung nguồn cung và quan sát hành vi trong phạm vi nhỏ trước. |

## 7. Rủi ro và giả định chưa được giải quyết

| Rủi ro / giả định | Ảnh hưởng | Hướng kiểm chứng hoặc xử lý |
|---|---|---|
| **A1:** Khó khăn trên kênh hiện tại chưa đủ nghiêm trọng. | Chức năng hoạt động nhưng không tạo thêm giá trị rõ ràng. | Phỏng vấn tình huống giao dịch; quan sát khả năng tìm và liên hệ với tin phù hợp. |
| **A2:** Verify ít giá trị hoặc bị hiểu như bảo đảm an toàn. | Tăng thao tác hoặc tạo kỳ vọng sai. | Kiểm tra cách hiểu nhãn; giữ tùy chọn và diễn giải đúng giới hạn. |
| **A3:** Gặp trực tiếp không phù hợp với một số món hoặc mức giá. | Người dùng bỏ dở dù đã tìm được tin. | Ghi lý do không hẹn/không hoàn tất theo loại hàng và giá trị. |
| **A4:** Có nguồn tin nhưng người dùng vẫn không muốn thử. | Không vượt được thói quen dùng nền tảng hiện có. | Theo dõi tác vụ thực tế và lý do từ chối, không chỉ hỏi ý định. |
| **A5:** Không tuyển đủ người và tin thật trong một cụm. | Pilot không đủ điều kiện đánh giá giá trị. | Xác nhận nguồn cung và người có nhu cầu trước khi chốt lịch. |
| Nhu cầu tìm mua/trao đổi chưa rõ. | Tăng công sức cho tính năng ít được dùng. | Giới hạn ở biến thể tin dùng chung; đo riêng mức sử dụng. |
| Tích hợp chat, push và phân quyền phức tạp. | Sai người nhận, mất thông báo hoặc lộ hội thoại. | Thử nghiệm kỹ thuật sớm; kiểm thử phiên đăng nhập, chặn và quyền truy cập. |
| Nhu cầu mua/bán thưa. | Khó đánh giá bằng tần suất sử dụng hằng ngày. | Đo mức hoàn thành tác vụ và quay lại khi có nhu cầu mới. |

## 8. Thứ tự triển khai

| Bước | Kết quả cần có | Công việc liên quan |
|---|---|---|
| 1. Nền tảng | Tài khoản, phân quyền, khu vực, dữ liệu tin; kiểm tra khả năng tích hợp OTP và push. | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16), [TASK-16](https://github.com/L02-VibeCode/StudentMart/issues/17), [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18) |
| 2. Chuỗi đăng và tìm | Tạo/quản lý tin, tìm/lọc, xem chi tiết và cập nhật trạng thái. | [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| 3. Kết nối và thông báo | Chat theo tin, hộp thư, push và mở đúng hội thoại. | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-19](https://github.com/L02-VibeCode/StudentMart/issues/20), [TASK-20](https://github.com/L02-VibeCode/StudentMart/issues/21), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |
| 4. Hoàn thiện để pilot | Verify tùy chọn, báo cáo/chặn, bản nháp, xử lý lỗi và đo lường. | [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19), [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23), [TASK-23](https://github.com/L02-VibeCode/StudentMart/issues/24), [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26) |
| 5. Nghiệm thu và thử nghiệm | Kiểm thử chuỗi giá trị, chuẩn bị tin thật và thu phản hồi. | [TASK-24](https://github.com/L02-VibeCode/StudentMart/issues/25), [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9), [TASK-09](https://github.com/L02-VibeCode/StudentMart/issues/10) |

Thứ tự trên thể hiện quan hệ ưu tiên, không phải các đợt phát hành độc lập. Push và verify tùy chọn vẫn phải hoàn tất trong MVP đầu tiên.

## 9. Điều kiện sẵn sàng pilot

MVP đủ điều kiện thử nghiệm khi:

1. Người dùng chưa verify có thể đăng tin, tìm tin và chat.
2. Tin bán, tìm mua và trao đổi hiển thị đúng thông tin theo loại; chủ tin có thể sửa hoặc đóng tin.
3. Tìm kiếm và bộ lọc trả kết quả đúng theo điều kiện đã chọn.
4. Hội thoại gắn đúng tin và chỉ người có quyền được truy cập.
5. Push tin nhắn hoạt động trên thiết bị thật khi quyền và điều kiện hệ điều hành cho phép; chạm thông báo mở đúng hội thoại.
6. Từ chối thông báo không làm lỗi chat; đăng xuất hoặc đổi tài khoản không để lộ nội dung của tài khoản cũ.
7. OTP sai hoặc hết hạn không cấp nhãn verify; trạng thái xác thực được giải thích rõ.
8. Báo cáo/chặn và xử lý quản trị tối thiểu hoạt động.
9. Lỗi mạng không làm mất nội dung đang nhập hoặc tạo tin/tin nhắn trùng khi thử lại.
10. Có thể ghi nhận tác vụ, liên hệ và kết quả tin để đánh giá pilot.

Đạt điều kiện kỹ thuật chỉ xác nhận sản phẩm có thể đem thử nghiệm. Giá trị sản phẩm được đánh giá tiếp qua khả năng tìm thấy tin phù hợp, liên hệ hữu ích và phản hồi của người có nhu cầu thật.

---

[Evidence Evaluation](Evidence-Evaluation) · [Product Decisions](Product-Decisions) · [User Stories](User-Stories) · [Critical User Flows](Critical-User-Flows) · [Project Plan](Project-Plan) · [Traceability](Traceability)