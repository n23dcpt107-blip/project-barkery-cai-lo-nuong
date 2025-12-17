# 🍰 CỔNG TRUYỀN THÔNG SỐ CHUỖI BAKERY – WEBSITE CÁI LÒ NƯỚNG

## 📌 Giới thiệu
Dự án **Cổng truyền thông số chuỗi Bakery – Website CÁI LÒ NƯỚNG** là một website thương mại điện tử kết hợp truyền thông thương hiệu dành cho cửa hàng bánh ngọt.  
Website đóng vai trò là **trung tâm thông tin số**, giúp khách hàng:
- Tra cứu menu bánh theo danh mục
- Cập nhật tin tức, sự kiện, sản phẩm theo mùa
- Đặt hàng trực tuyến nhanh chóng (không cần đăng ký)
- Theo dõi trạng thái đơn hàng

Dự án được thực hiện trong khuôn khổ môn học **Nhập môn Công nghệ Phần mềm** – Học viện Công nghệ Bưu chính Viễn thông.

---

## 🎯 Mục tiêu dự án
- Xây dựng website bakery có giao diện hiện đại, thân thiện người dùng
- Mô phỏng nghiệp vụ kinh doanh bánh ngọt thực tế
- Áp dụng mô hình phát triển phần mềm **Waterfall**
- Thực hành kiến trúc **Client – Server** với **MERN Stack**
- Tách biệt rõ **Frontend – Backend – Database**

---

## 🧩 Chức năng chính

### 👤 Khách hàng (Client)
- Xem danh sách & chi tiết sản phẩm
- Lọc bánh theo danh mục
- Thêm / xoá sản phẩm trong giỏ hàng
- Đặt hàng & xác nhận đơn
- Nhận hoá đơn qua email
- Xem tin tức, sản phẩm mới, chương trình khuyến mãi
- Xem danh sách sản phẩm yêu thích

### 🔐 Quản trị viên (Admin)
- Đăng nhập hệ thống quản trị
- Quản lý sản phẩm & danh mục
- Quản lý đơn hàng & trạng thái đơn
- Quản lý tin tức, sản phẩm mới
- Thống kê & báo cáo doanh thu

---

## 🏗️ Kiến trúc hệ thống
Client (ReactJS - SPA)
|
| REST API (Axios)
|
Backend (Node.js / Express)
|
|
Database (MongoDB)

---

## 🛠️ Công nghệ sử dụng

### Frontend
- ReactJS (Single Page Application)
- react-router-dom
- Axios
- Ant Design
- styled-components
- Swiper

### Backend
- Node.js
- ExpressJS
- RESTful API
- JWT Authentication
- bcryptjs

### Database
- MongoDB
- Mongoose

### Công cụ phát triển
- Visual Studio Code
- MongoDB Compass
- Nodemon
- Git & GitHub

---

## 🔑 Các API tiêu biểu

| API | Method | Mô tả |
|----|--------|------|
| `/products` | GET | Lấy danh sách sản phẩm |
| `/wishlist` | GET | Lấy danh sách sản phẩm yêu thích |
| `/cart` | GET | Lấy danh sách sản phẩm trong giỏ |
| `/admin/login` | POST | Đăng nhập quản trị viên |

---

## 🚀 Cài đặt & Chạy dự án

### 1️⃣ Clone repository
```bash
git clone https://github.com/your-username/bakery-portal.git
2️⃣ Cài đặt Backend
cd backend
npm install
npm run dev

3️⃣ Cài đặt Frontend
cd frontend
npm install
npm start

4️⃣ Cấu hình biến môi trường

Tạo file .env trong thư mục backend:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

📊 Mô hình phát triển

Mô hình áp dụng: Waterfall

Các giai đoạn:

Phân tích yêu cầu

Thiết kế hệ thống

Hiện thực

Kiểm thử

Triển khai & bảo trì

⚠️ Hạn chế & Hướng phát triển
Hạn chế

Chưa tích hợp thanh toán online

Chưa có đăng nhập khách hàng

Chưa tối ưu SEO và hiệu năng nâng cao

Hướng phát triển

Tích hợp thanh toán VNPAY / MoMo

Đăng nhập khách hàng & lưu lịch sử mua hàng

Chatbot tư vấn bánh bằng AI

Thanh toán QR Code

👥 Nhóm thực hiện – Nhóm 14

Nguyễn Đỗ Tú Mai – N23DCPT091 (Trưởng nhóm)

Trần Nguyễn Phương Thùy – N23DCPT107

Nguyễn Thị Ngọc Hân – N23DCPT077

👨‍🏫 Giảng viên hướng dẫn: Châu Văn Vân
🏫 Học viện Công nghệ Bưu chính Viễn thông
📅 Tháng 12 / 2025
