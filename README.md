<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Hoàng Thị Trà My — Web Developer, Business Analysis" width="100%">
</picture>

<p align="center">
  <a href="https://parcelhub.onrender.com"><b>ParcelHub</b></a> &nbsp;·&nbsp;
  <a href="https://sportbook-s9m2.onrender.com"><b>SportBook</b></a> &nbsp;·&nbsp;
  <a href="https://truongthpttongduytan.page.gd"><b>TDT Hub</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/hoangthitramy?tab=repositories">Tất cả repository</a>
</p>

Mình là lập trình viên web, làm chính ở backend với PHP và Laravel. Mình thích đi từ gốc của bài toán: ngồi với nghiệp vụ, viết ra use case và quy tắc, thiết kế dữ liệu, rồi mới cài đặt, viết test và đưa lên máy chủ. Ba sản phẩm bên dưới đều đang chạy, bấm vào là dùng thử được.

<br>

## Cách mình làm một dự án

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/process-dark.svg">
  <img src="assets/process-light.svg" alt="Phân tích → Thiết kế → Cài đặt → Kiểm thử → Triển khai" width="100%">
</picture>

<br>

## Kỹ năng

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
  <img src="assets/skills-light.svg" alt="Phân tích nghiệp vụ: use case, đặc tả use case, quy tắc nghiệp vụ, user story, ERD, ma trận truy vết. Backend: PHP 8, Laravel, REST API, Sanctum, Queue, Node.js, Express, Socket.IO. Cơ sở dữ liệu: MySQL, SQLite, transaction, khóa dòng. Frontend: HTML, CSS, JavaScript, Blade, Alpine.js, PWA. Triển khai: Git, Docker, GitHub Actions, Render, PHPUnit. Tích hợp: VNPay, SMTP, webhook." width="100%">
</picture>

<br>

## Dự án

### ParcelHub

**Hệ thống quản lý chuyển phát nhiều bưu cục** &nbsp;·&nbsp; dự án cá nhân, từ phân tích use case đến triển khai

[Dùng thử](https://parcelhub.onrender.com) &nbsp;·&nbsp; [Tài liệu phân tích nghiệp vụ](https://github.com/hoangthitramy/parcelhub/tree/main/docs/ba) &nbsp;·&nbsp; [Mã nguồn](https://github.com/hoangthitramy/parcelhub)

<img src="https://raw.githubusercontent.com/hoangthitramy/parcelhub/HEAD/docs/screenshots/admin-reports.png" alt="ParcelHub, trang tổng quan" width="100%">

<table>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/hoangthitramy/parcelhub/HEAD/docs/screenshots/postman.png" alt="Việc hôm nay của bưu tá"></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/hoangthitramy/parcelhub/HEAD/docs/screenshots/hub-bag.png" alt="Đóng túi tại bưu cục"></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/hoangthitramy/parcelhub/HEAD/docs/screenshots/cod.png" alt="Đối soát tiền thu hộ"></td>
  </tr>
  <tr>
    <td align="center"><sub>Việc hôm nay của bưu tá</sub></td>
    <td align="center"><sub>Đóng túi theo hướng</sub></td>
    <td align="center"><sub>Đối soát tiền thu hộ</sub></td>
  </tr>
</table>

`Laravel 13` `MySQL` `Sanctum` `Blade` `PHPUnit` `Docker` `GitHub Actions`

- **Phân tích:** 6 tác nhân, 17 use case, 35 quy tắc nghiệp vụ, user story có tiêu chí chấp nhận, ERD và ma trận truy vết từ use case tới code và test
- **Nghiệp vụ:** tính cước theo vùng và khối lượng quy đổi, tìm tuyến nhanh nhất bằng Dijkstra, chặn bỏ nhầm túi và giao túi lên xe sai hướng, tự chuyển hoàn sau 3 lần phát lỗi
- **Tiền thu hộ:** bưu tá nộp cuối ca, số tiền đếm phải khớp sổ đến từng đồng mới lập được phiếu nộp
- **Chất lượng:** 44 test tự động, mọi bước chuyển trạng thái chạy trong transaction có khóa dòng, CI build và chạy thử image Docker

<br>

### SportBook

**Đặt sân thể thao trực tuyến** &nbsp;·&nbsp; dự án cá nhân, thực hiện toàn bộ

[Dùng thử](https://sportbook-s9m2.onrender.com) &nbsp;·&nbsp; [Tài liệu API](https://sportbook-s9m2.onrender.com/docs/api) &nbsp;·&nbsp; [Mã nguồn](https://github.com/hoangthitramy/sportbook)

<img src="https://raw.githubusercontent.com/hoangthitramy/sportbook/HEAD/docs/screenshots/cover.png" alt="SportBook" width="100%">

<table>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/hoangthitramy/sportbook/HEAD/docs/screenshots/venue.png" alt="Trang sân"></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/hoangthitramy/sportbook/HEAD/docs/screenshots/booking.png" alt="Đặt sân"></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/hoangthitramy/sportbook/HEAD/docs/screenshots/owner.png" alt="Trang chủ sân"></td>
  </tr>
  <tr>
    <td align="center"><sub>Chọn sân và khung giờ</sub></td>
    <td align="center"><sub>Đặt sân, đặt cọc</sub></td>
    <td align="center"><sub>Quản lý dành cho chủ sân</sub></td>
  </tr>
</table>

`Laravel 13` `MySQL` `Sanctum` `Node.js` `Socket.IO` `VNPay` `Docker` `GitHub Actions`

- REST API cho hai nhóm người dùng: người chơi đặt sân và chủ sân quản lý
- Lịch sân đồng bộ theo thời gian thực bằng Socket.IO khi có lượt đặt hoặc hủy
- Đặt cọc qua VNPay, xử lý IPN, giữ chỗ có thời hạn và quản lý vòng đời đơn đặt
- Chống trùng lịch bằng transaction và khóa dòng, áp dụng cho cả đơn online và đơn tại quầy

<br>

### TDT Hub

**Website cộng đồng học sinh THPT Tống Duy Tân** &nbsp;·&nbsp; dự án cá nhân, đang vận hành với người dùng thật

[Website](https://truongthpttongduytan.page.gd) &nbsp;·&nbsp; [Mã nguồn](https://github.com/hoangthitramy/tdt-hub)

<img src="assets/tdt-hub.png" alt="TDT Hub" width="100%">

`PHP 8 (không framework)` `MySQL / PDO` `JavaScript` `PWA`

- Bảng tin, hỏi đáp, kho tài liệu ôn thi, câu lạc bộ, danh bạ cựu học sinh và trang quản trị
- Tự xây dựng router, SMTP client có hàng đợi email, cơ chế nâng cấp cơ sở dữ liệu theo phiên bản
- Cài được lên điện thoại, dùng được khi mất mạng (PWA), giao diện sáng / tối
- Bảo mật: bcrypt, chống CSRF, giới hạn đăng nhập, kiểm soát tệp tải lên, header CSP / HSTS

<br>

<p align="center"><sub>Các bản dùng thử chạy trên gói miễn phí, lần mở đầu tiên có thể mất khoảng một phút để khởi động.</sub></p>
