# StudentMart — Wiki dự án

StudentMart là ứng dụng di động trung gian **C2C**, kết nối sinh viên mua, bán và trao đổi đồ đã qua sử dụng trong **Làng Đại học ĐHQG TP.HCM**.

Người dùng đăng tin, tìm kiếm theo nhu cầu và khu vực, xem thông tin rồi liên hệ qua chat để tự thỏa thuận giao dịch. Hai bên trực tiếp kiểm tra hàng, thanh toán hoặc trao đổi ngoài ứng dụng.

Giá trị đề xuất là giúp sinh viên tìm tin phù hợp và kết nối với người giao dịch trong khu vực thuận tiện. Giá trị này đang được kiểm chứng qua nghiên cứu người dùng và sẽ tiếp tục được đánh giá khi có MVP.

## 1. Thông tin dự án

| Nội dung | Thông tin |
|---|---|
| Tên sản phẩm | **StudentMart** |
| Môn học | CO3043 — Phát triển ứng dụng di động |
| Học kỳ | HK261 |
| Giảng viên | Hoàng Lê Hải Thanh |
| Nhóm | L02 |
| Mô hình | C2C — kết nối giao dịch giữa các cá nhân |
| Người dùng mục tiêu | Sinh viên học hoặc sinh sống trong Làng Đại học ĐHQG TP.HCM |
| Phạm vi thử nghiệm | Một cụm trường/KTX/khu trọ trong khu vực phục vụ |
| Ngày cập nhật | 20/10/2026 |

## 2. Thành viên

| Họ tên | Mã số sinh viên | Vai trò |
|---|---|---|
| Nguyễn Gia Khiêm | 2211572 | Nhóm trưởng |
| Phạm Trương Quân Bằng | 2210300 | Thành viên |
| Lưu Việt Đức | 2310779 | Thành viên |
| Nguyễn Minh Thái | 2313101 | Thành viên |
| Nguyễn Thanh Tùng | 2449106 | Thành viên |

Trách nhiệm từng công việc được thể hiện bằng Assignee trên GitHub Project. Kế hoạch và nguyên tắc phối hợp được trình bày tại [Project Plan](Project-Plan).

## 3. Phạm vi sản phẩm

Chuỗi giá trị cốt lõi:

**Đăng tin → tìm/lọc → xem chi tiết → liên hệ → tự giao dịch trực tiếp → cập nhật trạng thái tin.**

MVP bao gồm:

- Tin **Bán / Tìm mua / Trao đổi**, dùng chung cơ chế tìm kiếm và liên hệ.
- Tìm kiếm, lọc theo nhu cầu và khu vực giao dịch.
- Chat theo tin và **push tin nhắn trong phiên bản đầu tiên**.
- **Verify email trường tùy chọn**; chưa verify vẫn được đăng tin và chat.
- Quản lý trạng thái tin, báo cáo/chặn và quản trị tối thiểu.
- Bản nháp và xử lý gián đoạn khi đăng tin.

Nhãn verify chỉ xác nhận quyền truy cập email trường được hỗ trợ tại thời điểm xác thực, không chứng nhận uy tín hoặc bảo đảm chất lượng hàng.

MVP không xử lý giỏ hàng, thanh toán, giữ tiền trung gian hay vận chuyển. Chi tiết tại [MVP Scope](MVP-Scope).

## 4. Liên kết dự án

| Thành phần | Đường dẫn |
|---|---|
| GitHub Organization | [L02-VibeCode](https://github.com/L02-VibeCode) |
| Repository | [StudentMart](https://github.com/L02-VibeCode/StudentMart) |
| GitHub Project | [StudentMart — Project 1](https://github.com/orgs/L02-VibeCode/projects/1) |
| Danh sách công việc | [GitHub Issues](https://github.com/L02-VibeCode/StudentMart/issues) |
| Bằng chứng nghiên cứu | [Evidence Register](Evidence-Register) |
| Nguồn tham khảo | [References](References) |

## 5. Tài liệu dự án

| STT | Nội dung | Trang tài liệu |
|---|---|---|
| 1 | Vấn đề, người dùng và định hướng sản phẩm | [Project Direction](Project-Direction) |
| 2 | Lý do chọn mobile, phương án nền tảng và giới hạn | [Mobile Product Rationale](Mobile-Product-Rationale) |
| 3 | Các giả định và giả định ưu tiên kiểm chứng | [Critical Assumptions](Critical-Assumptions) |
| 4 | Câu hỏi, phương pháp và kế hoạch thu thập bằng chứng | [Evidence Plan](Evidence-Plan) |
| 5 | Người tham gia, kết quả và giới hạn nghiên cứu | [User and Market Research](User-and-Market-Research) |
| 6 | Các giải pháp hiện có và phương án thay thế | [Existing Solutions and Alternatives](Existing-Solutions-and-Alternatives) |
| 7 | Đánh giá bằng chứng và quyết định sản phẩm | [Evidence Evaluation](Evidence-Evaluation) · [Product Decisions](Product-Decisions) |
| 8 | Mô hình sản phẩm và quan hệ giữa các thành phần | [Business Canvas](Business-Canvas) |
| 9 | Căn cứ ưu tiên tính năng theo tác động và công sức | [Impact–Effort Matrix](Impact%E2%80%93Effort-Matrix) |
| 10 | Chuỗi giá trị, chức năng tối thiểu và giới hạn MVP | [MVP Scope](MVP-Scope) |
| 11 | Mục tiêu người dùng và tiêu chí chấp nhận | [User Stories](User-Stories) |
| 12 | Các luồng chính, quyết định và nhánh xử lý lỗi | [Critical User Flows](Critical-User-Flows) |
| 13 | Milestones, công việc và cách theo dõi tiến độ | [Project Plan](Project-Plan) |

## 6. Truy vết và tình trạng bằng chứng

[Traceability](Traceability) liên kết các nội dung theo chuỗi:

**Evidence / Giả định → Nhu cầu → Requirement → User Story → MVP Feature → User Flow → Development Task.**

Khảo sát V1 ghi nhận **13 phản hồi sàng lọc và 11 người tiếp tục trả lời**. Kết quả là bằng chứng tự báo cáo trong mẫu nhỏ, chưa xác nhận hành vi sử dụng StudentMart.

Các kết luận, giới hạn và vấn đề chưa được giải quyết được ghi tại [Evidence Evaluation](Evidence-Evaluation). Trạng thái thực hiện, người phụ trách và đầu ra từng công việc được theo dõi trên [GitHub Project](https://github.com/orgs/L02-VibeCode/projects/1).