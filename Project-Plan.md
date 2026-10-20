# Project Plan — Kế hoạch dự án

## 1. Nền tảng dự án

| Thành phần | Đường dẫn | Mục đích |
|---|---|---|
| GitHub Organization | [L02-VibeCode](https://github.com/L02-VibeCode) | Quản lý thành viên, repository và quyền cộng tác. |
| Repository | [StudentMart](https://github.com/L02-VibeCode/StudentMart) | Lưu mã nguồn, cấu hình và Issue. |
| GitHub Wiki | [StudentMart Wiki](https://github.com/L02-VibeCode/StudentMart/wiki) | Lưu định hướng, nghiên cứu, phạm vi và quyết định sản phẩm. |
| GitHub Project | [StudentMart Project](https://github.com/orgs/L02-VibeCode/projects/1) | Theo dõi backlog, phân công, trạng thái và tiến độ. |

Tất cả thành viên phải tham gia Organization bằng tài khoản GitHub cá nhân. Quyền truy cập repository và Project được cấp theo công việc được phân công.

Theo thông tin hiện có, Organization, repository và Project đã được tạo; chưa bắt đầu triển khai ứng dụng. Danh sách thành viên đã tham gia, Assignee và tiến độ từng Issue cần được đối chiếu trực tiếp trên GitHub.

## 2. Phân công trách nhiệm

Mỗi Issue đang được cam kết thực hiện cần có một người chịu trách nhiệm chính. Một thành viên có thể đảm nhiệm nhiều vai trò; người phối hợp được ghi trong nội dung Issue.

| Vai trò | Trách nhiệm | GitHub username |
|---|---|---|
| Điều phối và tài liệu | Kế hoạch, milestone, Project, liên kết Wiki và tiến độ. | [Updating] |
| Nghiên cứu và sản phẩm | Thu thập, phân tích evidence, quyết định phạm vi và chuẩn bị pilot. | [Updating] |
| Thiết kế tương tác và mobile | User flow, giao diện, trạng thái ứng dụng và tích hợp trên thiết bị. | [Updating] |
| Backend và dữ liệu | Tài khoản, phân quyền, tin đăng, chat, email và gửi push. | [Updating] |
| Kiểm thử và đánh giá | Tiêu chí nghiệm thu, kiểm thử luồng, dữ liệu đo và kết quả pilot. | [Updating] |

Assignee thực tế được gán trên GitHub Project. Vai trò trong bảng không thay thế việc phân công cho tài khoản cụ thể.

## 3. Milestones

M1–M3 là các mốc quản lý nội bộ của dự án.

| Milestone | Mục tiêu | Đầu ra và điều kiện hoàn thành | Hạn |
|---|---|---|---|
| **M1 — Nghiên cứu và nền tảng** | Xác định vấn đề, đánh giá evidence và chốt phạm vi chuyển sang thiết kế. | Wiki có đủ nội dung, số liệu được đối chiếu, giả định và quyết định rõ ràng; Project có công việc thực tế, phân công và liên kết truy vết. Các nghiên cứu chưa thực hiện được ghi đúng trạng thái. | [Updating] |
| **M2 — Thiết kế, triển khai và nghiệm thu MVP** | Hoàn thành chuỗi đăng tin → tìm tin → chat → cập nhật trạng thái. | Có bản cài đặt thử; verify tùy chọn, push tin nhắn và các chức năng hỗ trợ hoạt động theo phạm vi; các lỗi chặn luồng chính được xử lý. | [Updating] |
| **M3 — Pilot và điều chỉnh** | Quan sát sử dụng với người và tin đăng thật. | Có nhật ký pilot, kết quả, giới hạn và quyết định giữ/điều chỉnh sản phẩm; backlog được cập nhật. | [Updating] |

Ngày bắt đầu và hạn từng task được chốt theo lịch học, năng lực thành viên và các phụ thuộc. Ngày công ước lượng không được dùng thay cho ngày hoàn thành dự kiến.

## 4. Backlog và công việc dự kiến

Các Issue dưới đây đã có đường dẫn từ quá trình thiết lập dự án. Bảng mô tả kế hoạch; trạng thái thực tế được quản lý trên Project.

### 4.1. Nghiên cứu và nền tảng

| Task | Công việc và đầu ra | Mốc |
|---|---|---|
| [TASK-01](https://github.com/L02-VibeCode/StudentMart/issues/2) | Đối chiếu khảo sát V1; tổng hợp số liệu, sai khác và giới hạn. | M1 |
| [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3) | Đánh giá A1–A5; cập nhật quyết định và các tài liệu bị ảnh hưởng. | M1 |
| [TASK-10](https://github.com/L02-VibeCode/StudentMart/issues/11) | Rà câu hỏi, sàng lọc, cách tuyển và hướng dẫn nghiên cứu bổ sung. | M1 |
| [TASK-11](https://github.com/L02-VibeCode/StudentMart/issues/12) | Lưu nguồn dữ liệu, thời gian, kênh tuyển và thông tin mẫu đã ẩn danh. | M1 |
| [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13) | Phỏng vấn tình huống để điều tra A1; kiểm tra cách hiểu verify thuộc A2 và được ghi riêng. | M1, tiếp tục nếu cần |
| [TASK-13](https://github.com/L02-VibeCode/StudentMart/issues/14) | So sánh ít nhất năm phương án thay thế, lưu nguồn và giới hạn nhận định. | M1 |
| [TASK-14](https://github.com/L02-VibeCode/StudentMart/issues/15) | Hoàn thiện Organization, Wiki, Project, điều hướng và Traceability. | M1; duy trì |
| [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16) | Xác định danh sách khu vực và miền email được hỗ trợ; ghi căn cứ lựa chọn. | M1 |

### 4.2. Thiết kế và triển khai MVP

| Task | Công việc và đầu ra | Mốc |
|---|---|---|
| [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4) | Thiết kế dữ liệu và tương tác cho ba loại tin, trạng thái và các luồng liên quan. | M2 |
| [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) | Tạo, sửa, gỡ và đóng tin; kiểm tra thông tin theo loại tin và quyền chủ tin. | M2 |
| [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6) | Danh sách, tìm kiếm và bộ lọc; trạng thái tải, rỗng và lỗi. | M2 |
| [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7) | Chi tiết tin, hồ sơ chủ tin và chat văn bản gắn với tin. | M2 |
| [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) | Đồng bộ vòng đời tin trong danh sách, chi tiết và hội thoại. | M2 |
| [TASK-16](https://github.com/L02-VibeCode/StudentMart/issues/17) | Tài khoản, phiên đăng nhập và phân quyền truy cập. | M2 |
| [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18) | Thử nghiệm kỹ thuật OTP và push trên thiết bị thật trước khi tích hợp đầy đủ. | M2, thực hiện sớm |
| [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19) | Verify email trường tùy chọn, nhãn xác thực và các trường hợp OTP lỗi. | M2 |
| [TASK-19](https://github.com/L02-VibeCode/StudentMart/issues/20) | Quyền thông báo và quản lý thiết bị nhận push theo tài khoản. | M2 |
| [TASK-20](https://github.com/L02-VibeCode/StudentMart/issues/21) | Gửi push từ sự kiện tin nhắn; xử lý gửi lại và thiết bị không hợp lệ. | M2 |
| [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) | Hộp thư, trạng thái chưa đọc và mở đúng hội thoại từ thông báo. | M2 |
| [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) | Báo cáo, chặn và xử lý quản trị tối thiểu. | M2 |
| [TASK-23](https://github.com/L02-VibeCode/StudentMart/issues/24) | Bản nháp cục bộ, giữ nội dung và thử lại khi lỗi mạng. | M2 |
| [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26) | Định nghĩa sự kiện đo, kiểm tra dữ liệu và chuẩn bị nhật ký pilot. | M2 |
| [TASK-24](https://github.com/L02-VibeCode/StudentMart/issues/25) | Kiểm thử tích hợp, tạo bản cài đặt thử, nghiệm thu và ghi nhận lỗi còn lại. | M2 |

Thiết kế các màn hình và trạng thái liên quan được thực hiện trước khi triển khai từng chức năng. Các task lớn có thể tách thành sub-issue khi đã xác định rõ đầu ra và người phụ trách, tránh tạo công việc trùng.

Phạm vi tạo bản cài đặt thử được đưa vào TASK-24; cần cập nhật nội dung Issue tương ứng trước khi bắt đầu thực hiện.

### 4.3. Pilot và điều chỉnh

| Task | Công việc và đầu ra | Mốc |
|---|---|---|
| [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9) | Tuyển người có nhu cầu, chuẩn bị tin thật và kế hoạch pilot trong một cụm. | M3; chuẩn bị từ M2 |
| [TASK-09](https://github.com/L02-VibeCode/StudentMart/issues/10) | Thực hiện pilot; phân tích kết quả và cập nhật quyết định/backlog. | M3 |

## 5. Thứ tự và phụ thuộc chính

| Nhóm công việc | Phụ thuộc |
|---|---|
| Đánh giá và quyết định — TASK-02 | Dữ liệu đã đối chiếu từ TASK-01, nguồn và phương pháp từ TASK-10/11. TASK-12 bổ sung bằng chứng; khi chưa hoàn tất phải ghi rõ giới hạn. |
| Thiết kế và tài khoản — TASK-03/16 | Phạm vi hiện tại và quyết định từ TASK-02. |
| Đăng tin — TASK-04 | Thiết kế dữ liệu/tương tác, tài khoản và danh sách khu vực. |
| Tìm kiếm, chi tiết và chat — TASK-05/06 | Tin đăng và quy tắc phân quyền. |
| Vòng đời tin — TASK-07 | Các luồng đăng, tìm, xem và chat đã tích hợp. |
| Verify — TASK-18 | Tài khoản, miền email hỗ trợ và kết quả thử nghiệm OTP. |
| Push — TASK-19/20/21 | Tài khoản, thử nghiệm thiết bị và cơ chế lưu tin nhắn. |
| Nghiệm thu — TASK-24 | Chức năng MVP và đo lường đã tích hợp; có bản cài đặt để kiểm thử. |
| Pilot — TASK-09 | Nguồn người/tin từ TASK-08 và kết quả nghiệm thu TASK-24. |

Push tin nhắn và verify tùy chọn đều thuộc bản MVP đầu tiên. Việc chia thứ tự triển khai không đồng nghĩa hoãn hai chức năng này sang phiên bản sau.

## 6. Tổ chức GitHub Project

### Các trường theo dõi

| Trường | Nội dung |
|---|---|
| Title | Mã TASK-xx và công việc cụ thể. |
| Assignees | Thành viên chịu trách nhiệm chính. |
| Status | Backlog / To Do / In Progress / Review / Done. |
| Milestone | M1 / M2 / M3. |
| Priority | Mức ưu tiên theo chuỗi giá trị và phụ thuộc. |
| Work category | Research / Documentation / Development / Testing. |
| Start date / Target date | Lịch thực tế đã thống nhất. |
| Estimate | Ước lượng công sức để cân đối phân công. |
| Dependencies | Công việc phụ thuộc và lý do bị chặn nếu có. |
| Traceability | Link giả định, quyết định, yêu cầu, story hoặc flow liên quan. |
| Evidence / Result | Link đầu ra và kết quả review; có thể đặt trong nội dung Issue. |

### Các góc nhìn

- **Board theo Status:** theo dõi công việc đang chờ, đang làm và chờ review.
- **Table theo Milestone:** kiểm tra đầu ra từng mốc, người phụ trách và hạn.
- **Table theo Assignee:** rà tải công việc và các task chưa được phân công.
- **View nghiên cứu:** theo dõi thu thập và đánh giá evidence.
- **Roadmap:** sử dụng sau khi đã có ngày bắt đầu và hạn thực tế.

### Điều kiện chuyển trạng thái

| Trạng thái | Điều kiện |
|---|---|
| **Backlog** | Công việc đã được xác định nhưng chưa bắt đầu hoặc chưa đủ đầu vào. |
| **To Do** | Có người phụ trách, tiêu chí chấp nhận, đầu vào và hạn dự kiến. |
| **In Progress** | Đã bắt đầu thực hiện; có cập nhật bước tiếp theo và blocker. |
| **Review** | Có đầu ra, tự kiểm tra và liên kết để người khác đánh giá. |
| **Done** | Tiêu chí được đáp ứng, đầu ra được review và tài liệu liên quan được cập nhật. |

Blocked được ghi bằng nhãn hoặc trường riêng, kèm lý do và phụ thuộc. Issue đóng vì trùng hoặc hủy không được tính là công việc đã nghiệm thu.

## 7. Theo dõi tiến độ

Tiến độ được xem theo từng milestone và đầu ra đã review:

- Task đã hoàn tất và bằng chứng tương ứng.
- Task đang thực hiện, bước tiếp theo và người phụ trách.
- Task bị chặn, nguyên nhân và hành động xử lý.
- Công việc quá hạn hoặc cần thay đổi phạm vi.
- Phần nghiên cứu còn chưa kết luận và ảnh hưởng đến thiết kế.

Số Issue được tạo hoặc đóng không tự thể hiện phần trăm hoàn thành sản phẩm. Công việc tài liệu có thể hoàn tất trong khi việc xác nhận một giả định vẫn chưa kết luận; hai trạng thái này được ghi riêng.

## 8. Quản lý thay đổi và rủi ro

| Rủi ro | Hành động |
|---|---|
| Bằng chứng chưa xác nhận A1 | Tiếp tục nghiên cứu tình huống; không trình bày giả định như kết luận. |
| Phạm vi vượt năng lực | Giới hạn độ sâu tính năng theo MVP; hoãn mở rộng ngoài chuỗi giá trị. |
| OTP hoặc push có trở ngại kỹ thuật | Thực hiện TASK-17 sớm, cập nhật công sức và phụ thuộc. |
| Thiếu người hoặc tin thật | Chuẩn bị TASK-08 trước khi chốt thời điểm pilot. |
| Wiki và Issue không nhất quán | Cập nhật đồng thời quyết định, yêu cầu, story, flow và task bị ảnh hưởng. |
| Lỗi chặn sử dụng hoặc truy cập sai quyền | Chưa đưa bản đó vào pilot; ghi lỗi và kiểm thử lại sau khi sửa. |

Mỗi thay đổi phạm vi cần nêu căn cứ, quyết định và ảnh hưởng đến công việc. Lịch sử quyết định được giữ tại Product Decisions; liên kết thực hiện nằm trong Traceability.

---

[Project Board](https://github.com/orgs/L02-VibeCode/projects/1) · [MVP Scope](MVP-Scope) · [Product Decisions](Product-Decisions) · [Traceability](Traceability)