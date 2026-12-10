## Hoàng Thị Trà My

Web Developer, định hướng Backend (PHP / Laravel).

Mình xây dựng ứng dụng web từ thiết kế cơ sở dữ liệu, REST API đến giao diện và triển khai. Hai dự án dưới đây đều đang chạy thực tế và có thể dùng thử.

### Kỹ năng

| | |
|---|---|
| **Backend** | PHP 8, Laravel, REST API, Laravel Sanctum, Queue, Node.js, Express |
| **Cơ sở dữ liệu** | MySQL, thiết kế schema, transaction, khóa dòng (`lockForUpdate`) |
| **Frontend** | HTML, CSS, JavaScript, Blade, Alpine.js, Socket.IO, PWA |
| **Triển khai** | Docker, GitHub Actions (CI), Render, Git |
| **Tích hợp** | Cổng thanh toán VNPay, gửi email SMTP |

### Dự án

**[SportBook](https://github.com/hoangthitramy/sportbook)**: hệ thống đặt sân thể thao trực tuyến<br>
*Laravel 13, MySQL, Sanctum, Node.js, Socket.IO, VNPay, Docker, GitHub Actions*<br>
Demo: [sportbook-s9m2.onrender.com](https://sportbook-s9m2.onrender.com) | [Tài liệu API](https://sportbook-s9m2.onrender.com/docs/api)

- Lịch sân cập nhật theo thời gian thực qua Socket.IO khi có người đặt hoặc hủy
- Giữ chỗ 10 phút, đặt cọc qua VNPay, xử lý IPN; quản lý trạng thái đơn từ giữ chỗ đến hoàn thành, hủy hoặc vắng mặt
- Ngăn đặt trùng giờ bằng transaction và khóa dòng, áp dụng cho cả đơn online lẫn đơn đặt tại quầy
- Trang quản lý cho chủ sân: doanh thu, tỷ lệ lấp đầy, bảng giá theo khung giờ
- Gửi email xác nhận qua queue, chạy kiểm thử tự động bằng GitHub Actions, đóng gói bằng Docker

**[TDT Hub](https://github.com/hoangthitramy/tdt-hub)**: website cộng đồng cho học sinh THPT Tống Duy Tân<br>
*PHP 8 (không dùng framework), MySQL/PDO, JavaScript, PWA*<br>
Website: [truongthpttongduytan.page.gd](https://truongthpttongduytan.page.gd), đang vận hành với người dùng thật

- Bảng tin, hỏi đáp, kho tài liệu ôn thi, câu lạc bộ, danh bạ cựu học sinh, trang quản trị duyệt nội dung
- Tự xây dựng router, SMTP client kèm hàng đợi email, cơ chế nâng cấp cơ sở dữ liệu theo phiên bản
- Hỗ trợ cài đặt như ứng dụng trên điện thoại và truy cập ngoại tuyến (PWA)
- Bảo mật: mã hóa mật khẩu bcrypt, chống CSRF, giới hạn tần suất đăng nhập, kiểm soát file upload, header CSP/HSTS

### Liên hệ

GitHub: [github.com/hoangthitramy](https://github.com/hoangthitramy)
