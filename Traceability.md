# Traceability — Truy vết quyết định và công việc

## 1. Quy ước và chuỗi truy vết

**Evidence / Giả định → User Need → Requirement → User Story → MVP Feature → User Flow → Development Task → Kết quả**

Bằng chứng ghi nhận điều đã thu thập. Giả định và yêu cầu phạm vi được ghi riêng, không trình bày như kết luận khảo sát. Mã US chỉ User Story; UF chỉ User Flow. Tài liệu không sử dụng bộ Use Case riêng.

| Thành phần | Quy ước |
|---|---|
| Khảo sát | SV1; câu sàng lọc SV1-SCR; câu hỏi SV1-Q01–SV1-Q22 |
| Giả định quan trọng | A1–A5 |
| Quyết định sản phẩm | D01–D07 |
| Nhu cầu / Requirement / User Story | UN01–UN13 / R01–R13 / US01–US13 |
| User Flow | UF01–UF05; các nhánh UF01a, UF01b, UF02a, UF02b, UF05a, UF05b |
| Công việc | TASK-01–TASK-25 |
| Milestone | M1: nghiên cứu/nền tảng; M2: thiết kế/triển khai/nghiệm thu; M3: pilot/điều chỉnh |

## 2. Nguồn căn cứ

SV1 gồm 13 phản hồi sàng lọc và 11 người tiếp tục. Q01–Q20 được phân tích từ kết quả tổng hợp; Q21–Q22 chưa dùng để kết luận chủ đề khi chưa có phản hồi gốc.

| Nguồn | Nội dung và giới hạn |
|---|---|
| SV1-Q04–Q05 | Tần suất và bối cảnh tự báo cáo; nhu cầu theo thời điểm. |
| SV1-Q06–Q08 | Nhóm hàng và giá; không phải cơ cấu thị trường. |
| SV1-Q09–Q11 | Kênh dùng, khó khăn và sự cố; chưa xác định mức nghiêm trọng hoặc gán sự cố cho nền tảng cụ thể. |
| SV1-Q12–Q15 | Di chuyển, chụp ảnh và liên lạc tự báo cáo; chưa chứng minh giá trị của ứng dụng riêng hoặc push. |
| SV1-Q16–Q17 | Tín hiệu tin cậy và chấp nhận OTP; Q17 dẫn dắt bằng lời hứa bảo đảm sinh viên thật. |
| SV1-Q18–Q19 | Lựa chọn giả định về giá/khoảng cách và mức chấp nhận gặp trực tiếp có điều kiện. |
| SV1-Q20 | Rào cản cài app; chưa phải hành vi dùng thử. |
| A1–A5 | Giả định tại [Critical Assumptions](Critical-Assumptions), đánh giá tại [Evidence Evaluation](Evidence-Evaluation). |
| Phạm vi MVP | Push bản đầu, verify tùy chọn, ba loại tin và chức năng vận hành là lựa chọn sản phẩm, không thay thế bằng chứng. |

Nguồn và tệp minh chứng: [User and Market Research](User-and-Market-Research), [Evidence Register](Evidence-Register).

## 3. Từ căn cứ đến nhu cầu, yêu cầu và User Story

| Căn cứ | User Need | Requirement | User Story |
|---|---|---|---|
| Yêu cầu tài khoản và phân quyền của MVP | UN01: Quản lý hoạt động và tiếp tục hội thoại cá nhân | R01: Xác thực tài khoản và kiểm soát truy cập | US01: Tạo và truy cập tài khoản |
| SV1-Q10–Q11, SV1-Q13; A1 | UN02: Trình bày món đồ rõ trước khi liên hệ | R02: Tạo tin bán có cấu trúc | US02: Đăng món đồ cần bán |
| Giả định bổ sung: nhu cầu chủ động đăng tìm mua chưa được khảo sát xác nhận | UN03: Công khai nhu cầu chưa được đáp ứng | R03: Hỗ trợ tin tìm mua | US03: Đăng tin tìm mua |
| Giả định bổ sung: nhu cầu trao đổi chưa được khảo sát xác nhận | UN04: Tìm người có nhu cầu đổi phù hợp | R04: Hỗ trợ tin trao đổi | US04: Đăng tin trao đổi |
| SV1-Q06–Q08, SV1-Q10, SV1-Q18; A1/A3 | UN05: Tìm lựa chọn phù hợp nhu cầu và khu vực | R05: Duyệt, tìm kiếm và lọc tin | US05: Tìm tin phù hợp |
| SV1-Q11, SV1-Q16; A1/A2 | UN06: Có đủ thông tin để cân nhắc liên hệ | R06: Hiển thị chi tiết tin và hồ sơ đúng trạng thái | US06: Xem thông tin trước khi liên hệ |
| SV1-Q14–Q15; A1/A3; giả định chat theo tin duy trì ngữ cảnh | UN07: Trao đổi thông tin và thỏa thuận thuận tiện | R07: Hội thoại riêng gắn với tin | US07: Liên hệ theo tin đăng |
| SV1-Q11 có lựa chọn gộp liên quan món đã bán; giả định trạng thái rõ giảm liên hệ không phù hợp | UN08: Biết tin còn nhu cầu hay không | R08: Quản lý nội dung và vòng đời tin | US08: Quản lý nội dung và trạng thái tin |
| SV1-Q16–Q17; A2; D05. Q17 dẫn dắt, chưa xác nhận hiệu quả verify | UN09: Cung cấp tín hiệu xác thực minh bạch | R09: Verify email trường tùy chọn | US09: Xác thực email trường tùy chọn |
| SV1-Q11; yêu cầu vận hành pilot | UN10: Kiểm soát tương tác và đề nghị xử lý vi phạm | R10: Báo cáo và chặn liên hệ | US10: Báo cáo và chặn tương tác |
| Nhu cầu vận hành phát sinh từ US10 | UN11: Giải quyết báo cáo có căn cứ | R11: Quản trị và lưu quyết định xử lý | US11: Xử lý báo cáo |
| SV1-Q13; giả định về bối cảnh mobile bị gián đoạn | UN12: Tiếp tục công việc không mất nội dung | R12: Lưu bản nháp và phục hồi sau lỗi | US12: Tiếp tục nội dung khi bị gián đoạn |
| SV1-Q14–Q15; giả định thông báo hỗ trợ tiếp tục trao đổi; yêu cầu push trong MVP đầu | UN13: Nhận biết tin mới khi không mở app | R13: Push và điều hướng an toàn đến hội thoại | US13: Nhận biết và tiếp tục hội thoại |

## 4. Từ User Story đến tính năng, luồng và công việc

| User Story | MVP Feature | User Flow | Task triển khai |
|---|---|---|---|
| US01 — Tạo và truy cập tài khoản | Tài khoản và hồ sơ cơ bản | UF01b, UF02a, UF03, UF04 | [TASK-16](https://github.com/L02-VibeCode/StudentMart/issues/17) |
| US02 — Đăng món đồ cần bán | Đăng tin bán | UF02a | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) |
| US03 — Đăng tin tìm mua | Biến thể tin Tìm mua | UF01a chuyển UF02a; UF02b | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US04 — Đăng tin trao đổi | Biến thể tin Trao đổi | UF02a, UF02b | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US05 — Tìm tin phù hợp | Danh sách và tìm kiếm | UF01a | [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16) |
| US06 — Xem thông tin trước khi liên hệ | Chi tiết tin và hồ sơ chủ tin | UF01a; kiểm tra trạng thái trước liên hệ tại UF01b | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US07 — Liên hệ theo tin đăng | Chat theo tin | UF01b, UF02b, UF04 | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |
| US08 — Quản lý nội dung và trạng thái tin | Quản lý tin và trạng thái | UF02b | [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US09 — Xác thực email trường tùy chọn | OTP email trường và nhãn verify | UF03 | [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16), [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18), [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19) |
| US10 — Báo cáo và chặn tương tác | Báo cáo và chặn | UF05a | [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) |
| US11 — Xử lý báo cáo | Quản trị tối thiểu | UF05b | [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) |
| US12 — Tiếp tục nội dung khi bị gián đoạn | Bản nháp cục bộ và phục hồi lỗi | UF02a | [TASK-23](https://github.com/L02-VibeCode/StudentMart/issues/24), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) |
| US13 — Nhận biết và tiếp tục hội thoại | Push, hộp thư và mở hội thoại | UF04 | [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18), [TASK-19](https://github.com/L02-VibeCode/StudentMart/issues/20), [TASK-20](https://github.com/L02-VibeCode/StudentMart/issues/21), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |

Gửi lại tin nhắn thuộc US07; TASK-23 phối hợp với TASK-06 để giữ nội dung khi lỗi và tránh nhân bản. US12 tập trung vào bản nháp tin đăng, không được mở rộng thành đồng bộ offline toàn ứng dụng.

Tiêu chí chấp nhận của toàn bộ US01–US13 được kiểm tra tại TASK-24. Việc verify là tùy chọn của người dùng không đồng nghĩa có thể bỏ triển khai chức năng này. Push thuộc MVP đầu tiên, nhưng người dùng được từ chối quyền nhận.

## 5. Danh mục User Flow

| Mã | Tên chuẩn | User Story |
|---|---|---|
| UF01 | Tìm tin và liên hệ | US01, US05, US06, US07 |
| UF01a | Tìm và chọn tin | US05, US06; chuyển US03 khi đăng tìm mua |
| UF01b | Mở hội thoại và gửi tin nhắn | US01, US07 |
| UF02 | Đăng và quản lý trạng thái tin | US01–US04, US08, US12 |
| UF02a | Tạo tin đăng | US01–US04, US12 |
| UF02b | Cập nhật và kết thúc tin | US07, US08; kết quả theo US02–US04 |
| UF03 | Xác thực email trường tùy chọn | US09 |
| UF04 | Nhận thông báo và tiếp tục hội thoại | US07, US13 |
| UF05 | Báo cáo, chặn và xử lý báo cáo | US10, US11 |
| UF05a | Người dùng báo cáo hoặc chặn | US10 |
| UF05b | Quản trị viên xử lý báo cáo | US11 |

Tên luồng và ý nghĩa các nhánh được sử dụng thống nhất tại [Critical User Flows](Critical-User-Flows). Chỉ tạo hội thoại mới từ tin đang mở; hội thoại đã có được tiếp tục sau khi chủ tin hoàn tất/đóng tin nếu còn quyền và không bị chặn. Thông báo cũ luôn kiểm tra quyền hiện tại.

## 6. Truy vết quyết định sản phẩm

| Quyết định | Căn cứ | Ảnh hưởng |
|---|---|---|
| D01 — Điều chỉnh trọng tâm vấn đề | A1; SV1-Q09–Q10 | R02, R05–R07 là hướng cần kiểm chứng; TASK-12, TASK-02. |
| D02 — Thiết kế cho nhu cầu theo thời điểm | SV1-Q04–Q05 | Tuyển theo nhu cầu hiện tại và đo hoàn thành tác vụ; TASK-08, TASK-25. |
| D03 — Ưu tiên nguồn tin công nghệ và gia dụng | SV1-Q06–Q07 | Danh mục, nguồn tin và tìm kiếm; TASK-03, TASK-05, TASK-08; không loại sách. |
| D04 — Giữ giao dịch gần và tự hẹn gặp | A3; SV1-Q18–Q19 | Khu vực trong R02–R06, thỏa thuận qua R07; TASK-15, TASK-04–TASK-06. |
| D05 — Giới hạn rõ ý nghĩa của verify | A2; giới hạn SV1-Q17 | R09 và cách hiển thị trong R06; TASK-10, TASK-12, TASK-18. |
| D06 — Chuẩn bị nguồn cung trước khi mở rộng pilot | A4–A5; SV1-Q20 | TASK-08, TASK-09, TASK-25. |
| D07 — Chưa mở rộng tính năng từ phản hồi chưa được đối chiếu | Chưa có dữ liệu mở gốc SV1-Q21–Q22 | TASK-01, TASK-02; Rating/Review chưa thuộc MVP. |

## 7. Danh mục công việc thống nhất

| Task | Tên chuẩn | Mốc kế hoạch | Căn cứ / luồng |
|---|---|---|---|
| [TASK-01](https://github.com/L02-VibeCode/StudentMart/issues/2) | Tổng hợp và phân tích khảo sát | M1 | A1–A5; SV1 |
| [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3) | Cập nhật đánh giá bằng chứng và quyết định | M1 | A1–A5; D01–D07 |
| [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4) | Thiết kế dữ liệu và tương tác cho tin đăng | M2 | R02–R04, R08; US02–US04, US08; UF02a, UF02b |
| [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) | Triển khai đăng và quản lý tin | M2 | R02–R04, R08; US02–US04, US08; UF02a, UF02b |
| [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6) | Triển khai duyệt, tìm kiếm và bộ lọc | M2 | R05; US05; D04; UF01a |
| [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7) | Triển khai chi tiết tin và chat theo tin | M2 | R06, R07; US06, US07; UF01a, UF01b, UF02b, UF04 |
| [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) | Hoàn thiện vòng đời tin trong tìm kiếm và chat | M2 | R05–R08; US05–US08; UF01a, UF01b, UF02b |
| [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9) | Chuẩn bị nguồn tin thật và kế hoạch pilot | M3 | A4, A5; D02, D03, D06 |
| [TASK-09](https://github.com/L02-VibeCode/StudentMart/issues/10) | Thực hiện pilot và cập nhật quyết định | M3 | A1–A5; D01–D07 |
| [TASK-10](https://github.com/L02-VibeCode/StudentMart/issues/11) | Rà soát biểu mẫu và hướng dẫn nghiên cứu | M1 | A1, A2; D05; Evidence Plan |
| [TASK-11](https://github.com/L02-VibeCode/StudentMart/issues/12) | Tuyển người và ghi nhận dữ liệu nghiên cứu | M1 | SV1; A1, A2; Evidence Plan |
| [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13) | Phỏng vấn bổ sung và kiểm tra cách hiểu verify | M1 | A1, A2; D01, D05 |
| [TASK-13](https://github.com/L02-VibeCode/StudentMart/issues/14) | Phân tích ít nhất năm phương án thay thế | M1 | A1, A4; Existing Solutions and Alternatives |
| [TASK-14](https://github.com/L02-VibeCode/StudentMart/issues/15) | Hoàn thiện Organization, Wiki, Project và liên kết | M1 | Project Foundation; Project Plan; Traceability |
| [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16) | Chốt danh sách khu vực, trường và miền email | M1 | R02–R06, R09; D04, D05; UF01a, UF02a, UF03 |
| [TASK-16](https://github.com/L02-VibeCode/StudentMart/issues/17) | Triển khai tài khoản và phân quyền | M2 | R01; US01; UF01b, UF02a, UF03, UF04, UF05 |
| [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18) | Thử nghiệm kỹ thuật OTP và push trên thiết bị thật | M2 | R09, R13; US09, US13; UF03, UF04 |
| [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19) | Triển khai xác thực email trường tùy chọn | M2 | A2; D05; R09; US09; UF03 |
| [TASK-19](https://github.com/L02-VibeCode/StudentMart/issues/20) | Triển khai quyền thông báo và đăng ký thiết bị | M2 | R13; US13; UF04 |
| [TASK-20](https://github.com/L02-VibeCode/StudentMart/issues/21) | Gửi push từ sự kiện tin nhắn | M2 | R07, R13; US07, US13; UF04 |
| [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) | Triển khai hộp thư và tiếp tục hội thoại từ thông báo | M2 | R07, R13; US07, US13; UF01b, UF04 |
| [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) | Triển khai báo cáo, chặn và quản trị tối thiểu | M2 | R10, R11; US10, US11; UF05a, UF05b |
| [TASK-23](https://github.com/L02-VibeCode/StudentMart/issues/24) | Triển khai bản nháp và phục hồi sau lỗi mạng | M2 | R12, R07; US12, US07; UF02a, UF01b |
| [TASK-24](https://github.com/L02-VibeCode/StudentMart/issues/25) | Kiểm thử tích hợp, bản cài đặt và nghiệm thu MVP | M2 | R01–R13; US01–US13; UF01a, UF01b, UF02a, UF02b, UF03, UF04, UF05a, UF05b |
| [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26) | Ghi nhận sự kiện và nhật ký pilot | M2 | A1, A4, A5; D02, D06; Business Canvas/Metrics |

TASK-17 thuộc M2 và thực hiện sớm. TASK-08 thuộc M3 nhưng có thể chuẩn bị trong M2. TASK-12 bổ sung bằng chứng cho vòng cập nhật sau, không ngăn hoàn tất bản đánh giá SV1 khi giới hạn đã được ghi rõ.

Nghiên cứu, điều phối, thử nghiệm kỹ thuật và đo lường là công việc hỗ trợ. Chúng không cần được ép thành User Story mang vai trò lập trình viên.

## 8. Đầu ra và cập nhật truy vết

| Loại công việc | Đầu ra cần liên kết trong Issue |
|---|---|
| Nghiên cứu | Công cụ, nguồn dữ liệu, ghi chép ẩn danh, phân tích và giới hạn. |
| Tài liệu | Trang Wiki hoặc bản thay đổi đã review. |
| Thiết kế | Luồng, tương tác và các trạng thái liên quan. |
| Phát triển | Pull request, bản chạy và kết quả kiểm tra. |
| Kiểm thử | Ca kiểm thử, thiết bị/môi trường, kết quả và lỗi còn lại. |
| Pilot | Nhật ký, chỉ số, phản hồi và quyết định điều chỉnh. |

Assignee và tiến độ lấy từ [GitHub Project](https://github.com/orgs/L02-VibeCode/projects/1). Đường dẫn Issue chỉ xác định công việc, không chứng minh chức năng đã hoàn thành.

Khi có thay đổi: **Evidence Evaluation → Product Decisions → Requirement/User Story → MVP/User Flow → Issue → Kết quả**. Chỉ chuyển Done khi đầu ra đáp ứng tiêu chí và đã review; việc đóng Issue vì hủy hoặc trùng không được coi là nghiệm thu.


---

[User and Market Research](User-and-Market-Research) · [Evidence Evaluation](Evidence-Evaluation) · [Product Decisions](Product-Decisions) · [User Stories](User-Stories) · [Critical User Flows](Critical-User-Flows) · [Project Plan](Project-Plan)