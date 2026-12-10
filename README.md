<h1 align="center">Xin chào, mình là Hoàng Thị Trà My 👋</h1>

<p align="center">
  <b>Web Developer · Backend (PHP / Laravel) · Full-stack</b><br>
  Thích xây sản phẩm chạy được thật, có người dùng thật.
</p>

---

### 🙋‍♀️ Về mình

- Tập trung vào **backend với PHP / Laravel**, thiết kế **REST API** và **cơ sở dữ liệu MySQL**
- Làm được cả phần giao diện: **Blade, Alpine.js, JavaScript thuần**, responsive và dark mode
- Quen với việc đưa sản phẩm lên chạy thật: **Docker**, **CI với GitHub Actions**, deploy lên hosting/cloud
- Chú trọng tính đúng đắn và bảo mật: transaction, khóa dòng chống đặt trùng, CSRF, rate limit, bcrypt

### 🛠️ Công nghệ

<p>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO">
  <img src="https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=black" alt="Alpine.js">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

### 🚀 Dự án nổi bật

#### 🏸 [SportBook](https://github.com/hoangthitramy/sportbook) — Hệ thống đặt sân thể thao online
> **Laravel 13 · MySQL · Sanctum · Node.js · Socket.IO · VNPay · Docker · GitHub Actions**
> 🔗 Demo: [sportbook-s9m2.onrender.com](https://sportbook-s9m2.onrender.com) · [Tài liệu API](https://sportbook-s9m2.onrender.com/docs/api)

- Lịch sân **cập nhật thời gian thực** qua Socket.IO khi có người đặt hoặc hủy
- Giữ chỗ 10 phút, **đặt cọc qua VNPay**, xử lý IPN; vòng đời đơn rõ ràng (giữ chỗ → xác nhận → hoàn thành / hủy / không đến)
- **Chống đặt trùng giờ** bằng transaction và `lockForUpdate`, kể cả khi chủ sân đặt hộ tại quầy
- Dashboard chủ sân: doanh thu, tỷ lệ lấp đầy, bảng giá theo khung giờ vàng / cuối tuần
- Email xác nhận qua queue, CI tự động chạy test với GitHub Actions, đóng gói bằng Docker

#### 🏫 [TDT Hub](https://github.com/hoangthitramy/tdt-hub) — Mạng cộng đồng cho học sinh THPT Tống Duy Tân
> **PHP 8 thuần (không framework) · MySQL/PDO · JavaScript · PWA**
> 🔗 Website: [truongthpttongduytan.page.gd](https://truongthpttongduytan.page.gd) — đang chạy thử với người dùng thật

- Bảng tin, hỏi đáp, kho tài liệu ôn thi, câu lạc bộ, danh bạ cựu học sinh, confession ẩn danh có kiểm duyệt
- Tự viết **router**, **SMTP client và hàng đợi email**, cơ chế **nâng cấp database theo phiên bản**
- **PWA**: cài lên màn hình điện thoại, chạy ngoại tuyến, giao diện sáng / tối
- Bảo mật: bcrypt, token phiên dạng hash, CSRF, rate limit, re-encode ảnh upload, header CSP / HSTS
- Trang quản trị: duyệt nội dung, xử lý báo cáo, nhật ký thao tác

### 📊 Thống kê GitHub

<p>
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=hoangthitramy&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats">
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hoangthitramy&layout=compact&hide_border=true" alt="Top languages">
</p>

### 📫 Liên hệ

- GitHub: [@hoangthitramy](https://github.com/hoangthitramy)
- Demo sản phẩm: [SportBook](https://sportbook-s9m2.onrender.com) · [TDT Hub](https://truongthpttongduytan.page.gd)
