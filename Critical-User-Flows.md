# Critical User Flows — Các luồng người dùng quan trọng

Các luồng mô tả hành động, quyết định, phản hồi và kết quả của người dùng trong phạm vi MVP. Giao dịch trực tiếp diễn ra ngoài ứng dụng; trạng thái hoàn tất do chủ tin tự cập nhật.

| Mã | Luồng | User Story liên quan |
|---|---|---|
| UF01 | Tìm tin và liên hệ | US01, US05, US06, US07 |
| UF02 | Đăng và quản lý trạng thái tin | US01, US02, US03, US04, US08, US12 |
| UF03 | Xác thực email trường tùy chọn | US09 |
| UF04 | Nhận thông báo và tiếp tục hội thoại | US07, US13 |
| UF05 | Báo cáo, chặn và xử lý báo cáo | US10, US11 |

## 1. UF01 — Tìm tin và liên hệ

**Mục tiêu:** Tìm được tin phù hợp và bắt đầu trao đổi với chủ tin.

**Điểm bắt đầu:** Người dùng mở danh sách tin với một nhu cầu cụ thể.

**Kết quả:** Câu hỏi được lưu trong đúng hội thoại; việc đối tác phản hồi được theo dõi riêng.

```mermaid
flowchart TD
    A["Mở danh sách và tìm hoặc lọc tin"] --> B{"Tải kết quả thành công?"}
    B -- "Không" --> C["Thông báo lỗi, giữ điều kiện tìm"]
    C --> D{"Thử lại?"}
    D -- "Có" --> A
    D -- "Không" --> Z["Dừng tìm kiếm"]

    B -- "Có" --> E{"Có tin phù hợp?"}
    E -- "Không" --> F{"Chọn bước tiếp theo"}
    F -- "Đổi bộ lọc" --> A
    F -- "Đăng tìm mua" --> G["Chuyển UF02 với loại Tìm mua"]
    F -- "Dừng" --> Z

    E -- "Có" --> H["Xem chi tiết và hồ sơ chủ tin"]
    H --> I{"Muốn liên hệ?"}
    I -- "Không" --> A
    I -- "Có" --> J{"Đã đăng nhập?"}
    J -- "Chưa" --> K["Đăng nhập và giữ tin đang xem"]
    K --> L{"Đăng nhập thành công?"}
    L -- "Chưa, thử lại" --> K
    L -- "Hủy" --> H
    L -- "Có" --> M{"Tin còn mở và được phép liên hệ?"}
    J -- "Rồi" --> M

    M -- "Không" --> N["Thông báo lý do và quay lại danh sách"]
    N --> A
    M -- "Có" --> O["Mở hoặc dùng lại hội thoại theo tin"]
    O --> P["Soạn và gửi câu hỏi"]
    P --> Q{"Máy chủ xác nhận đã lưu?"}
    Q -- "Không hoặc chưa rõ" --> R["Giữ nội dung và trạng thái chưa xác nhận"]
    R --> S{"Thử gửi lại?"}
    S -- "Có" --> P
    S -- "Không" --> T["Dừng gửi, giữ nội dung"]
    Q -- "Có" --> U["Hiển thị đã gửi, chờ đối tác phản hồi"]
```

### Quy tắc và ngoại lệ

- Người chưa verify vẫn được liên hệ sau khi đăng nhập.
- Không cho người dùng bắt đầu hội thoại với chính mình.
- Trước khi tạo hội thoại hoặc gửi tin nhắn, kiểm tra trạng thái tin, tài khoản và quan hệ chặn.
- Cùng một cặp người dùng và một tin sử dụng lại hội thoại đã có.
- Thử lại sau lỗi không tạo bản sao tin nhắn ngoài ý muốn.
- “Đã gửi” chỉ xác nhận tin nhắn được hệ thống lưu; không đồng nghĩa đã đọc, đã phản hồi hoặc đã giao dịch.
- Nếu đối tác chưa phản hồi, người dùng có thể chờ hoặc tiếp tục tìm tin khác.
- Nội dung đáng ngờ tại trang chi tiết hoặc hội thoại có thể được báo cáo qua UF05.

## 2. UF02 — Đăng và quản lý trạng thái tin

### 2.1. UF02a — Tạo tin đăng

**Mục tiêu:** Công khai món đồ hoặc nhu cầu để người phù hợp có thể tìm và liên hệ.

**Điểm bắt đầu:** Người dùng chọn đăng tin.

**Kết quả:** Tin được máy chủ xác nhận và hiển thị ở trạng thái Đang mở.

```mermaid
flowchart TD
    A["Chọn đăng tin"] --> B{"Đã đăng nhập?"}
    B -- "Chưa" --> C["Đăng nhập"]
    C --> D{"Đăng nhập thành công?"}
    D -- "Chưa, thử lại" --> C
    D -- "Hủy" --> Z["Kết thúc, chưa tạo tin"]
    D -- "Có" --> E["Chọn Bán, Tìm mua hoặc Trao đổi"]
    B -- "Rồi" --> E

    E --> F["Nhập nội dung và chọn khu vực"]
    F --> G["Chụp hoặc chọn ảnh theo loại tin"]
    G --> H{"Thông tin hợp lệ?"}
    H -- "Không" --> I["Chỉ rõ lỗi và giữ nội dung"]
    I --> F
    H -- "Có" --> J["Xem lại và chọn Đăng tin"]

    J --> K{"Máy chủ xác nhận đã tạo tin?"}
    K -- "Có" --> L["Tin Đang mở và có thể được tìm thấy"]
    K -- "Thông tin không hợp lệ" --> I
    K -- "Lỗi mạng hoặc chưa rõ" --> M["Giữ bản nháp, chưa báo thành công"]
    M --> N{"Thử lại?"}
    N -- "Có" --> J
    N -- "Không" --> O["Lưu bản nháp để tiếp tục sau"]
```

### Thông tin theo loại tin

| Loại | Thông tin đặc thù | Kết quả hoàn tất |
|---|---|---|
| Bán | Ảnh món đồ, tình trạng và giá. | Đã bán. |
| Tìm mua | Món cần tìm, yêu cầu và ngân sách nếu có; ảnh tham khảo không bắt buộc. | Đã tìm được. |
| Trao đổi | Ảnh và tình trạng món đang có; món hoặc điều kiện muốn đổi. | Đã trao đổi. |

### Quy tắc và ngoại lệ

- Verify email trường không phải điều kiện đăng tin.
- Khu vực phải thuộc danh sách phục vụ; không bắt buộc GPS.
- Khi không sử dụng camera, người dùng có thể chọn ảnh có sẵn theo quyền của hệ điều hành.
- Tin Bán và Trao đổi thiếu ảnh bắt buộc được giữ ở bản nháp để bổ sung.
- Khi rời biểu mẫu, nội dung được giữ dưới dạng bản nháp cục bộ; người dùng có thể tiếp tục hoặc chủ động xóa.
- Chỉ báo thành công sau khi máy chủ xác nhận; thử lại không tạo tin trùng.
- Nếu tài khoản không còn quyền đăng, thông báo lý do và không công khai tin.

### 2.2. UF02b — Cập nhật và kết thúc tin

**Mục tiêu:** Giữ thông tin tin chính xác và phân biệt hoàn tất nhu cầu với ngừng giao dịch.

```mermaid
flowchart TD
    A["Chủ tin mở tin Đang mở"] --> B{"Chọn hành động"}
    B -- "Sửa thông tin" --> C["Chỉnh sửa và gửi cập nhật"]
    C --> D{"Cập nhật thành công?"}
    D -- "Có" --> A
    D -- "Không" --> E["Giữ nội dung sửa và cho thử lại"]
    E --> C

    B -- "Xem liên hệ" --> F["Mở hội thoại theo tin"]
    F --> G["Tự thỏa thuận và giao dịch ngoài ứng dụng"]
    G --> H{"Nhu cầu đã hoàn tất?"}
    H -- "Chưa" --> A
    H -- "Rồi" --> I["Chọn Đã bán, Đã tìm được hoặc Đã trao đổi"]

    B -- "Đánh dấu hoàn tất" --> I
    B -- "Ngừng giao dịch" --> J["Chọn Đóng tin"]
    B -- "Gỡ tin" --> K["Chọn Gỡ tin"]

    I --> L{"Xác nhận thay đổi?"}
    J --> L
    K --> L
    L -- "Hủy" --> A
    L -- "Xác nhận" --> M{"Máy chủ cập nhật thành công?"}
    M -- "Không" --> N["Giữ trạng thái đã xác nhận trước đó"]
    N --> L
    M -- "Có" --> O["Hiển thị trạng thái mới, loại khỏi tin Đang mở"]
```

### Quy tắc và ngoại lệ

- Chỉ chủ tin được sửa hoặc kết thúc tin của mình; quản trị viên có quyền xử lý riêng.
- Đóng hoặc gỡ tin không được tính là giao dịch hoàn tất.
- Trạng thái Đã bán/Đã tìm được/Đã trao đổi thể hiện cập nhật của chủ tin.
- Tin đã kết thúc không cho tạo hội thoại mới.
- Hội thoại cũ vẫn được xem và tiếp tục theo quyền, phục vụ trao đổi còn lại; quan hệ chặn hoặc hạn chế tài khoản vẫn có hiệu lực.
- Tin bị quản trị viên gỡ không được chủ tin tự khôi phục.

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

## 4. UF04 — Nhận thông báo và tiếp tục hội thoại

**Mục tiêu:** Nhận biết tin nhắn mới và quay lại đúng hội thoại.

**Điểm bắt đầu:** Một tin nhắn mới đã được máy chủ lưu.

**Kết quả:** Người nhận có thể xem và phản hồi tin nhắn, dù có sử dụng push hay không.

```mermaid
flowchart TD
    A["Tin nhắn mới đã được lưu"] --> B["Cập nhật hộp thư và trạng thái chưa đọc"]
    B --> C{"Người nhận đang mở đúng hội thoại?"}

    C -- "Có" --> D["Hiển thị tin mới trong hội thoại"]
    C -- "Không" --> E{"Đủ quyền và điều kiện gửi push?"}
    E -- "Không" --> F["Tin vẫn có trong hộp thư"]
    E -- "Có" --> G["Gửi push đến thiết bị hợp lệ"]

    G --> H{"Người dùng mở từ thông báo?"}
    H -- "Không hoặc chưa nhận được" --> F
    H -- "Có" --> I{"Phiên đăng nhập hợp lệ?"}
    I -- "Không" --> J["Yêu cầu đăng nhập"]
    J --> K{"Đăng nhập thành công?"}
    K -- "Không hoặc hủy" --> Z["Không hiển thị nội dung riêng"]
    K -- "Có" --> L{"Tài khoản có quyền xem hội thoại?"}
    I -- "Có" --> L

    L -- "Không" --> M["Thông báo không thể mở và về hộp thư"]
    L -- "Có" --> N["Mở đúng hội thoại"]

    F --> O["Người dùng chủ động mở hộp thư"]
    O --> I
    N --> P["Hiển thị tin và cập nhật trạng thái đọc"]
    D --> P
    P --> Q["Phản hồi theo UF01"]
```

### Quy tắc và ngoại lệ

- Push tin nhắn thuộc MVP đầu tiên; người dùng có thể từ chối quyền nhận.
- Push không thay thế việc lưu tin nhắn. Lỗi gửi push không làm mất tin trong hội thoại.
- Khi đang mở đúng hội thoại, không tạo thêm thông báo trùng gây nhiễu.
- Thông báo trên màn hình khóa sử dụng nội dung chung, không hiển thị thông tin trao đổi nhạy cảm.
- Đăng xuất hoặc đổi tài khoản phải cập nhật liên kết thiết bị nhận push.
- Mọi thao tác mở từ thông báo đều kiểm tra lại phiên và quyền, kể cả thông báo cũ.
- Chặn liên hệ hoặc hạn chế tài khoản ngăn phát sinh tin nhắn và push mới trái quyền.
- Việc nhận push phụ thuộc kết nối, quyền và hệ điều hành; hộp thư là nơi truy cập tin khi push không được nhận.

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

| Tình huống | Hành vi cần giữ nhất quán |
|---|---|
| Chưa verify | Không chặn đăng tin hoặc chat. |
| Phiên đăng nhập hết hạn | Yêu cầu đăng nhập lại; giữ ngữ cảnh cần tiếp tục khi phù hợp. |
| Tải dữ liệu thất bại | Phân biệt lỗi tải với danh sách không có kết quả. |
| Gửi yêu cầu chưa được xác nhận | Không hiển thị thành công; giữ nội dung và cho thử lại an toàn. |
| Tin thay đổi trong lúc xem | Kiểm tra lại trạng thái trước hành động phụ thuộc vào tin. |
| Thông báo cũ hoặc sai tài khoản | Kiểm tra quyền trước khi mở nội dung riêng. |
| Người dùng hủy hoặc quay lại | Cho phép thoát và bảo toàn nội dung đang soạn theo phạm vi bản nháp. |
| Giao dịch ngoài ứng dụng | Không tự suy ra thành công từ tin nhắn, cuộc hẹn hoặc việc đóng tin. |

---

[User Stories](User-Stories) · [MVP Scope](MVP-Scope) · [Project Plan](Project-Plan) · [Traceability](Traceability)