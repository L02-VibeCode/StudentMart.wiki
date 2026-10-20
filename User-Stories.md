# User Stories

Các User Story mô tả mục tiêu và giá trị của người dùng trong phạm vi MVP. Mỗi story được liên kết theo chuỗi:

**Evidence / Giả định → Nhu cầu → Requirement → User Story → Tính năng MVP**

Các mã US01–US12 được giữ theo danh sách hiện tại; US13 bổ sung nhu cầu nhận thông báo tin nhắn. Tính năng chưa có bằng chứng trực tiếp được ghi rõ là giả định hoặc yêu cầu phạm vi.

## 1. Căn cứ xây dựng

| Nguồn | Nội dung sử dụng |
|---|---|
| Q6–Q8 | Nhóm hàng và khoảng giá được người trả lời lựa chọn. |
| Q10 | Khó khăn khi bán, gồm tin trôi và hỏi rồi không phản hồi. |
| Q11 | Sự cố tự báo cáo liên quan đến thông tin hàng và người giao dịch. |
| Q13 | Hành vi chụp ảnh để đăng ngay hoặc lưu đăng sau. |
| Q14–Q15 | Kênh liên lạc và thời gian phản hồi tự báo cáo. |
| Q16–Q17 | Cách đánh giá người giao dịch và mức chấp nhận OTP; Q17 có giới hạn do cách hỏi dẫn dắt. |
| Q18–Q19 | Lựa chọn giả định về khoảng cách và mức chấp nhận gặp trực tiếp. |
| A1 | Khó khăn tìm tin hoặc người giao dịch phù hợp; cần nghiên cứu thêm. |
| A2 | Giá trị của verify tùy chọn; chưa được xác nhận. |
| A3 | Sự phù hợp của giao dịch gần; giữ để thử nghiệm. |
| Giả định bổ sung | Nhu cầu đăng tìm mua/trao đổi và hiệu quả của các chức năng hỗ trợ chưa được khảo sát xác nhận trực tiếp. |
| Yêu cầu phạm vi | Tài khoản, phân quyền, push tin nhắn, báo cáo/chặn và khả năng phục hồi khi gián đoạn. |

Nguồn chi tiết: [User and Market Research](User-and-Market-Research) và [Evidence Evaluation](Evidence-Evaluation).

## 2. Danh sách User Stories

### US01 — Tạo và truy cập tài khoản

**Là sinh viên, tôi muốn tạo và truy cập tài khoản để quản lý tin đăng và tiếp tục các cuộc trò chuyện của mình.**

**Tiêu chí chấp nhận**

- Có thể đăng ký, đăng nhập và đăng xuất.
- Tin đăng và hội thoại được gắn với đúng tài khoản.
- Đăng tin và liên hệ yêu cầu đăng nhập, nhưng không bắt buộc verify email trường.
- Thông tin đăng nhập sai hoặc phiên hết hạn có thông báo và hướng xử lý rõ ràng.
- Sau khi đăng xuất, người khác không thể tiếp tục truy cập dữ liệu riêng của tài khoản.

**Truy vết:** Yêu cầu tài khoản và phân quyền → UN01: quản lý hoạt động cá nhân → R01: xác thực tài khoản và kiểm soát truy cập → US01 → Tài khoản và hồ sơ cơ bản.

### US02 — Đăng món đồ cần bán

**Là sinh viên có đồ không còn sử dụng, tôi muốn đăng ảnh, tình trạng, giá và khu vực giao dịch để người quan tâm có đủ thông tin trước khi liên hệ.**

**Tiêu chí chấp nhận**

- Có thể nhập tên, danh mục, ảnh, tình trạng, giá, mô tả và khu vực thuộc danh sách hỗ trợ.
- Các lỗi hoặc khuyết điểm đã biết có thể được mô tả trong thông tin món đồ.
- Thiếu hoặc sai trường bắt buộc được thông báo tại vị trí cần sửa.
- Có thể chọn ảnh sẵn có khi không sử dụng camera.
- Chỉ báo đăng thành công sau khi hệ thống xác nhận lưu tin.
- Tin được hiển thị với loại Bán và trạng thái Đang mở.

**Truy vết:** Q10–Q11, Q13 và A1 → UN02: trình bày món đồ rõ ràng → R02: tạo tin bán có cấu trúc → US02 → Đăng tin bán.

### US03 — Đăng tin tìm mua

**Là sinh viên chưa tìm được món đồ phù hợp, tôi muốn đăng nhu cầu và ngân sách để người có món đồ đáp ứng yêu cầu có thể liên hệ với tôi.**

**Tiêu chí chấp nhận**

- Tin có loại Tìm mua, tên món cần tìm, danh mục, yêu cầu và khu vực mong muốn.
- Có thể bổ sung ngân sách; ảnh tham khảo không bắt buộc.
- Không yêu cầu ảnh của món đồ đang sở hữu.
- Người quan tâm có thể mở hội thoại gắn với tin.
- Chủ tin có thể đánh dấu Đã tìm được hoặc đóng tin.

**Truy vết:** Giả định nhu cầu chủ động đăng tìm mua → UN03: công khai nhu cầu chưa được đáp ứng → R03: hỗ trợ tin tìm mua → US03 → Biến thể Tìm mua của tin đăng.

### US04 — Đăng tin trao đổi

**Là sinh viên có món đồ muốn đổi, tôi muốn mô tả món đang có và món mong muốn để tìm người có nhu cầu trao đổi phù hợp.**

**Tiêu chí chấp nhận**

- Tin có loại Trao đổi, ảnh, mô tả, tình trạng món đang có và khu vực giao dịch.
- Có trường mô tả món hoặc điều kiện mong muốn khi trao đổi.
- Hai bên có thể thỏa thuận chi tiết và khoản bù thêm qua chat.
- Không tạo đơn hàng, giữ tiền hoặc tự động ghép trao đổi.
- Chủ tin có thể đánh dấu Đã trao đổi hoặc đóng tin.

**Truy vết:** Giả định nhu cầu trao đổi đồ → UN04: tìm người có nhu cầu đổi phù hợp → R04: hỗ trợ tin trao đổi → US04 → Biến thể Trao đổi của tin đăng.

## US05 — Tìm tin phù hợp

**Là sinh viên đang tìm đồ, tôi muốn duyệt, tìm kiếm và lọc tin theo nhu cầu và khu vực để tập trung vào những lựa chọn phù hợp.**

### Tiêu chí chấp nhận

- Có thể duyệt danh sách và tìm theo từ khóa.
- Có thể kết hợp bộ lọc loại tin, danh mục và khu vực giao dịch.
- Khu vực được chọn thủ công từ danh sách phục vụ; không bắt buộc cấp quyền vị trí.
- Bộ lọc khoảng giá áp dụng cho giá bán hoặc ngân sách được khai báo.
- Khi áp dụng bộ lọc giá, chỉ hiển thị tin có giá hoặc ngân sách nằm trong khoảng đã chọn. Tin không khai báo giá/ngân sách được loại khỏi kết quả lọc giá.
- Khi không áp dụng bộ lọc giá, tin không có giá/ngân sách vẫn có thể xuất hiện nếu đáp ứng các điều kiện khác. Thông tin chưa khai báo không được hiển thị thành giá 0 hoặc “miễn phí”.
- Danh sách tin đang mở không hiển thị tin đã hoàn tất, đóng hoặc bị gỡ.
- Khi không có kết quả, có thể điều chỉnh hoặc xóa bộ lọc, chuyển sang đăng tìm mua hoặc kết thúc tìm kiếm.
- Khi tải dữ liệu thất bại, hiển thị lỗi và cho phép thử lại; không trình bày lỗi tải như một kết quả tìm kiếm rỗng.

**Truy vết:** SV1-Q06–Q08, SV1-Q10, SV1-Q18 và A1/A3 → UN05: tìm lựa chọn phù hợp nhu cầu và khu vực → R05: duyệt, tìm kiếm và lọc tin → US05 → Danh sách và tìm kiếm → UF01 → TASK-05, TASK-15.

### US06 — Xem thông tin trước khi liên hệ

**Là sinh viên quan tâm đến một tin, tôi muốn xem đầy đủ thông tin và hồ sơ chủ tin để quyết định có nên liên hệ hay không.**

**Tiêu chí chấp nhận**

- Hiển thị nội dung phù hợp với loại Bán, Tìm mua hoặc Trao đổi.
- Hiển thị khu vực, trạng thái tin và thông tin hồ sơ cơ bản của chủ tin.
- Thông tin trường tự khai được phân biệt với trạng thái email đã xác thực.
- Không công khai email trường hoặc địa chỉ riêng của người dùng.
- Nhãn verify có giải thích về phạm vi xác thực.
- Nếu tin đã đóng hoặc bị gỡ trong lúc xem, trạng thái được cập nhật và không cho bắt đầu hội thoại mới.

**Truy vết:** Q11, Q16 và A1/A2 → UN06: có đủ thông tin để cân nhắc liên hệ → R06: hiển thị chi tiết tin và hồ sơ đúng trạng thái → US06 → Chi tiết tin và hồ sơ chủ tin.

## US07 — Liên hệ theo tin đăng

**Là sinh viên quan tâm đến một tin, tôi muốn trao đổi với chủ tin trong một hội thoại gắn với món đồ để làm rõ thông tin và thỏa thuận giao dịch.**

### Tiêu chí chấp nhận

- Người dùng cần đăng nhập để liên hệ; không bắt buộc verify email trường.
- Không cho phép người dùng tạo hội thoại với chính mình.
- Chỉ tạo hội thoại mới từ tin đang mở, khi các tài khoản còn quyền tương tác và không có quan hệ chặn.
- Cùng một cặp người dùng và một tin sử dụng lại hội thoại đã tồn tại, không tạo hội thoại trùng.
- Hội thoại thể hiện rõ tin đang được trao đổi và trạng thái hiện tại của tin.
- Hai bên có thể gửi, xem tin nhắn văn bản, lịch sử và trạng thái chưa đọc.
- Chỉ người tham gia có quyền được truy cập hội thoại; quyền gửi được kiểm tra lại khi gửi tin nhắn.
- Hội thoại đã tồn tại có thể tiếp tục sau khi tin hoàn tất hoặc được chủ tin đóng, nếu người dùng còn quyền và không có quan hệ chặn. Việc kết thúc tin không tự động kết thúc hội thoại.
- Tin nhắn được phân biệt thành đang gửi, đã gửi hoặc gửi lỗi. Chỉ hiển thị “đã gửi” sau khi máy chủ xác nhận lưu.
- “Đã gửi” không đồng nghĩa người nhận đã đọc, phản hồi hoặc hoàn tất giao dịch.
- Khi gửi lỗi hoặc chưa nhận được xác nhận, nội dung được giữ để thử lại. Thử lại cùng một tin nhắn không tạo bản sao ngoài ý muốn.
- Quan hệ chặn hoặc hạn chế quyền ngăn gửi tin nhắn mới; lịch sử trước đó được giữ theo quyền truy cập.

**Truy vết:** SV1-Q14–Q15, A1/A3 và giả định chat theo tin giúp duy trì ngữ cảnh → UN07: trao đổi thông tin và thỏa thuận thuận tiện → R07: hội thoại riêng gắn với tin → US07 → Chat theo tin → UF01, UF02b, UF04 → TASK-06, TASK-21.


### US08 — Quản lý nội dung và trạng thái tin

**Là chủ tin, tôi muốn sửa, gỡ hoặc cập nhật kết quả tin để người khác biết thông tin hiện tại và tránh liên hệ khi nhu cầu đã kết thúc.**

**Tiêu chí chấp nhận**

- Chỉ chủ tin được sửa hoặc đóng tin của mình; quản trị viên xử lý theo quyền riêng.
- Có thể sửa thông tin và xác nhận trước khi gỡ hoặc đóng tin.
- Phân biệt hoàn tất nhu cầu với đóng tin khi không còn muốn giao dịch.
- Kết quả hiển thị phù hợp: Đã bán, Đã tìm được hoặc Đã trao đổi.
- Tin không còn mở được loại khỏi danh sách tin đang có nhu cầu.
- Trạng thái hoàn tất thể hiện cập nhật của chủ tin, không được trình bày như giao dịch đã được nền tảng xác minh.
- Chủ tin không thể tự khôi phục tin bị quản trị viên gỡ.

**Truy vết:** Q11 có tình huống món đồ đã bán; giả định trạng thái rõ giúp giảm liên hệ không phù hợp → UN08: biết tin còn nhu cầu hay không → R08: quản lý nội dung và vòng đời tin → US08 → Quản lý tin và trạng thái.

### US09 — Xác thực email trường tùy chọn

**Là sinh viên có quyền truy cập email trường được hỗ trợ, tôi muốn tự nguyện xác thực email để hồ sơ hiển thị rõ tín hiệu xác thực này cho người khác.**

**Tiêu chí chấp nhận**

- Có thể bỏ qua xác thực mà vẫn đăng tin và chat.
- Chỉ email thuộc miền được hỗ trợ và OTP hợp lệ mới được cấp nhãn.
- OTP sai, hết hạn hoặc yêu cầu gửi lại bị giới hạn có thông báo rõ ràng.
- Đổi email xác thực làm mất nhãn cho đến khi email mới được xác thực.
- Email không được công khai trên hồ sơ.
- Nhãn không được diễn giải là bảo đảm người dùng trung thực, đang là sinh viên hoặc món hàng đạt chất lượng.

**Truy vết:** Q16–Q17 và A2, với giới hạn về cách hỏi Q17 → UN09: cung cấp tín hiệu xác thực minh bạch → R09: verify email trường tùy chọn → US09 → Xác thực email và nhãn verify.

### US10 — Báo cáo và chặn tương tác

**Là người gặp nội dung đáng ngờ hoặc liên hệ không mong muốn, tôi muốn báo cáo và chặn tài khoản để kiểm soát tương tác và đề nghị xem xét vi phạm.**

**Tiêu chí chấp nhận**

- Có thể báo cáo tin hoặc tài khoản với lý do và mô tả bổ sung.
- Có xác nhận khi gửi báo cáo thành công; lỗi gửi cho phép thử lại.
- Gửi báo cáo không tự động kết luận tài khoản hoặc tin vi phạm.
- Có thể chặn liên hệ; không nhận tin nhắn hoặc push mới từ tương tác đã bị chặn.
- Lịch sử hội thoại trước đó vẫn được truy cập theo quyền để xem lại hoặc cung cấp nội dung báo cáo.

**Truy vết:** Q11 và nhu cầu vận hành pilot → UN10: kiểm soát tương tác và đề nghị xử lý → R10: báo cáo nội dung/tài khoản và chặn liên hệ → US10 → Báo cáo và chặn.

### US11 — Xử lý báo cáo

**Là quản trị viên, tôi muốn xem báo cáo và ghi lại quyết định xử lý để nội dung vi phạm được xử lý nhất quán và có căn cứ.**

**Tiêu chí chấp nhận**

- Chỉ tài khoản có quyền quản trị được truy cập chức năng xử lý.
- Báo cáo thể hiện đối tượng bị báo cáo, lý do và nội dung liên quan trong phạm vi được phép.
- Có thể ghi nhận không vi phạm, gỡ tin hoặc hạn chế tài khoản.
- Quyết định lưu người xử lý, thời điểm và lý do.
- Chỉ có báo cáo chưa đủ để tự động áp dụng hình phạt.
- Việc xử lý tin hoặc tài khoản có hiệu lực ở các chức năng liên quan.

**Truy vết:** Nhu cầu xử lý báo cáo phát sinh từ US10 và yêu cầu vận hành pilot → UN11: giải quyết báo cáo có căn cứ → R11: quản trị và lưu quyết định xử lý → US11 → Quản trị tối thiểu.

### US12 — Tiếp tục nội dung khi bị gián đoạn

**Là sinh viên đang soạn tin, tôi muốn tiếp tục nội dung đã nhập sau khi bị gián đoạn hoặc gặp lỗi mạng để không phải làm lại từ đầu.**

**Tiêu chí chấp nhận**

- Có bản nháp cục bộ để tiếp tục tin chưa đăng.
- Nội dung được giữ khi đăng thất bại; trạng thái bản nháp được phân biệt với tin đã đăng.
- Ảnh chưa tải thành công có trạng thái rõ và có thể chọn hoặc tải lại.
- Thử đăng lại cùng một lần gửi không tạo tin trùng ngoài ý muốn.
- Không cam kết đồng bộ bản nháp giữa nhiều thiết bị.

**Truy vết:** Q13 và giả định về phiên sử dụng mobile bị gián đoạn → UN12: tiếp tục công việc mà không mất nội dung → R12: lưu bản nháp và phục hồi sau lỗi → US12 → Bản nháp và xử lý lỗi mạng.

## US13 — Nhận biết và tiếp tục hội thoại

**Là người đang trao đổi về một tin, tôi muốn được thông báo khi có tin nhắn mới để quay lại hội thoại và phản hồi thuận tiện.**

### Tiêu chí chấp nhận

- Push tin nhắn được triển khai trong MVP đầu tiên; người dùng có thể cho phép hoặc từ chối quyền nhận thông báo.
- Tin nhắn được máy chủ lưu trước khi phát sinh yêu cầu gửi push. Lỗi gửi push không làm mất tin nhắn trong hội thoại.
- Khi đủ điều kiện về quyền, kết nối và hệ điều hành, hệ thống gửi push cho người nhận có quyền.
- Thông báo trên màn hình khóa sử dụng nội dung chung, chẳng hạn “Bạn có tin nhắn mới”; không chứa nội dung trao đổi hoặc thông tin nhạy cảm.
- Chạm thông báo mở đúng hội thoại sau khi kiểm tra phiên đăng nhập và quyền truy cập hiện tại.
- Thông báo cũ cũng phải được kiểm tra quyền khi mở; việc từng nhận thông báo không bảo đảm còn quyền xem hội thoại.
- Nếu chưa đăng nhập, người dùng cần đăng nhập trước khi xem nội dung riêng. Nếu tài khoản hiện tại không có quyền, không hiển thị hội thoại.
- Nếu hội thoại không còn truy cập được, có thông báo phù hợp và cho phép quay về hộp thư.
- Từ chối quyền hoặc không nhận được push vẫn có thể xem tin mới, trạng thái chưa đọc và trả lời trong hộp thư.
- Khi đang mở đúng hội thoại, tin mới được cập nhật trong hội thoại, không tạo thêm thông báo trùng gây nhiễu.
- Đăng xuất hoặc đổi tài khoản phải cập nhật liên kết thiết bị nhận push; không gửi thông báo mới của tài khoản trước đến phiên hiện tại.
- Quan hệ chặn hoặc hạn chế quyền ngăn phát sinh tin nhắn và push mới trái quyền.

**Truy vết:** SV1-Q14–Q15, giả định thông báo hỗ trợ tiếp tục trao đổi và yêu cầu push trong MVP đầu tiên → UN13: nhận biết tin mới khi không mở app → R13: push và điều hướng an toàn đến hội thoại → US13 → Thông báo tin nhắn → UF04 → TASK-17, TASK-19, TASK-20, TASK-21.

## 3. Mapping với công việc triển khai

| User Story | Công việc liên quan |
|---|---|
| US01 — Tài khoản | [TASK-16](https://github.com/L02-VibeCode/StudentMart/issues/17) |
| US02 — Đăng bán | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) |
| US03 — Tìm mua | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US04 — Trao đổi | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US05 — Tìm tin | [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16) |
| US06 — Chi tiết tin | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US07 — Chat | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |
| US08 — Quản lý tin | [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US09 — Verify | [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16), [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18), [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19) |
| US10–US11 — Báo cáo và quản trị | [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) |
| US12 — Bản nháp | [TASK-23](https://github.com/L02-VibeCode/StudentMart/issues/24) |
| US13 — Push | [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18), [TASK-19](https://github.com/L02-VibeCode/StudentMart/issues/20), [TASK-20](https://github.com/L02-VibeCode/StudentMart/issues/21), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |

Các tiêu chí được dùng làm căn cứ cho [TASK-24 — Kiểm thử tích hợp và nghiệm thu MVP](https://github.com/L02-VibeCode/StudentMart/issues/25).

---

[Critical Assumptions](Critical-Assumptions) · [Evidence Evaluation](Evidence-Evaluation) · [MVP Scope](MVP-Scope) · [Critical User Flows](Critical-User-Flows) · [Traceability](Traceability)