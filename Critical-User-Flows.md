# Critical User Flows - Các luồng người dùng quan trọng
Các sơ đồ mô tả logic sản phẩm, không phải UI hoàn chỉnh. Mermaid có thể đưa trực tiếp vào GitHub Wiki hỗ trợ Mermaid.

## 12.1 Luồng A Tìm tin và liên hệ

```mermaid
flowchart TD
    A["Mở ứng dụng với nhu cầu tìm đồ"] --> B["Chọn loại tin và nhập bộ lọc"]
    B --> C{"Có tin phù hợp?"}
    C -- Không --> D["Nới bộ lọc hoặc đăng tìm mua"]
    D --> B
    C -- Có --> E["Xem món đồ và hồ sơ người đăng"]
    E --> F{"Muốn liên hệ?"}
    F -- Không --> B
    F -- Có --> G{"Đã đăng nhập?"}
    G -- Không --> H["Đăng nhập rồi quay lại tin"]
    H --> I{"Tin còn hoạt động và không bị chặn?"}
    G -- Có --> I
    I -- Không --> J["Thông báo và chọn tin khác"]
    J --> B
    I -- Có --> K["Mở hội thoại theo tin và gửi câu hỏi"]
    K --> L{"Gửi thành công?"}
    L -- Không --> M["Giữ nội dung và thử lại"]
    M --> K
    L -- Có --> N["Hai bên trao đổi và tự thỏa thuận điểm gặp"]
    N --> O["Kết quả liên hệ được đối tác"]
```

**Bắt đầu:** người dùng có nhu cầu. **Kết quả giá trị:** liên hệ được người đăng; app không tự xác nhận đã mua. Người dùng có thể bỏ cuộc nếu không có kết quả phù hợp. Nếu gặp nội dung đáng ngờ ở bước xem tin hoặc chat, có thể chuyển sang báo cáo/chặn.

## 12.2 Luồng B Đăng tin và đóng tin

```mermaid
flowchart TD
    A["Có đồ bán hoặc nhu cầu đăng tin"] --> B{"Đã đăng nhập?"}
    B -- Không --> C["Đăng nhập"]
    C --> D["Chọn Bán hoặc Tìm mua hoặc Trao đổi"]
    B -- Có --> D
    D --> E["Nhập trường theo loại tin và chọn khu vực"]
    E --> F["Chụp hoặc chọn ảnh khi cần"]
    F --> G{"Thông tin hợp lệ?"}
    G -- Không --> H["Hiện lỗi và giữ bản nháp"]
    H --> E
    G -- Có --> I["Gửi tin lên máy chủ"]
    I --> J{"Máy chủ xác nhận?"}
    J -- Không --> K["Giữ bản nháp và thử lại an toàn"]
    K --> I
    J -- Có --> L["Tin Active và người khác tìm thấy"]
    L --> M{"Có người liên hệ?"}
    M -- Chưa --> N["Sửa thông tin hoặc tiếp tục chờ"]
    N --> L
    M -- Có --> O["Trao đổi và tự hẹn gặp"]
    O --> P{"Nhu cầu đã hoàn tất?"}
    P -- Chưa --> L
    P -- Rồi --> Q["Chủ tin đóng tin"]
    Q --> R["Không xuất hiện trong tìm kiếm Active"]
```

Tin Active có thể được chủ tin ẩn hoặc quản trị gỡ khi vi phạm. Đó là kết thúc khác của vòng đời; không phải giao dịch thành công. Việc xác thực email không là điều kiện để hoàn tất flow đăng tin.

## 12.3 Luồng C Xác thực email tùy chọn

```mermaid
flowchart TD
    A["Mở hồ sơ"] --> B{"Muốn xác thực email trường?"}
    B -- Không --> C["Tiếp tục dùng với trạng thái chưa xác thực"]
    B -- Có --> D["Đọc ý nghĩa nhãn và nhập email"]
    D --> E{"Miền được hỗ trợ?"}
    E -- Không --> F["Thông báo chưa hỗ trợ và cho bỏ qua"]
    F --> C
    E -- Có --> G["Gửi OTP và nhập mã"]
    G --> H{"Mã hợp lệ và còn hạn?"}
    H -- Không --> I["Thông báo lỗi và giới hạn thử lại"]
    I --> J{"Tiếp tục?"}
    J -- Không --> C
    J -- Có --> G
    H -- Có --> K["Gắn nhãn đã xác thực email trường"]
    K --> L["Hiển thị ý nghĩa nhãn và giữ email riêng tư"]
```

Luồng C chỉ được triển khai khi A04/A07 đáp ứng. Nếu kiểm tra cho thấy nhãn gây hiểu nhầm, nhóm sửa cách diễn đạt hoặc hoãn thay vì dùng nhãn “uy tín”.

