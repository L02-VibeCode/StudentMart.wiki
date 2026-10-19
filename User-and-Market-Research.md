# 2. Evidence Evaluation & Product Decisions

## 2.1. Khung Đánh giá & Tiêu chuẩn Ra Quyết định

Dựa trên kết quả thực tế từ khảo sát, nhóm tiến hành đối chiếu bằng chứng thu được với **3 Giả định Quan trọng (Critical Assumptions A1, A2, A3)** đã đề ra trong *Evidence Plan*, từ đó đưa ra quyết định sản phẩm chính thức theo 4 cấp độ: **Keep (Giữ nguyên)**, **Revise (Điều chỉnh)**, **Reject (Loại bỏ)**, hoặc **Investigate Further (Nghiên cứu thêm)**.

---

## 2.2. Đánh giá Bằng chứng & Quyết định cho Giả định A1 (Nhu cầu & Pain Points)

### Giả định A1:
> *"Sinh viên có nhu cầu mua hoặc bán đồ cũ lặp lại và gặp các pain point đủ rõ khi dùng những kênh hiện tại (Facebook Group/Marketplace/Chợ Tốt)."*

| Hạng mục | Chi tiết Đánh giá từ Bằng chứng |
| :--- | :--- |
| **Bằng chứng Thu được (Findings)** | • **100%** đối tượng hợp lệ có nhu cầu mua/bán đồ cũ trong 1 năm qua (54.5% phát sinh định kỳ năm học, 18.2% theo học kỳ).<br>• **81.8%** đang dùng Facebook Group làm kênh chính nhưng gặp vô số pain point:<br>  - Người bán: **66.7%** bị nhắn xong im lặng (ghosting), **50.0%** bị trôi bài nhanh do spam, **50.0%** bị ép giá/bom hẹn.<br>  - Người mua: **71.4%** bị thợ buôn giả danh sinh viên, **57.1%** mua phải hàng lỗi/hỏng, **28.6%** từng bị lừa cọc. |
| **Giới hạn còn lại (Limitations)** | Tần suất mua bán không diễn ra hàng ngày mà tập trung theo các mốc điểm rơi: dọn trọ, hè, đầu/cuối học kỳ và khi có nhu cầu lên đời thiết bị. |
| **Quyết định Sản phẩm (Product Decision)** | **KEEP (GIỮ NGUYÊN)** |
| **Sự Thay đổi Trực tiếp trong Dự án (What Changed)** | • Khẳng định tính đúng đắn của việc xây dựng một Marketplace chuyên biệt cho sinh viên.<br>• Tập trung cấu trúc hóa bài đăng để khắc phục triệt để tình trạng **tin trôi bài** và **mô tả mập mờ** trên Facebook.<br>• Tối ưu bộ lọc tìm kiếm theo 2 danh mục có nhu cầu cao nhất: **Đồ công nghệ/Phụ kiện** & **Đồ gia dụng phòng trọ/KTX**. |

---

## 2.3. Đánh giá Bằng chứng & Quyết định cho Giả định A2 (Xác thực Email & Giao dịch Gần)

### Giả định A2:
> *"Xác thực bằng email trường và ưu tiên giao dịch trong cùng trường/KTX làm sinh viên cảm thấy tin cậy, thuận tiện hơn và chấp nhận được trong MVP."*

| Hạng mục | Chi tiết Đánh giá từ Bằng chứng |
| :--- | :--- |
| **Bằng chứng Thu được (Findings)** | • **72.7%** sinh viên chấp nhận xác thực email trường (trong đó 36.4% yêu cầu OTP cực mượt dưới 30s). Tuy nhiên, có **18.2%** sẽ bỏ qua nếu bắt buộc nhập email ngay.<br>• **63.6%** sinh viên sẵn sàng trả **giá cao hơn 40.000 VNĐ** để mua món đồ ở KTX gần nhà (đi bộ 5 phút) thay vì đi xa 8 km.<br>• **90.9%** ủng hộ luồng MVP giao dịch trực tiếp (xem đồ trả tiền mặt/chuyển khoản) mà chưa cần thanh toán online. |
| **Giới hạn còn lại (Limitations)** | Khảo sát cho thấy rủi ro "bùng hẹn" và "bán đồ hỏng" vẫn tồn tại ngay cả khi hai bên cùng là sinh viên. |
| **Quyết định Sản phẩm (Product Decision)** | **REVISE (ĐIỀU CHỈNH)** |
| **Sự Thay đổi Trực tiếp trong Dự án (What Changed)** | • **Điều chỉnh luồng Onboarding/Xác thực:** Cho phép người dùng duyệt tin trước (Guest mode); chỉ yêu cầu xác thực Email trường khi bắt buộc thực hiện hành động **Đăng tin** hoặc **Nhắn tin cho người bán** để tránh mất 18.2% người dùng nhạy cảm.<br>• **Tối ưu hiệu năng OTP:** Đảm bảo thời gian gửi mã OTP tự động qua Email trường `< 30` giây.<br>• **Bổ sung vào Lộ trình MVP/v1.1:** Thêm tính năng **Đánh giá độ uy tín (Rating/Review)** và hiển thị minh bạch thông tin Trường/Khoa của người dùng để củng cố niềm tin theo đúng đề xuất từ phản hồi mở. |

---

## 2.4. Đánh giá Bằng chứng & Quyết định cho Giả định A3 (Rào cản Cài đặt & Cold-Start)

### Giả định A3:
> *"Sinh viên có khả năng dùng thử StudentMart nếu app có nguồn cung ban đầu và giải quyết đúng rào cản chính của họ."*

| Hạng mục | Chi tiết Đánh giá từ Bằng chứng |
| :--- | :--- |
| **Bằng chứng Thu được (Findings)** | • **45.5%** sinh viên khẳng định rào cản LỚN NHẤT khiến họ không muốn cài app là **"Sợ app mới ít người đăng bán nên không có món đồ mình cần"** (Rủi ro Cold-Start áp đảo).<br>• **18.2%** ngại cài thêm app mới vì dung lượng máy đầy.<br>• **18.2%** cảm thấy các group Facebook hiện tại đã đủ đáp ứng. |
| **Giới hạn còn lại (Limitations)** | Khảo sát chưa đo lường được tỷ lệ chuyển đổi (Conversion Rate) thực tế khi tung app ra thị trường. |
| **Quyết định Sản phẩm (Product Decision)** | **REVISE (ĐIỀU CHỈNH)** |
| **Sự Thay đổi Trực tiếp trong Dự án (What Changed)** | • **Thay đổi chiến lược Go-To-Market & Phạm vi Pilot:** Không mở rộng tràn lan mà thực hiện chiến lược **Hyper-local Seeding (Ươm mầm cục bộ)**. Tập trung nguồn lực seed tin đăng thật tại **1 Ký túc xá hoặc 1 Cơ sở đại học cụ thể** để đạt mật độ tin đăng tối thiểu trước khi mời người mua cài app.<br>• **Bổ sung công việc vào Project Plan:** Thêm Task *"Thu thập & Seed nguồn cung sản phẩm ban đầu cho giai đoạn Pilot"* vào Milestone M1/M2 trên GitHub Board.<br>• **Định hướng Kỹ thuật:** Thiết kế ứng dụng di động tối ưu dung lượng (Cực nhẹ, dưới 30MB) hoặc hỗ trợ trải nghiệm Web-App di động mượt mà để xóa bỏ rào cản "đầy bộ nhớ" (18.2%). |

---

## 2.5. Ma trận Tổng hợp Quyết định Sản phẩm & Sự Thay đổi Trực tiếp trong Dự án (Traceability Matrix)

Ma trận dưới đây thể hiện tính **truy xuất nguồn gốc (Traceability)** xuyên suốt từ Bằng chứng thực tế → Nhu cầu Người dùng → Quyết định Sản phẩm → Thay đổi Phạm vi MVP & User Stories.

| Giả định | Bằng chứng Thực tế (CSV Evidence) | Quyết định | Thay đổi Trực tiếp trong Sản phẩm & Kế hoạch Dự án | User Story & Flow liên quan |
| :--- | :--- | :--- | :--- | :--- |
| **A1: Nhu cầu & Pain Points** | • 81.8% dùng FB nhưng 71.4% gặp thợ buôn, 66.7% bị ghosting, 57.1% mua đồ hỏng, 50% bị trôi tin. | **KEEP** | • Giữ định hướng Marketplace chuyên biệt.<br>• Cấu trúc hóa form đăng tin (có trạng thái, ảnh chi tiết, mô tả rõ ràng).<br>• Ưu tiên danh mục Công nghệ & Đồ gia dụng trọ. | **US-01, US-02, US-03, US-04, US-05** |
| **A2: Xác thực & Giao dịch Gần** | • 72.7% chấp nhận OTP Email trường.<br>• 63.6% chấp nhận trả đắt hơn 40k để mua sát nhà (300m vs 8km).<br>• 90.9% chấp nhận gặp trực tiếp trả tiền mặt. | **REVISE** | • Tối ưu luồng OTP Email `< 30s`.<br>• Cho phép duyệt tin dạng Guest, chỉ bắt buộc OTP khi Đăng tin / Nhắn tin.<br>• Ưu tiên hiển thị bộ lọc theo KTX/Cơ sở trường.<br>• Bổ sung Rating/Review vào backlog MVP/v1.1. | **US-06, US-07, US-08**<br>*Critical User Flow 1 & 2* |
| **A3: Cold-start & Rào cản Cài đặt** | • 45.5% sợ app ít tin đăng nên không cài.<br>• 18.2% ngại tải app do đầy bộ nhớ. | **REVISE** | • Chuyển chiến lược từ ra mắt đại trà sang **Hyper-local Pilot** tại 1 KTX/Trường cụ thể.<br>• Bổ sung Task "Seed nguồn cung tin đăng" trên GitHub Project Board.<br>• Tối ưu ứng dụng bộ nhớ nhẹ (`< 30MB`). | **Project Plan (Milestone M1/M2)**<br>*GitHub Backlog Task* |
