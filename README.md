<div align="center">

# Hoàng Thị Trà My

**Web Developer &nbsp;|&nbsp; Backend PHP / Laravel**

[SportBook (demo)](https://sportbook-s9m2.onrender.com) &nbsp;·&nbsp; [ParcelHub (demo)](https://parcelhub.onrender.com) &nbsp;·&nbsp; [TDT Hub (website)](https://truongthpttongduytan.page.gd) &nbsp;·&nbsp; [GitHub](https://github.com/hoangthitramy)

</div>

<br>

Lập trình viên web, tập trung vào backend với PHP và Laravel. Có kinh nghiệm tự xây dựng sản phẩm hoàn chỉnh: phân tích nghiệp vụ, thiết kế cơ sở dữ liệu, phát triển REST API, tích hợp thanh toán, làm giao diện và triển khai lên máy chủ. Các dự án dưới đây đều đang hoạt động và có thể truy cập trực tiếp.

<br>

## Kỹ năng

| Lĩnh vực | Công nghệ |
|:--|:--|
| Phân tích nghiệp vụ | Use case, đặc tả use case, quy tắc nghiệp vụ, user story (Given / When / Then), ERD, sơ đồ quy trình, ma trận truy vết |
| Backend | PHP 8, Laravel, REST API, Sanctum, Queue, Node.js, Express |
| Cơ sở dữ liệu | MySQL, thiết kế schema, transaction, xử lý đồng thời |
| Frontend | HTML, CSS, JavaScript, Blade, Alpine.js, Socket.IO, PWA |
| Triển khai | Docker, GitHub Actions, Render, Git |
| Tích hợp | VNPay, SMTP / email |

<br>

## Dự án

### SportBook &nbsp;—&nbsp; Hệ thống đặt sân thể thao trực tuyến

<img src="https://raw.githubusercontent.com/hoangthitramy/sportbook/HEAD/docs/screenshots/cover.png" alt="SportBook" width="100%">

| | |
|:--|:--|
| **Loại dự án** | Cá nhân, thực hiện toàn bộ |
| **Công nghệ** | Laravel 13, MySQL, Sanctum, Node.js, Socket.IO, VNPay, Docker, GitHub Actions |
| **Liên kết** | [Demo](https://sportbook-s9m2.onrender.com) &nbsp;·&nbsp; [Tài liệu API](https://sportbook-s9m2.onrender.com/docs/api) &nbsp;·&nbsp; [Mã nguồn](https://github.com/hoangthitramy/sportbook) |

- Xây dựng REST API cho hai nhóm người dùng: người chơi đặt sân và chủ sân quản lý
- Đồng bộ lịch sân theo thời gian thực bằng Socket.IO khi có lượt đặt hoặc hủy
- Tích hợp đặt cọc qua VNPay, xử lý IPN, giữ chỗ có thời hạn và quản lý vòng đời đơn đặt
- Ngăn trùng lịch bằng transaction và khóa dòng (`lockForUpdate`), áp dụng cho cả đơn online và đơn tại quầy
- Thiết lập CI với GitHub Actions, đóng gói và triển khai bằng Docker

<br>

### ParcelHub &nbsp;—&nbsp; Hệ thống quản lý chuyển phát

<img src="https://raw.githubusercontent.com/hoangthitramy/parcelhub/HEAD/docs/screenshots/admin-reports.png" alt="ParcelHub" width="100%">

| | |
|:--|:--|
| **Loại dự án** | Cá nhân, từ phân tích use case đến cài đặt |
| **Công nghệ** | Laravel 13, MySQL, Sanctum, Blade, Docker, GitHub Actions |
| **Liên kết** | [Demo](https://parcelhub.onrender.com) &nbsp;·&nbsp; [Tài liệu phân tích nghiệp vụ](https://github.com/hoangthitramy/parcelhub/tree/main/docs/ba) &nbsp;·&nbsp; [Mã nguồn](https://github.com/hoangthitramy/parcelhub) |

- Phân tích 6 tác nhân, 17 use case; bộ tài liệu BA gồm đặc tả use case, 35 quy tắc nghiệp vụ, user story kèm tiêu chí chấp nhận, ERD và ma trận truy vết tới code, test
- Mỗi vai trò (khách hàng, quầy, bưu tá, bưu cục, tài xế, quản trị) có màn hình làm việc riêng
- Tạo đơn kèm tính cước theo vùng, khối lượng quy đổi và dự đoán tuyến đi bằng thuật toán Dijkstra trên mạng lưới bưu cục
- Chia chọn, đóng túi theo tuyến; chặn bỏ nhầm túi, giao túi lên xe sai hướng; tài xế báo sự cố tự lùi giờ giao của hàng trên xe
- Tự chuyển hoàn sau 3 lần phát không thành công; in phiếu gửi có mã vạch Code 128
- Đối soát tiền thu hộ giữa bưu tá và bưu cục: số tiền đếm phải khớp sổ mới lập được phiếu nộp
- Trang tổng quan với biểu đồ sản lượng, doanh thu, tỷ lệ đúng hẹn; 44 test tự động, CI build và chạy thử image Docker

<br>

### TDT Hub &nbsp;—&nbsp; Website cộng đồng học sinh THPT Tống Duy Tân

<img src="assets/tdt-hub.png" alt="TDT Hub" width="100%">

| | |
|:--|:--|
| **Loại dự án** | Cá nhân, đang vận hành với người dùng thật |
| **Công nghệ** | PHP 8 (không dùng framework), MySQL / PDO, JavaScript, PWA |
| **Liên kết** | [Website](https://truongthpttongduytan.page.gd) &nbsp;·&nbsp; [Mã nguồn](https://github.com/hoangthitramy/tdt-hub) |

- Phát triển các chức năng bảng tin, hỏi đáp, kho tài liệu ôn thi, câu lạc bộ, danh bạ cựu học sinh và trang quản trị
- Tự xây dựng router, SMTP client có hàng đợi email và cơ chế nâng cấp cơ sở dữ liệu theo phiên bản
- Hỗ trợ cài đặt trên điện thoại và truy cập ngoại tuyến (PWA), giao diện sáng / tối
- Bảo mật: bcrypt, chống CSRF, giới hạn tần suất đăng nhập, kiểm soát tệp tải lên, header CSP / HSTS
