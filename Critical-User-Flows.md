# Critical User Flows — Các luồng người dùng quan trọng

Các luồng mô tả hành động, quyết định, phản hồi và kết quả của người dùng trong phạm vi MVP. Giao dịch trực tiếp diễn ra ngoài ứng dụng; trạng thái hoàn tất do chủ tin tự cập nhật.

| Mã | Luồng | User Story liên quan |
|---|---|---|
| UF01 | Tìm tin và liên hệ | US01, US05, US06, US07 |
| UF02 | Đăng và quản lý trạng thái tin | US01, US02, US03, US04, US08, US12 |
| UF03 | Xác thực email trường tùy chọn | US09 |
| UF04 | Nhận thông báo và tiếp tục hội thoại | US07, US13 |
| UF05 | Báo cáo, chặn và xử lý báo cáo | US10, US11 |

## UF01 — Tìm tin và liên hệ

**User Story liên quan:** US01, US05, US06, US07.

**Điểm bắt đầu:** Người dùng mở danh sách tin với một nhu cầu cụ thể.

**Mục tiêu:** Tìm được tin phù hợp và gửi câu hỏi đến chủ tin.

**Kết quả mong đợi:** Tin nhắn được máy chủ xác nhận lưu trong đúng hội thoại. Việc người nhận phản hồi hoặc hai bên giao dịch được theo dõi riêng.

### UF01a — Tìm và chọn tin

```mermaid
flowchart TD
    A["Mở danh sách tin"] --> B["Nhập từ khóa hoặc chọn bộ lọc"]
    B --> C{"Tải dữ liệu thành công?"}
    C -- Không --> D{"Thử lại?"}
    D -- Có --> B
    D -- Không --> Z["Kết thúc tìm kiếm"]
    C -- Có --> E{"Có tin phù hợp?"}
    E -- Không --> F{"Chọn bước tiếp theo"}
    F -- Điều chỉnh bộ lọc --> B
    F -- Đăng tìm mua --> G["Chuyển sang UF02a"]
    F -- Dừng --> Z
    E -- Có --> H["Xem chi tiết tin và hồ sơ chủ tin"]
    H --> I{"Muốn liên hệ?"}
    I -- Không --> B
    I -- Có --> J["Chuyển sang UF01b"]
```

### UF01b — Mở hội thoại và gửi tin nhắn

```mermaid
flowchart TD
    A["Chọn liên hệ chủ tin"] --> B{"Đã đăng nhập?"}
    B -- Không --> C["Đăng nhập"]
    C --> D{"Đăng nhập thành công?"}
    D -- Không --> E["Thử lại hoặc quay về tin"]
    D -- Có --> F{"Đang xem tin của chính mình?"}
    B -- Có --> F
    F -- Có --> G["Không mở hội thoại với chính mình"]
    F -- Không --> H{"Đã có hội thoại với chủ tin về tin này?"}
    H -- Có --> I{"Còn quyền truy cập?"}
    H -- Không --> J{"Tin đang mở và được phép liên hệ?"}
    J -- Không --> K["Thông báo không thể liên hệ"]
    J -- Có --> L["Tạo hoặc lấy hội thoại duy nhất"]
    I -- Không --> K
    I -- Có --> M["Mở hội thoại và trạng thái tin"]
    L --> M
    M --> N["Soạn và gửi tin nhắn"]
    N --> O{"Còn quyền gửi và không bị chặn?"}
    O -- Không --> P["Thông báo không thể gửi"]
    O -- Có --> Q["Gửi đến máy chủ"]
    Q --> R{"Máy chủ xác nhận đã lưu?"}
    R -- Có --> S["Hiển thị đã gửi"]
    R -- Không --> T["Giữ nội dung và báo chưa xác nhận"]
    T --> U{"Thử lại?"}
    U -- Có --> O
    U -- Không --> V["Dừng gửi, giữ nội dung để tiếp tục"]
    S --> W["Chờ phản hồi hoặc tiếp tục tìm tin"]
```

### Quy tắc và ngoại lệ

- Người chưa verify vẫn được liên hệ sau khi đăng nhập.
- Không tạo hội thoại với chính mình.
- Chỉ tạo hội thoại mới từ tin đang mở, khi tài khoản còn quyền và không có quan hệ chặn.
- Hội thoại đã tồn tại được sử dụng lại. Nếu tin đã hoàn tất hoặc được chủ tin đóng, hội thoại vẫn có thể tiếp tục theo quyền hiện tại.
- Quyền truy cập và quyền gửi được kiểm tra riêng. Có thể được xem lịch sử nhưng không được gửi thêm khi bị chặn.
- Thử lại cùng một lần gửi không tạo tin nhắn trùng.
- “Đã gửi” chỉ xác nhận máy chủ lưu tin nhắn.
- Khi chưa có phản hồi, người dùng có thể chờ, quay lại hộp thư hoặc tìm tin khác.
- Nội dung đáng ngờ có thể được báo cáo qua UF05.

### Quy tắc lọc giá

- Khi có bộ lọc giá, chỉ giữ tin có giá bán hoặc ngân sách phù hợp khoảng đã chọn.
- Tin không khai báo giá/ngân sách không xuất hiện trong kết quả lọc giá.
- Khi bỏ bộ lọc giá, các tin này có thể xuất hiện theo những điều kiện còn lại.
- Thiếu giá không được hiển thị thành giá 0 hoặc “miễn phí”.

## UF02 — Đăng và quản lý trạng thái tin

**User Story liên quan:** US01, US02, US03, US04, US08, US12.

### UF02a — Tạo tin đăng

**Điểm bắt đầu:** Người dùng có món đồ hoặc nhu cầu và chọn đăng tin.

**Mục tiêu:** Công khai thông tin để người phù hợp có thể tìm và liên hệ.

**Kết quả mong đợi:** Tin được máy chủ xác nhận lưu và hiển thị ở trạng thái Đang mở.

```mermaid
flowchart TD
    A["Chọn đăng tin"] --> B{"Đã đăng nhập?"}
    B -- Không --> C["Đăng nhập"]
    C --> D{"Thành công?"}
    D -- Không --> E["Thử lại hoặc kết thúc"]
    D -- Có --> F["Chọn Bán, Tìm mua hoặc Trao đổi"]
    B -- Có --> F
    F --> G["Nhập thông tin và chọn khu vực"]
    G --> H["Chụp hoặc chọn ảnh theo loại tin"]
    H --> I{"Thông tin hợp lệ?"}
    I -- Không --> J["Hiện lỗi và giữ nội dung"]
    J --> G
    I -- Có --> K["Chọn đăng tin"]
    K --> L{"Còn quyền đăng?"}
    L -- Không --> M["Thông báo và giữ bản nháp"]
    L -- Có --> N["Gửi tin lên máy chủ"]
    N --> O{"Máy chủ xác nhận đã lưu?"}
    O -- Có --> P["Tin Đang mở và có thể được tìm thấy"]
    O -- Không --> Q["Giữ nội dung, báo chưa xác nhận"]
    Q --> R{"Tiếp tục thế nào?"}
    R -- Thử lại an toàn --> L
    R -- Lưu để tiếp tục sau --> S["Giữ bản nháp cục bộ"]
```

#### Thông tin theo loại tin

| Loại tin | Thông tin đặc thù | Kết quả hoàn tất |
|---|---|---|
| Bán | Ảnh món đồ, tình trạng, mô tả và giá bán. | Đã bán. |
| Tìm mua | Món cần tìm, yêu cầu và ngân sách nếu có; ảnh tham khảo không bắt buộc. | Đã tìm được. |
| Trao đổi | Ảnh, tình trạng món đang có và món hoặc điều kiện muốn đổi. | Đã trao đổi. |

#### Quy tắc và ngoại lệ

- Verify email trường không phải điều kiện đăng tin.
- Khu vực phải thuộc danh sách phục vụ; không bắt buộc GPS.
- Khi không sử dụng camera, có thể chọn ảnh sẵn có theo quyền của hệ điều hành.
- Tin Bán và Trao đổi thiếu ảnh bắt buộc được giữ ở bản nháp để bổ sung.
- Khi rời biểu mẫu, nội dung được giữ dưới dạng bản nháp cục bộ; người dùng có thể tiếp tục hoặc chủ động xóa.
- Không báo đăng thành công khi chưa có xác nhận từ máy chủ.
- Khi kết quả lần gửi trước chưa rõ, thao tác thử lại phải đối chiếu lần gửi đó để tránh tạo tin trùng.
- Nếu tài khoản không còn quyền đăng, không công khai tin.

### UF02b — Cập nhật và kết thúc tin

**Điểm bắt đầu:** Chủ tin mở một tin đã đăng.

**Mục tiêu:** Giữ thông tin chính xác và phân biệt hoàn tất nhu cầu với ngừng giao dịch.

**Kết quả mong đợi:** Nội dung hoặc trạng thái được cập nhật sau xác nhận từ máy chủ; tin đã kết thúc không còn trong kết quả tìm kiếm tin đang mở.

```mermaid
flowchart TD
    A["Mở tin của mình"] --> B{"Còn quyền quản lý tin?"}
    B -- Không --> C["Thông báo giới hạn quyền"]
    B -- Có --> D{"Muốn thực hiện việc gì?"}
    D -- Sửa thông tin --> E["Chỉnh nội dung"]
    E --> F{"Thông tin hợp lệ?"}
    F -- Không --> E
    F -- Có --> K["Gửi cập nhật"]
    D -- Tiếp tục giao dịch --> G["Mở hội thoại đã có"]
    G --> H["Tự thỏa thuận và giao dịch ngoài app"]
    H --> I{"Nhu cầu đã hoàn tất?"}
    I -- Chưa --> A
    I -- Rồi --> J["Chọn Đã bán, Đã tìm được hoặc Đã trao đổi"]
    D -- Ngừng giao dịch --> L["Chọn đóng hoặc gỡ tin"]
    J --> M{"Xác nhận thay đổi?"}
    L --> M
    M -- Không --> A
    M -- Có --> K
    K --> N{"Máy chủ xác nhận?"}
    N -- Không --> O["Báo lỗi, giữ trạng thái đã xác nhận trước đó"]
    O --> P{"Thử lại?"}
    P -- Có --> K
    P -- Không --> A
    N -- Có --> Q["Hiển thị nội dung và trạng thái mới"]
    Q --> R{"Tin còn đang mở?"}
    R -- Có --> S["Tiếp tục hiển thị trong tìm kiếm"]
    R -- Không --> T["Loại khỏi tìm kiếm đang mở và chặn hội thoại mới"]
```

#### Quy tắc và ngoại lệ

- Chỉ chủ tin được sửa hoặc kết thúc tin của mình; quản trị viên có quyền xử lý riêng.
- Hoàn tất nhu cầu, đóng tin và gỡ tin là các kết quả khác nhau.
- Đóng hoặc gỡ tin không được tính là giao dịch hoàn tất.
- Nhãn Đã bán/Đã tìm được/Đã trao đổi thể hiện cập nhật của chủ tin, không phải xác nhận giao dịch của nền tảng.
- Tin đã hoàn tất, đóng hoặc bị gỡ không cho tạo hội thoại mới.
- Hội thoại đã tồn tại có thể tiếp tục sau khi chủ tin hoàn tất hoặc đóng tin, nếu người tham gia còn quyền và không có quan hệ chặn.
- Nếu quản trị viên gỡ tin hoặc hạn chế tài khoản, khả năng truy cập và gửi tin được kiểm tra theo quyền hiện tại.
- Chủ tin không thể tự khôi phục tin bị quản trị viên gỡ.
- Thay đổi chỉ được hiển thị là thành công sau khi máy chủ xác nhận.

## 3. UF03 — Xác thực email trường tùy chọn

**Mục tiêu:** Bổ sung tín hiệu xác thực email trên hồ sơ mà không cản trở việc sử dụng ứng dụng.

**Điều kiện:** Người dùng đã đăng nhập.

**Kết quả:** Có nhãn xác thực hoặc tiếp tục sử dụng với trạng thái chưa xác thực.

```mermaid
flowchart TD
    A["Mở mục xác thực trong hồ sơ"] --> B["Đọc ý nghĩa và giới hạn của nhãn"]
    B --> C{"Muốn xác thực?"}
    C -- "Không" --> Z["Tiếp tục sử dụng, chưa verify"]
    C -- "Có" --> D["Nhập email trường"]

    D --> E{"Email và miền hợp lệ?"}
    E -- "Không" --> F["Giải thích lỗi hoặc miền chưa hỗ trợ"]
    F -- "Sửa email" --> D
    F -- "Bỏ qua" --> Z

    E -- "Có" --> G["Yêu cầu gửi OTP"]
    G --> H{"Yêu cầu gửi được tiếp nhận?"}
    H -- "Không" --> I["Thông báo lỗi hoặc thời gian cần chờ"]
    I -- "Thử lại khi được phép" --> G
    I -- "Bỏ qua" --> Z

    H -- "Có" --> J["Nhập OTP nhận được"]
    J --> K{"OTP hợp lệ và còn hạn?"}
    K -- "Có" --> L["Cấp nhãn đã xác thực email trường"]
    K -- "Không" --> M{"Chọn cách tiếp tục"}
    M -- "Nhập lại khi được phép" --> J
    M -- "Gửi mã mới khi được phép" --> G
    M -- "Bỏ qua" --> Z
```

### Quy tắc và ngoại lệ

- Không yêu cầu xác thực để đăng tin hoặc chat.
- Việc hệ thống tiếp nhận yêu cầu gửi OTP không đồng nghĩa email đã đến hộp thư.
- OTP sai, hết hạn hoặc vượt giới hạn thử có thông báo rõ; gửi lại tuân theo thời gian chờ.
- Nhãn chỉ xác nhận quyền truy cập email trường được hỗ trợ tại thời điểm xác thực.
- Không công khai địa chỉ email.
- Khi đổi email xác thực, nhãn bị thu hồi cho đến khi xác thực lại.
- Nếu kết quả nghiên cứu cho thấy nhãn bị hiểu sai, điều chỉnh nội dung giải thích và cách hiển thị; không dùng nhãn “người bán an toàn” hoặc “uy tín bảo đảm”.

## UF04 — Nhận thông báo và tiếp tục hội thoại

**User Story liên quan:** US07, US13.

**Điểm bắt đầu:** Một tin nhắn mới đã được máy chủ lưu.

**Mục tiêu:** Giúp người nhận biết có tin mới và tiếp tục đúng hội thoại.

**Kết quả mong đợi:** Người nhận có thể xem và phản hồi theo quyền hiện tại, kể cả khi không sử dụng push.

```mermaid
flowchart TD
    A["Tin nhắn được máy chủ lưu"] --> B["Cập nhật hội thoại và trạng thái chưa đọc"]
    B --> C{"Người nhận đang mở đúng hội thoại?"}
    C -- Có --> D["Hiển thị tin mới trong hội thoại"]
    C -- Không --> E{"Đủ điều kiện gửi push?"}
    E -- Không --> F["Tin mới vẫn có trong hộp thư"]
    E -- Có --> G["Gửi thông báo có nội dung chung"]
    G --> H{"Người dùng nhận và chạm thông báo?"}
    H -- Không --> F
    H -- Có --> I{"Có phiên đăng nhập hợp lệ?"}
    I -- Không --> J["Yêu cầu đăng nhập"]
    J --> K{"Đăng nhập thành công?"}
    K -- Không --> L["Dừng mở nội dung riêng"]
    K -- Có --> M{"Tài khoản hiện tại còn quyền truy cập?"}
    I -- Có --> M
    M -- Không --> N["Thông báo không thể mở và về hộp thư"]
    M -- Có --> O["Mở đúng hội thoại"]
    F --> P["Người dùng mở hộp thư khi cần"]
    P --> I
    D --> Q["Xem và phản hồi theo quyền gửi hiện tại"]
    O --> Q
```

### Quy tắc và ngoại lệ

- Push tin nhắn thuộc MVP đầu tiên; quyền nhận thông báo là lựa chọn của người dùng.
- Tin nhắn được lưu độc lập với việc gửi push. Không nhận được push không đồng nghĩa không có tin nhắn.
- Thông báo trên màn hình khóa sử dụng nội dung chung, không chứa nội dung trao đổi nhạy cảm.
- Mọi thao tác mở thông báo đều kiểm tra phiên và quyền hiện tại, kể cả thông báo cũ.
- Tài khoản đang đăng nhập không có quyền thì không được xem hội thoại, dù thiết bị từng nhận thông báo.
- Khi đang mở đúng hội thoại, hiển thị tin mới trực tiếp và tránh thông báo trùng.
- Đăng xuất hoặc đổi tài khoản phải cập nhật liên kết thiết bị nhận push.
- Quan hệ chặn hoặc hạn chế tài khoản ngăn phát sinh tin nhắn và push mới trái quyền.
- Việc gửi phản hồi tuân theo US07 và UF01b.

## 5. UF05 — Báo cáo, chặn và xử lý báo cáo

### 5.1. UF05a — Người dùng báo cáo hoặc chặn

**Mục tiêu:** Kiểm soát liên hệ không mong muốn và gửi nội dung cần xem xét.

```mermaid
flowchart TD
    A["Xem tin, hồ sơ hoặc hội thoại"] --> B{"Chọn hành động"}
    B -- "Báo cáo" --> C["Chọn lý do và nhập mô tả"]
    C --> D{"Thông tin hợp lệ?"}
    D -- "Không" --> C
    D -- "Có" --> E["Gửi báo cáo"]
    E --> F{"Máy chủ xác nhận?"}
    F -- "Không" --> G["Giữ nội dung và cho thử lại"]
    G --> E
    F -- "Có" --> H["Báo cáo đã tiếp nhận để xem xét"]

    H --> I{"Muốn chặn liên hệ?"}
    I -- "Không" --> Z["Quay lại nội dung trước đó"]
    I -- "Có" --> J["Xác nhận chặn"]
    B -- "Chặn" --> J
    B -- "Hủy" --> Z

    J --> K{"Xác nhận?"}
    K -- "Hủy" --> Z
    K -- "Có" --> L{"Cập nhật chặn thành công?"}
    L -- "Không" --> M["Thông báo lỗi, chưa xác nhận đã chặn"]
    M --> J
    L -- "Có" --> N["Ngăn liên hệ mới, giữ lịch sử theo quyền"]
```

### Quy tắc

- Gửi báo cáo và chặn là hai hành động độc lập.
- Báo cáo thành công chỉ xác nhận đã tiếp nhận, không kết luận đối tượng vi phạm.
- Chặn có hiệu lực với liên hệ mới; không tự xóa lịch sử hội thoại.
- Người dùng có thể rời biểu mẫu trước khi gửi.
- Các hành động báo cáo và chặn yêu cầu đăng nhập.

### 5.2. UF05b — Quản trị viên xử lý báo cáo

**Mục tiêu:** Xem xét nội dung và ghi nhận quyết định có căn cứ.

```mermaid
flowchart TD
    A["Mở danh sách báo cáo"] --> B{"Có quyền quản trị?"}
    B -- "Không" --> Z["Từ chối truy cập"]
    B -- "Có" --> C["Xem báo cáo và nội dung liên quan"]
    C --> D{"Đủ căn cứ xử lý?"}

    D -- "Chưa" --> E["Ghi nhận chưa đủ căn cứ, giữ trạng thái chờ"]
    D -- "Có" --> F{"Có vi phạm?"}
    F -- "Không" --> G["Ghi kết luận không vi phạm"]
    F -- "Có" --> H["Chọn gỡ tin hoặc hạn chế tài khoản"]

    G --> I["Nhập lý do và xác nhận quyết định"]
    H --> I
    I --> J{"Lưu và áp dụng thành công?"}
    J -- "Không" --> K["Thông báo lỗi và cho thử lại"]
    K --> I
    J -- "Có" --> L["Lưu người xử lý, thời điểm và kết quả"]
```

Quản trị viên chỉ xem dữ liệu trong phạm vi quyền được cấp. Tin bị gỡ hoặc tài khoản bị hạn chế phải được xử lý nhất quán ở danh sách, chi tiết và các thao tác liên quan.

## 6. Nguyên tắc chung giữa các luồng

| Tình huống | Hành vi thống nhất |
|---|---|
| Chưa verify email trường | Không chặn đăng tin hoặc chat khi người dùng đã đăng nhập và có quyền. |
| Phiên đăng nhập hết hạn | Yêu cầu đăng nhập lại trước thao tác cần quyền; giữ ngữ cảnh phù hợp để tiếp tục. |
| Tin đang mở | Cho tạo hội thoại mới nếu không phải tin của chính mình, tài khoản có quyền và không có quan hệ chặn. |
| Tin đã hoàn tất hoặc được chủ tin đóng | Không tạo hội thoại mới; hội thoại đã tồn tại có thể tiếp tục theo quyền hiện tại. |
| Tin bị quản trị viên gỡ | Không cho tạo hội thoại mới; xử lý lịch sử và quyền gửi theo quyết định quản trị, không cho chủ tin tự khôi phục tin. |
| Có quan hệ chặn | Không gửi thêm tin nhắn hoặc push; lịch sử được giữ theo quyền truy cập. |
| Tải dữ liệu thất bại | Hiển thị lỗi tải, không diễn giải thành không có kết quả. |
| Gửi chưa được xác nhận | Giữ nội dung và cho thử lại an toàn; không báo thành công hoặc tạo bản sao ngoài ý muốn. |
| Tin nhắn đã gửi | Chỉ xác nhận máy chủ lưu; không suy ra đã đọc, phản hồi hoặc giao dịch. |
| Áp dụng lọc giá | Loại tin không có giá/ngân sách; không quy đổi thông tin thiếu thành giá 0. |
| Thông báo cũ hoặc khác tài khoản | Kiểm tra lại phiên và quyền trước khi hiển thị nội dung riêng. |
| Từ chối hoặc không nhận push | Vẫn có thể truy cập tin mới và trả lời qua hộp thư. |
| Giao dịch ngoài ứng dụng | Không suy ra thành công từ tin nhắn, cuộc hẹn hoặc việc đóng/gỡ tin. |

---

[User Stories](User-Stories) · [MVP Scope](MVP-Scope) · [Project Plan](Project-Plan) · [Traceability](Traceability)