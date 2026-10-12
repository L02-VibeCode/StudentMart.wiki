<p>User stories dưới đây được xây dựng từ chuỗi giá trị MVP của StudentMart: người bán đăng tin → người mua tìm sản phẩm → liên hệ → hai bên tự giao dịch trực tiếp.</p>

<h2>Liên hệ từ evidence đến tính năng</h2>

<table>
  <thead>
    <tr>
      <th>Evidence / nhu cầu cần kiểm chứng</th>
      <th>User story liên quan</th>
      <th>Tính năng MVP</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sinh viên khó tìm đúng món đồ cũ giữa các bài đăng rời rạc và không có cấu trúc.</td>
      <td>US-03, US-04, US-05</td>
      <td>Duyệt tin, tìm kiếm, lọc và xem chi tiết tin đăng.</td>
    </tr>
    <tr>
      <td>Người bán cần thanh lý đồ nhanh, không muốn phải đăng lặp lại trên nhiều kênh.</td>
      <td>US-01, US-02</td>
      <td>Tạo tin đăng có ảnh, thông tin cơ bản và trạng thái sản phẩm.</td>
    </tr>
    <tr>
      <td>Giao dịch với người lạ có rủi ro; sinh viên có thể đánh giá cao cộng đồng gần và có xác thực.</td>
      <td>US-06, US-07</td>
      <td>Đăng nhập bằng email trường, chat cơ bản và khu vực giao dịch.</td>
    </tr>
    <tr>
      <td>Người mua không muốn liên hệ các món đã được bán.</td>
      <td>US-08</td>
      <td>Trạng thái Còn bán / Đã bán.</td>
    </tr>
  </tbody>
</table>

<h2>User stories</h2>

<table>
  <thead>
    <tr>
      <th>Mã</th>
      <th>User story</th>
      <th>Tiêu chí hoàn thành</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US-01</td>
      <td>Là một sinh viên có đồ không còn sử dụng, tôi muốn đăng một tin bán với ảnh, giá và mô tả để tìm người mua trong cộng đồng sinh viên.</td>
      <td>
        - Có thể thêm ảnh sản phẩm.<br>
        - Có thể nhập tên, danh mục, tình trạng, giá, mô tả ngắn và khu vực giao dịch.<br>
        - Tin được hiển thị trong danh sách sau khi đăng.
      </td>
    </tr>
    <tr>
      <td>US-02</td>
      <td>Là người bán, tôi muốn cập nhật món đồ thành Đã bán để tránh nhận thêm liên hệ không cần thiết.</td>
      <td>
        - Có thể chuyển trạng thái từ Còn bán sang Đã bán.<br>
        - Tin đã bán không còn xuất hiện như một sản phẩm đang có sẵn.
      </td>
    </tr>
    <tr>
      <td>US-03</td>
      <td>Là sinh viên đang cần mua đồ cũ, tôi muốn xem danh sách các tin đăng để biết hiện có những món nào phù hợp.</td>
      <td>
        - Hiển thị ảnh, tên sản phẩm, giá và khu vực cơ bản.<br>
        - Chỉ ưu tiên hiển thị các tin đang còn bán.
      </td>
    </tr>
    <tr>
      <td>US-04</td>
      <td>Là người mua, tôi muốn tìm kiếm và lọc tin đăng theo nhu cầu để không phải đọc từng bài đăng không liên quan.</td>
      <td>
        - Có thể tìm theo từ khóa.<br>
        - Có thể lọc theo danh mục, khoảng giá và khu vực.
      </td>
    </tr>
    <tr>
      <td>US-05</td>
      <td>Là người mua, tôi muốn xem đầy đủ thông tin một món đồ để quyết định có nên liên hệ người bán hay không.</td>
      <td>
        - Hiển thị ảnh, mô tả, tình trạng, giá và khu vực giao dịch.<br>
        - Có nút liên hệ người bán.
      </td>
    </tr>
    <tr>
      <td>US-06</td>
      <td>Là người mua hoặc người bán, tôi muốn liên hệ trực tiếp trong ứng dụng để hỏi thêm thông tin và thỏa thuận việc gặp mặt.</td>
      <td>
        - Có thể bắt đầu cuộc trò chuyện từ trang chi tiết tin đăng.<br>
        - Hai bên có thể gửi và xem tin nhắn văn bản cơ bản.
      </td>
    </tr>
    <tr>
      <td>US-07</td>
      <td>Là sinh viên, tôi muốn sử dụng email trường để đăng nhập để cảm thấy yên tâm hơn khi giao dịch với người khác trong cộng đồng.</td>
      <td>
        - Người dùng có thể đăng ký hoặc đăng nhập bằng email trường.<br>
        - Hệ thống chỉ áp dụng cho cộng đồng pilot đã chọn.
      </td>
    </tr>
    <tr>
      <td>US-08</td>
      <td>Là người mua, tôi muốn biết một món đồ còn bán hay đã bán để không mất thời gian liên hệ sai.</td>
      <td>
        - Trạng thái sản phẩm hiển thị rõ ràng.<br>
        - Tin đã bán được phân biệt với tin còn bán.
      </td>
    </tr>
  </tbody>
</table>

<h2>Critical User Flow 1: Người bán đăng tin</h2>

<table>
  <thead>
    <tr>
      <th>Bước</th>
      <th>Hành động của người dùng</th>
      <th>Phản hồi của hệ thống</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Người bán đăng nhập vào StudentMart bằng tài khoản thuộc cộng đồng pilot.</td>
      <td>Hiển thị trang chủ và nút Đăng bán.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Người bán chọn Đăng bán.</td>
      <td>Hiển thị biểu mẫu tạo tin đăng.</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Người bán thêm ảnh, tên sản phẩm, danh mục, tình trạng, giá, mô tả và khu vực giao dịch.</td>
      <td>Kiểm tra các trường bắt buộc và báo nếu thông tin chưa đầy đủ.</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Người bán bấm Đăng tin.</td>
      <td>Lưu tin với trạng thái Còn bán và hiển thị tin trong danh sách sản phẩm.</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Sau khi giao dịch trực tiếp thành công, người bán chọn Đã bán.</td>
      <td>Cập nhật trạng thái tin để người mua khác không tiếp tục liên hệ nhầm.</td>
    </tr>
  </tbody>
</table>

<h2>Critical User Flow 2: Người mua tìm và liên hệ người bán</h2>

<table>
  <thead>
    <tr>
      <th>Bước</th>
      <th>Hành động của người dùng</th>
      <th>Phản hồi của hệ thống</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Người mua đăng nhập và mở danh sách sản phẩm.</td>
      <td>Hiển thị các tin đang còn bán.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Người mua nhập từ khóa hoặc chọn bộ lọc danh mục, giá và khu vực.</td>
      <td>Hiển thị danh sách tin phù hợp với điều kiện tìm kiếm.</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Người mua chọn một tin đăng.</td>
      <td>Hiển thị ảnh, tình trạng, giá, mô tả và khu vực giao dịch của món đồ.</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Người mua chọn Liên hệ người bán và gửi tin nhắn.</td>
      <td>Tạo cuộc trò chuyện liên quan đến tin đăng để hai bên trao đổi.</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Hai bên tự thỏa thuận thời gian và địa điểm an toàn trong trường hoặc KTX; gặp trực tiếp để kiểm tra hàng và thanh toán.</td>
      <td>Giao dịch diễn ra ngoài ứng dụng trong phạm vi MVP.</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Người bán đánh dấu sản phẩm là Đã bán.</td>
      <td>Hệ thống cập nhật trạng thái sản phẩm và kết thúc chuỗi giá trị MVP.</td>
    </tr>
  </tbody>
</table>

<h2>Giới hạn của các user flows trong MVP</h2>

<p>- StudentMart chưa xử lý thanh toán online, giữ tiền trung gian, giao hàng hoặc giải quyết tranh chấp.</p>

<p>- Việc hẹn gặp và kiểm tra sản phẩm do hai bên tự thỏa thuận; nhóm khuyến khích giao dịch tại khu vực trường hoặc KTX.</p>

<p>- Email trường, khu vực giao dịch gần và chat trong ứng dụng là các giả định đang được kiểm chứng bằng khảo sát và pilot, nên có thể được điều chỉnh sau khi có evidence.</p>