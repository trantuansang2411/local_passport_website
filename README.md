# Local Passport Website Authentication

Dự án này minh họa việc triển khai website xác thực người dùng hoàn chỉnh sử dụng Passport.js với Local Strategy, bao gồm giao diện web đăng ký, đăng nhập và quản lý session.

## Mô tả dự án

Local Passport Website là một ứng dụng web đầy đủ với giao diện người dùng, sử dụng Passport.js Local Strategy để xác thực, EJS template engine để render giao diện, và MongoDB để lưu trữ dữ liệu người dùng.

## Giao diện và Tính năng

### 1. Giao diện đăng ký
![Giao diện form đăng ký người dùng](image.png)

**Mô tả**: 
- **Trang**: `/register`
- **Form fields**: Username, Password, Confirm Password
- **Validation**: Client-side và server-side validation
- **Design**: Responsive form với Bootstrap/CSS styling
- **Chức năng**: Cho phép người dùng tạo tài khoản mới

### 2. Dữ liệu user được lưu vào MongoDB
![MongoDB Compass hiển thị user đã đăng ký](image-1.png)

**Mô tả**: 
- **Database**: MongoDB collection `users`
- **User data**: Username và password đã được hash
- **Security**: Password được mã hóa bằng bcrypt
- **Validation**: Đảm bảo username unique
- **Chức năng**: Lưu trữ an toàn thông tin người dùng

### 3. Giao diện đăng nhập
![Giao diện form đăng nhập](image-2.png)

**Mô tả**:
- **Trang**: `/login`
- **Form fields**: Username, Password
- **Features**: Remember me option, forgot password link
- **Design**: Clean và user-friendly interface
- **Chức năng**: Xác thực người dùng với Passport.js

### 4. Dashboard sau khi đăng nhập thành công
![Giao diện dashboard với thông tin user và nút logout](image-3.png)

**Mô tả**:
- **Trang**: `/dashboard` hoặc `/profile`
- **Content**: Thông báo chào mừng với tên user
- **Features**: 
  - Hiển thị thông tin người dùng đã đăng nhập
  - Nút Logout để đăng xuất
  - Protected route (chỉ user đã đăng nhập mới truy cập được)
- **Session**: Duy trì trạng thái đăng nhập qua session cookie

## Cấu trúc Routes

### Authentication Routes
```javascript
// GET /register - Hiển thị form đăng ký
// POST /register - Xử lý đăng ký user mới

// GET /login - Hiển thị form đăng nhập  
// POST /login - Xử lý đăng nhập

// GET/POST /logout - Đăng xuất và hủy session
```

### Protected Routes
```javascript
// GET / hoặc /dashboard - Trang chính sau đăng nhập
// GET /profile - Trang thông tin cá nhân
// Tất cả routes này yêu cầu authentication
```

## Công nghệ sử dụng

- **Node.js**: Runtime JavaScript
- **Express.js**: Web framework
- **Passport.js**: Authentication middleware
- **passport-local**: Local authentication strategy
- **EJS**: Template engine cho giao diện
- **MongoDB**: NoSQL database
- **Mongoose**: MongoDB object modeling
- **bcrypt**: Hash password
- **express-session**: Session management
- **connect-mongo**: Lưu session trong MongoDB
- **Bootstrap/CSS**: Frontend styling

## Cài đặt và Chạy

```bash
# Clone project
git clone https://github.com/trantuansang2411/local_passport_website.git
cd local_passport_website

# Cài đặt dependencies
npm install

# Cấu hình MongoDB connection (trong config hoặc .env)
MONGODB_URI=mongodb://localhost:27017/passport_local_website

# Chạy ứng dụng
npm start
# hoặc
node app.js

# Truy cập website
http://localhost:3000
```

## Cấu trúc Project

```
local_passport_website/
├── app.js                 # File chính của ứng dụng
├── package.json           # Dependencies và scripts
├── README.md             # Tài liệu dự án
├── config/
│   └── passport.js       # Cấu hình Passport strategies
├── models/
│   └── User.js          # Mongoose User model
├── routes/
│   ├── auth.js          # Authentication routes
│   └── index.js         # Main routes
├── views/
│   ├── layout.ejs       # Layout template
│   ├── register.ejs     # Form đăng ký
│   ├── login.ejs        # Form đăng nhập
│   ├── dashboard.ejs    # Trang sau đăng nhập
│   └── error.ejs        # Trang lỗi
├── public/
│   ├── css/            # CSS stylesheets
│   ├── js/             # Client-side JavaScript
│   └── images/         # Images và assets
└── middleware/
    └── auth.js         # Authentication middleware
```

## Luồng hoạt động Website

### Đăng ký User:
1. User truy cập `/register`
2. Điền form đăng ký (username, password)
3. Server validate dữ liệu
4. Hash password với bcrypt
5. Lưu user vào MongoDB
6. Redirect đến trang đăng nhập

### Đăng nhập:
1. User truy cập `/login`
2. Điền thông tin đăng nhập
3. Passport.js xác thực với Local Strategy
4. Tạo session và set cookie
5. Redirect đến dashboard/home page

### Truy cập Protected Routes:
1. Middleware kiểm tra authentication
2. Nếu chưa đăng nhập → redirect `/login`
3. Nếu đã đăng nhập → cho phép truy cập

### Đăng xuất:
1. User click nút Logout
2. Server hủy session
3. Xóa authentication cookie
4. Redirect về trang chủ hoặc login

## Features Bảo mật

- ✅ Password hashing với bcrypt
- ✅ Session-based authentication
- ✅ CSRF protection
- ✅ Input validation và sanitization
- ✅ Secure session cookies (httpOnly, secure)
- ✅ Protected routes middleware
- ✅ Prevention of common attacks (XSS, injection)

## Middleware Authentication

```javascript
// Middleware kiểm tra đã đăng nhập
function ensureAuthenticated(req, res, next) {
    if (req.isAuthenticated()) {
        return next();
    }
    res.redirect('/login');
}

// Middleware kiểm tra chưa đăng nhập
function ensureGuest(req, res, next) {
    if (req.isAuthenticated()) {
        return res.redirect('/dashboard');
    }
    next();
}
```

## Testing

1. **Test đăng ký**:
   - Truy cập `http://localhost:3000/register`
   - Điền form và submit
   - Kiểm tra user trong MongoDB

2. **Test đăng nhập**:
   - Truy cập `http://localhost:3000/login`
   - Đăng nhập với tài khoản đã tạo
   - Verify được redirect đến dashboard

3. **Test protected routes**:
   - Thử truy cập `/dashboard` khi chưa đăng nhập
   - Verify bị redirect về `/login`

4. **Test logout**:
   - Click nút logout trong dashboard
   - Verify được đăng xuất và redirect

## Mở rộng

- Thêm tính năng "Remember Me"
- Forgot Password với email verification
- Social authentication (Google, Facebook)
- User profile management
- Role-based authorization
- Email verification khi đăng ký