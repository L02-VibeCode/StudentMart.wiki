<p>Project Plan mô tả cách nhóm chuyển các giả định và quyết định sản phẩm của StudentMart thành những công việc cụ thể trên GitHub Project board.</p>

<h2>Cách quản lý công việc</h2>

<p>- Toàn bộ công việc được tạo thành task trên GitHub Project board của tổ chức L02-VibeCode.</p>

<p>- Mỗi task có mô tả ngắn, trạng thái, người phụ trách và milestone tương ứng.</p>

<p>- Nhóm ưu tiên hoàn thành và kiểm chứng core value path trước khi phát triển các tính năng mở rộng.</p>

<p>- Người phụ trách được gán trực tiếp trên GitHub Project board trước khi bắt đầu thực hiện task.</p>

<h2>Milestones dự kiến</h2>

<table>
  <thead>
    <tr>
      <th>Milestone</th>
      <th>Mục tiêu</th>
      <th>Kết quả cần có</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>M1 - Product Discovery & Foundation</td>
      <td>Hiểu problem, target user, alternatives và các giả định quan trọng.</td>
      <td>
        - Wiki Assignment 1 hoàn chỉnh.<br>
        - Evidence Plan và khảo sát người dùng.<br>
        - Project board có backlog, task, owner và trạng thái.
      </td>
    </tr>
    <tr>
      <td>M2 - MVP Core Flow</td>
      <td>Xây dựng chuỗi giá trị tối thiểu của StudentMart.</td>
      <td>
        - Người bán tạo được tin đăng.<br>
        - Người mua tìm, lọc và xem chi tiết tin.<br>
        - Người mua liên hệ được người bán.<br>
        - Người bán cập nhật được trạng thái Đã bán.
      </td>
    </tr>
    <tr>
      <td>M3 - Pilot & Revision</td>
      <td>Cho người dùng thật thử MVP và điều chỉnh dựa trên evidence.</td>
      <td>
        - Pilot trong một cộng đồng sinh viên nhỏ.<br>
        - Ghi nhận số tin đăng, lượt liên hệ và giao dịch được xác nhận.<br>
        - Quyết định Keep, Revise hoặc thu hẹp hướng sản phẩm.
      </td>
    </tr>
  </tbody>
</table>

<h2>Backlog ban đầu</h2>

<table>
  <thead>
    <tr>
      <th>Mã task</th>
      <th>Công việc</th>
      <th>Milestone</th>
      <th>Người phụ trách</th>
      <th>Trạng thái ban đầu</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TASK-01</td>
      <td>Tổng hợp và phân tích kết quả khảo sát StudentMart.</td>
      <td>M1 - Product Discovery & Foundation</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-02</td>
      <td>Cập nhật Evidence Evaluation và các quyết định sản phẩm từ kết quả khảo sát.</td>
      <td>M1 - Product Discovery & Foundation</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-03</td>
      <td>Thiết kế dữ liệu và giao diện tạo tin đăng.</td>
      <td>M2 - MVP Core Flow</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-04</td>
      <td>Xây dựng chức năng tạo, lưu và hiển thị tin đăng.</td>
      <td>M2 - MVP Core Flow</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-05</td>
      <td>Xây dựng chức năng duyệt tin, tìm kiếm và lọc sản phẩm.</td>
      <td>M2 - MVP Core Flow</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-06</td>
      <td>Xây dựng trang chi tiết tin và chức năng liên hệ cơ bản giữa người mua và người bán.</td>
      <td>M2 - MVP Core Flow</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-07</td>
      <td>Xây dựng chức năng cập nhật trạng thái Còn bán và Đã bán.</td>
      <td>M2 - MVP Core Flow</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-08</td>
      <td>Chuẩn bị dữ liệu tin đăng mẫu và kế hoạch pilot trong cộng đồng sinh viên.</td>
      <td>M3 - Pilot & Revision</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>TASK-09</td>
      <td>Thực hiện pilot, ghi nhận evidence và đề xuất các thay đổi sau pilot.</td>
      <td>M3 - Pilot & Revision</td>
      <td>Gán trên Project board</td>
      <td>To do</td>
    </tr>
  </tbody>
</table>

<h2>Traceability: từ quyết định sản phẩm đến planned work</h2>

<table>
  <thead>
    <tr>
      <th>Evidence / quyết định sản phẩm</th>
      <th>Nhu cầu người dùng</th>
      <th>Requirement / User story</th>
      <th>Task phát triển liên quan</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sinh viên gặp khó khăn khi tìm hoặc lọc đồ cũ trên các kênh có nội dung rời rạc.</td>
      <td>Tìm đúng món đồ phù hợp nhanh hơn.</td>
      <td>US-03, US-04, US-05: duyệt tin, tìm kiếm, lọc và xem chi tiết.</td>
      <td>TASK-05</td>
    </tr>
    <tr>
      <td>Người bán cần thanh lý đồ nhanh và không muốn đăng bài thủ công trên nhiều kênh.</td>
      <td>Tạo tin bán đầy đủ thông tin trong ít bước.</td>
      <td>US-01: đăng tin có ảnh, giá, tình trạng và khu vực.</td>
      <td>TASK-03, TASK-04</td>
    </tr>
    <tr>
      <td>Người mua và người bán cần trao đổi trước khi hẹn giao dịch trực tiếp.</td>
      <td>Liên hệ và thỏa thuận thuận tiện.</td>
      <td>US-06: liên hệ cơ bản trong ứng dụng.</td>
      <td>TASK-06</td>
    </tr>
    <tr>
      <td>Người mua không muốn mất thời gian liên hệ món đồ đã bán.</td>
      <td>Biết chính xác trạng thái hiện tại của sản phẩm.</td>
      <td>US-02, US-08: cập nhật và hiển thị trạng thái sản phẩm.</td>
      <td>TASK-07</td>
    </tr>
    <tr>
      <td>Nhóm chưa biết liệu sinh viên có sẵn sàng dùng app mới thay vì Facebook hoặc Chợ Tốt.</td>
      <td>Có đủ nguồn cung và nhu cầu thực tế trong pilot.</td>
      <td>Evidence Plan, User/Market Research và Evidence Evaluation.</td>
      <td>TASK-01, TASK-02, TASK-08, TASK-09</td>
    </tr>
  </tbody>
</table>

<h2>Nguyên tắc cập nhật board</h2>

<p>- Mỗi task cần có một người phụ trách cụ thể trước khi bắt đầu làm.</p>

<p>- Khi bắt đầu, task được chuyển từ To do sang In progress.</p>

<p>- Chỉ chuyển sang Done khi có kết quả có thể kiểm tra, ví dụ: trang Wiki hoàn chỉnh, chức năng chạy được hoặc báo cáo evidence đã cập nhật.</p>

<p>- Nếu kết quả khảo sát làm thay đổi một giả định quan trọng, nhóm cập nhật lại Evidence Evaluation, MVP Scope và các task bị ảnh hưởng.</p>