## Tổng quan

StudentMart là ứng dụng mobile hỗ trợ sinh viên mua, bán và trao đổi đồ đã qua sử dụng trong cùng cộng đồng sinh viên.

Định hướng ban đầu của dự án là tạo một nơi tập trung hơn cho các giao dịch đồ cũ của sinh viên, thay vì để tin đăng nằm rải rác trên nhiều group mạng xã hội hoặc nền tảng mua bán chung.

## Vấn đề cần giải quyết

Sinh viên thường có những món đồ không còn sử dụng nhưng gặp khó khăn khi tìm người mua phù hợp. Ngược lại, nhiều sinh viên muốn mua đồ đã qua sử dụng với mức giá hợp lý nhưng phải mất thời gian tìm kiếm, kiểm tra độ phù hợp và liên hệ người bán qua nhiều kênh khác nhau.

Vấn đề thường thể hiện ở các điểm sau:

- Tin đăng dễ bị trôi hoặc bị lẫn với nhiều nội dung không liên quan.
- Người mua khó tìm được đồ phù hợp trong khu vực gần mình.
- Việc giao dịch với người lạ có thể thiếu cảm giác tin cậy.
- Người bán phải tự đăng tin và trả lời trên nhiều nền tảng khác nhau.

## Người dùng mục tiêu

| Nhóm người dùng | Nhu cầu dự kiến | Bối cảnh cần xác minh |
|---|---|---|
| Sinh viên cần mua | Tìm đồ còn phù hợp nhu cầu và ngân sách, có thể đi xem thuận tiện | Bắt đầu học kỳ, cần tài liệu hoặc thiết bị, bổ sung đồ dùng |
| Sinh viên cần bán | Thanh lý đồ không còn sử dụng và tìm người quan tâm gần khu vực của mình | Chuyển chỗ ở, thay thiết bị, kết thúc môn học |
| Sinh viên muốn trao đổi | Tìm người có món đồ phù hợp để đổi, có thể kèm bù chênh lệch do hai bên thỏa thuận | Đổi giáo trình, sách hoặc đồ dùng không còn phù hợp |
| Sinh viên đăng tìm mua | Mô tả nhu cầu khi chưa tìm thấy tin bán phù hợp | Cần đúng phiên bản sách hoặc loại thiết bị |
| Quản trị viên | Xử lý tin vi phạm, báo cáo và khiếu nại về nội dung | Vận hành thử nghiệm cộng đồng |

Một tài khoản có thể vừa mua vừa bán; không tách thành hai loại tài khoản cố định. Quản trị viên là vai trò vận hành, không phải khách hàng mục tiêu chính.
Người dùng có thể chụp ảnh và đăng sản phẩm ngay tại phòng trọ hoặc ký túc xá. Người mua thường tìm kiếm sản phẩm trên điện thoại vào những khoảng thời gian ngắn, sau đó liên hệ trực tiếp với người bán để trao đổi về giá và địa điểm nhận hàng.

## Cách người dùng đang giải quyết

Các lựa chọn phổ biến hiện nay gồm:

- Facebook Marketplace.
- Group Facebook mua bán của trường hoặc khu vực.
- Chợ Tốt.
- Zalo, bạn bè hoặc người quen.

Những cách này đã giúp người dùng tiếp cận nhiều người, nhưng chưa chắc phù hợp với bối cảnh giao dịch trong cộng đồng sinh viên. Nhóm cần tiếp tục nghiên cứu để xác định rõ những khó khăn thực tế mà người dùng gặp phải khi sử dụng các lựa chọn này.

## Hướng giải pháp đề xuất

StudentMart tổ chức tin theo loại **bán / tìm mua / trao đổi**, danh mục và khu vực giao dịch. Người dùng có thể xem hồ sơ người đăng, liên hệ trong ứng dụng, báo cáo hoặc chặn người dùng khác. Xác thực email trường là tùy chọn nếu người dùng có địa chỉ phù hợp và nguồn lực triển khai khả thi.

Mô hình là **C2C — giao dịch giữa các cá nhân**, vì các cá nhân giao dịch với nhau. Ứng dụng không sở hữu kho hàng và không đóng vai trò người bán. Đây không phải B2B. MVP không có giỏ hàng, thanh toán qua nền tảng, quản lý vận chuyển hoặc cơ chế giữ tiền.

Hướng giải pháp tập trung vào:

- Các danh mục sản phẩm phù hợp với nhu cầu sinh viên.
- Giao dịch trong cùng trường hoặc khu vực gần nhau.
- Khả năng xác thực tài khoản sinh viên để tăng độ tin cậy.
- Luồng đăng bán và tìm kiếm đơn giản trên thiết bị mobile.

**Giá trị đề xuất cần kiểm chứng:** giúp sinh viên tìm món đồ và đối tác giao dịch trong khu vực thuận tiện, với thông tin đủ rõ để chủ động quyết định liên hệ và gặp trực tiếp.

## Phạm vi ban đầu
| Ý tưởng ban đầu | Điều chỉnh đề xuất | Lý do |
|---|---|---|
| Ứng dụng giảm rủi ro lừa đảo | Hỗ trợ nhận biết thông tin và xử lý nội dung đáng ngờ | Chưa có bằng chứng về hiệu quả giảm lừa đảo; không kiểm soát thanh toán và chất lượng hàng |
| Chứng nhận người bán | Nhãn “Đã xác thực email trường” và giải thích giới hạn | Kiểm tra quyền truy cập email không chứng nhận uy tín hoặc tình trạng hàng |
| Phục vụ toàn bộ Làng Đại học ngay | Thử nghiệm một cộng đồng nhỏ trước | Cần đủ người bán và người mua trong cùng khu vực |
| B2B | C2C | Hai bên giao dịch là cá nhân |

Các điều chỉnh này là quyết định phạm vi và cách diễn đạt. Chúng không thay thế nghiên cứu người dùng.
Nhóm chưa hướng đến việc xây dựng một marketplace lớn cho mọi đối tượng. Giai đoạn đầu sẽ tập trung vào một cộng đồng sinh viên hoặc một khu vực cụ thể để kiểm chứng nhu cầu, hành vi đăng bán và khả năng tạo đủ tin đăng cho người mua.