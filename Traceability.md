# Traceability — Truy vết quyết định và công việc

## 1. Cấu trúc truy vết

Các quyết định sản phẩm được liên kết theo chuỗi:

**Evidence / Giả định → User Need → Requirement → User Story → MVP Feature → User Flow → Development Task**

Bằng chứng cho biết điều đã được ghi nhận; giả định thể hiện điều còn cần kiểm chứng. Một tính năng được giữ do yêu cầu phạm vi hoặc nhu cầu vận hành không được trình bày như đã được khảo sát xác nhận.

Mã UN01–UN13, R01–R13 và US01–US13 sử dụng theo trang [User Stories](User-Stories).

## 2. Nguồn căn cứ

| Mã nguồn | Nội dung | Giới hạn |
|---|---|---|
| SV1-Q6–Q8 | Nhóm hàng và khoảng giá được lựa chọn. | Mô tả mẫu, không phải cơ cấu thị trường. |
| SV1-Q10 | Tin trôi, liên hệ không phản hồi và khó khăn khi bán. | Chưa xác định mức nghiêm trọng hoặc gán theo từng nền tảng. |
| SV1-Q11 | Sự cố liên quan đến thông tin hàng và người giao dịch. | Câu nhiều lựa chọn, có phương án gộp; chưa xác minh độc lập. |
| SV1-Q13 | Chụp ảnh đăng ngay hoặc lưu để đăng sau. | Hành vi tự báo cáo. |
| SV1-Q14–Q15 | Kênh liên lạc và thời gian phản hồi. | Chưa chứng minh giá trị của chat/push trong StudentMart. |
| SV1-Q16–Q17 | Tín hiệu đánh giá người giao dịch và chấp nhận OTP. | Q17 dẫn dắt, chưa phản ánh đúng verify tùy chọn. |
| SV1-Q18–Q19 | Khoảng cách và mức chấp nhận gặp trực tiếp. | Tình huống giả định và mức chấp nhận có điều kiện. |
| SV1-Q20 | Rào cản cài app mới. | Ý định, chưa phải hành vi dùng thử. |
| A1–A5 | Các giả định tại Critical Assumptions. | Trạng thái đánh giá được ghi tại Evidence Evaluation. |
| Phạm vi MVP | Quyết định về push, verify tùy chọn, ba loại tin và chức năng vận hành. | Là quyết định sản phẩm, không thay thế bằng chứng người dùng. |
| Bối cảnh mobile | Phiên sử dụng ngắn, gián đoạn, quyền và kết nối thay đổi. | Cần kiểm chứng thiết kế và kỹ thuật trên môi trường mục tiêu. |

Nguồn khảo sát được lưu tại [User and Market Research](User-and-Market-Research) và [Evidence Register](Evidence-Register).

## 3. Truy vết nhu cầu, yêu cầu và User Story

| Evidence / Giả định | User Need | Requirement | User Story |
|---|---|---|---|
| Yêu cầu tài khoản và phân quyền của MVP. | **UN01:** Quản lý hoạt động và tiếp tục hội thoại cá nhân. | **R01:** Xác thực tài khoản và kiểm soát truy cập. | **US01:** Tạo và truy cập tài khoản. |
| SV1-Q10–Q11, Q13; A1. | **UN02:** Trình bày món đồ đủ rõ trước khi liên hệ. | **R02:** Tạo tin bán có cấu trúc. | **US02:** Đăng món đồ cần bán. |
| Giả định bổ sung về nhu cầu chủ động đăng tìm mua. | **UN03:** Công khai nhu cầu chưa được đáp ứng. | **R03:** Hỗ trợ tin tìm mua. | **US03:** Đăng tin tìm mua. |
| Giả định bổ sung về nhu cầu trao đổi đồ. | **UN04:** Tìm người có nhu cầu đổi phù hợp. | **R04:** Hỗ trợ tin trao đổi. | **US04:** Đăng tin trao đổi. |
| SV1-Q6–Q8, Q10, Q18; A1/A3. | **UN05:** Tìm lựa chọn phù hợp nhu cầu và khu vực. | **R05:** Duyệt, tìm kiếm và lọc tin. | **US05:** Tìm tin phù hợp. |
| SV1-Q11, Q16; A1/A2. | **UN06:** Có đủ thông tin để cân nhắc liên hệ. | **R06:** Hiển thị chi tiết tin và hồ sơ đúng trạng thái. | **US06:** Xem thông tin trước khi liên hệ. |
| SV1-Q14–Q15; A1/A3; giả định chat theo tin giữ ngữ cảnh. | **UN07:** Trao đổi thông tin và thỏa thuận thuận tiện. | **R07:** Hội thoại riêng gắn với tin. | **US07:** Liên hệ theo tin đăng. |
| SV1-Q11 có tình huống món đồ đã bán; giả định trạng thái rõ giảm liên hệ không phù hợp. | **UN08:** Biết tin còn nhu cầu hay không. | **R08:** Quản lý nội dung và vòng đời tin. | **US08:** Quản lý nội dung và trạng thái tin. |
| SV1-Q16–Q17; A2; quyết định verify tùy chọn. | **UN09:** Cung cấp tín hiệu xác thực minh bạch. | **R09:** Verify email trường tùy chọn. | **US09:** Xác thực email trường tùy chọn. |
| SV1-Q11; yêu cầu vận hành pilot. | **UN10:** Kiểm soát tương tác và đề nghị xem xét vi phạm. | **R10:** Báo cáo và chặn liên hệ. | **US10:** Báo cáo và chặn tương tác. |
| Báo cáo phát sinh từ US10; yêu cầu quản trị tối thiểu. | **UN11:** Giải quyết báo cáo có căn cứ. | **R11:** Quản trị và lưu quyết định xử lý. | **US11:** Xử lý báo cáo. |
| SV1-Q13; bối cảnh mobile bị gián đoạn. | **UN12:** Tiếp tục công việc mà không mất nội dung. | **R12:** Lưu bản nháp và phục hồi sau lỗi. | **US12:** Tiếp tục nội dung khi bị gián đoạn. |
| SV1-Q14–Q15; giả định thông báo hỗ trợ hội thoại; yêu cầu push trong MVP đầu. | **UN13:** Nhận biết tin mới khi không mở app. | **R13:** Push và điều hướng an toàn đến hội thoại. | **US13:** Nhận biết và tiếp tục hội thoại mới. |

## 4. Truy vết từ User Story đến công việc

| User Story | Tính năng MVP | User Flow | Development Task |
|---|---|---|---|
| US01 | Tài khoản và hồ sơ cơ bản. | UF01, UF02; kiểm tra phiên trong UF04. | [TASK-16](https://github.com/L02-VibeCode/StudentMart/issues/17) |
| US02 | Đăng tin bán. | UF02a. | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) |
| US03 | Biến thể tin Tìm mua. | UF01 chuyển UF02a; UF02b. | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US04 | Biến thể tin Trao đổi. | UF02a, UF02b. | [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US05 | Danh sách, tìm kiếm và bộ lọc. | UF01. | [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16) |
| US06 | Chi tiết tin và hồ sơ chủ tin. | UF01. | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US07 | Chat theo tin. | UF01, UF02b, UF04. | [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |
| US08 | Quản lý và cập nhật trạng thái tin. | UF02b. | [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-07](https://github.com/L02-VibeCode/StudentMart/issues/8) |
| US09 | OTP email trường và nhãn verify. | UF03. | [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16), [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18), [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19) |
| US10 | Báo cáo và chặn. | UF05a. | [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) |
| US11 | Xử lý báo cáo. | UF05b. | [TASK-22](https://github.com/L02-VibeCode/StudentMart/issues/23) |
| US12 | Bản nháp và phục hồi lỗi. | UF02a; xử lý gửi lỗi của UF01 phối hợp với chat. | [TASK-23](https://github.com/L02-VibeCode/StudentMart/issues/24), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5) |
| US13 | Push tin nhắn và mở hội thoại. | UF04. | [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18), [TASK-19](https://github.com/L02-VibeCode/StudentMart/issues/20), [TASK-20](https://github.com/L02-VibeCode/StudentMart/issues/21), [TASK-21](https://github.com/L02-VibeCode/StudentMart/issues/22) |

Tiêu chí chấp nhận tại User Stories được chuyển thành ca kiểm thử trong [TASK-24](https://github.com/L02-VibeCode/StudentMart/issues/25). Các luồng được định nghĩa tại [Critical User Flows](Critical-User-Flows).

## 5. Truy vết các quyết định sản phẩm

Mã D01–D07 sử dụng theo trang [Product Decisions](Product-Decisions).

| Quyết định | Căn cứ | Yêu cầu / công việc bị ảnh hưởng |
|---|---|---|
| **D01 — Điều chỉnh trọng tâm vấn đề** | A1 chưa đủ bằng chứng; Q9–Q10. | R02, R05–R07 là hướng giải pháp cần kiểm chứng; [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13) và [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3) bổ sung căn cứ. |
| **D02 — Thiết kế cho nhu cầu theo thời điểm** | Q4–Q5 không hỗ trợ kỳ vọng nhu cầu thường xuyên. | Ưu tiên hoàn thành tác vụ; [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9), [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26) tuyển và đo theo nhu cầu thật. |
| **D03 — Ưu tiên nguồn tin công nghệ và gia dụng** | Q6–Q7. | Danh mục và bộ lọc R02–R05; [TASK-03](https://github.com/L02-VibeCode/StudentMart/issues/4), [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9). Không loại danh mục khác chỉ từ mẫu nhỏ. |
| **D04 — Giữ giao dịch gần và tự hẹn gặp** | Q18–Q19; A3 được giữ cho bước thử nghiệm. | Khu vực trong R02–R06 và thỏa thuận qua R07; [TASK-15](https://github.com/L02-VibeCode/StudentMart/issues/16), [TASK-04](https://github.com/L02-VibeCode/StudentMart/issues/5), [TASK-05](https://github.com/L02-VibeCode/StudentMart/issues/6), [TASK-06](https://github.com/L02-VibeCode/StudentMart/issues/7). |
| **D05 — Giới hạn ý nghĩa của verify** | Q17 dẫn dắt; A2 chưa được xác nhận. | R09 và nội dung hồ sơ R06; [TASK-10](https://github.com/L02-VibeCode/StudentMart/issues/11), [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13), [TASK-18](https://github.com/L02-VibeCode/StudentMart/issues/19). |
| **D06 — Chuẩn bị nguồn cung trước khi mở rộng pilot** | Q20; A4–A5 còn bất định. | [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9), [TASK-09](https://github.com/L02-VibeCode/StudentMart/issues/10), [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26). |
| **D07 — Chưa mở rộng từ phản hồi chưa đối chiếu** | Chưa có câu trả lời gốc Q21–Q22. | [TASK-01](https://github.com/L02-VibeCode/StudentMart/issues/2), [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3); Rating/Review chưa được đưa vào MVP. |

## 6. Công việc hỗ trợ nghiên cứu và kiểm chứng

Một số task tạo bằng chứng, nền tảng hoặc kết quả nghiệm thu thay vì trực tiếp tạo tính năng người dùng.

| Công việc | Vai trò trong chuỗi truy vết |
|---|---|
| [TASK-01](https://github.com/L02-VibeCode/StudentMart/issues/2) | Đối chiếu nguồn khảo sát trước khi sử dụng làm căn cứ. |
| [TASK-10](https://github.com/L02-VibeCode/StudentMart/issues/11), [TASK-11](https://github.com/L02-VibeCode/StudentMart/issues/12) | Ghi phương pháp, nguồn tuyển, dữ liệu và giới hạn. |
| [TASK-12](https://github.com/L02-VibeCode/StudentMart/issues/13) | Bổ sung evidence cho A1 và cách hiểu verify ở A2. |
| [TASK-13](https://github.com/L02-VibeCode/StudentMart/issues/14) | Cung cấp căn cứ so sánh các phương án thay thế. |
| [TASK-02](https://github.com/L02-VibeCode/StudentMart/issues/3) | Chuyển bằng chứng thành quyết định và cập nhật phạm vi. |
| [TASK-14](https://github.com/L02-VibeCode/StudentMart/issues/15) | Duy trì tài liệu, quyền cộng tác và liên kết. |
| [TASK-17](https://github.com/L02-VibeCode/StudentMart/issues/18) | Kiểm tra khả năng kỹ thuật trước triển khai OTP/push. |
| [TASK-24](https://github.com/L02-VibeCode/StudentMart/issues/25) | Kiểm tra tiêu chí chấp nhận và khả năng sử dụng bản cài đặt. |
| [TASK-25](https://github.com/L02-VibeCode/StudentMart/issues/26) | Chuẩn bị dữ liệu quan sát mức sử dụng chuỗi giá trị. |
| [TASK-08](https://github.com/L02-VibeCode/StudentMart/issues/9), [TASK-09](https://github.com/L02-VibeCode/StudentMart/issues/10) | Chuẩn bị và thực hiện pilot để cập nhật giả định, quyết định. |

Các công việc này không cần được chuyển thành User Story mang vai trò lập trình viên để tạo liên kết hình thức.

## 7. Liên kết kết quả thực hiện

Mỗi Issue lưu đầu ra tương ứng:

| Loại công việc | Kết quả cần liên kết |
|---|---|
| Nghiên cứu | Công cụ, dữ liệu ẩn danh, biên bản, bảng phân tích và giới hạn. |
| Tài liệu | Trang Wiki hoặc bản thay đổi đã được review. |
| Thiết kế | User flow, thiết kế tương tác và các trạng thái liên quan. |
| Phát triển | Pull request, bản chạy được và kết quả kiểm tra. |
| Kiểm thử | Ca kiểm thử, kết quả, điều kiện thiết bị và lỗi phát hiện. |
| Pilot | Nhật ký, chỉ số, phản hồi và quyết định sau thử nghiệm. |

Hiện chưa có kết quả triển khai hoặc pilot để điền vào chuỗi. Các liên kết Issue thể hiện công việc dự kiến, không chứng minh chức năng đã hoàn thành.

Khi bằng chứng hoặc phạm vi thay đổi, cập nhật theo thứ tự:

**Đánh giá bằng chứng → Quyết định → Requirement/User Story → MVP/User Flow → Issue → Kết quả**

---

[User and Market Research](User-and-Market-Research) · [Evidence Evaluation](Evidence-Evaluation) · [Product Decisions](Product-Decisions) · [User Stories](User-Stories) · [Critical User Flows](Critical-User-Flows) · [Project Plan](Project-Plan)