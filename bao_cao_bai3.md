### Phần 1: Báo cáo phân tích (I/O) và Thiết kế giải pháp

**1. Xác định công cụ:**
* **Giải pháp:** Sử dụng **Cookie**.
* **Lý do:** Yêu cầu nghiệp vụ đòi hỏi phải nhớ thiết lập trong 30 ngày. [cite_start]Session không phù hợp vì nó bị giới hạn bởi vòng đời của một phiên làm việc (bị xóa khi tắt trình duyệt). [cite_start]Để duy trì các thiết lập dài hạn, ta bắt buộc phải cấu hình Cookie.

**2. Chặn bẫy dữ liệu XSS:**
* **Nguy cơ:** Lỗ hổng XSS xảy ra khi Hacker chèn mã JavaScript độc hại vào giao diện để chạy lệnh `document.cookie` nhằm đánh cắp thông tin.
* [cite_start]**Giải pháp:** Bật cờ **`HttpOnly = true`** khi khởi tạo Cookie. [cite_start]Thuộc tính này ngăn chặn triệt để môi trường thực thi phía Client (như JavaScript) can thiệp hoặc đọc nội dung của Cookie. Kết hợp thêm cờ **`Secure = true`** để đảm bảo Cookie chỉ được truyền đi trên môi trường mạng HTTPS an toàn.