# Local Passport Website Authentication

Dự án website xác thực người dùng sử dụng Passport.js với Local Strategy, EJS template engine và MongoDB.

## Giao diện Demo

### 1. Giao diện đăng ký
![Giao diện form đăng ký người dùng](image.png)

**Mô tả**: Form đăng ký với username và password

### 2. Dữ liệu user trong MongoDB
![MongoDB Compass hiển thị user đã đăng ký](image-1.png)

**Mô tả**: User được lưu vào MongoDB với password đã hash

### 3. Giao diện đăng nhập
![Giao diện form đăng nhập](image-2.png)

**Mô tả**: Form đăng nhập đơn giản với username và password

### 4. Trang profile sau đăng nhập
![Trang profile với thông tin user và nút logout](image-3.png)

**Mô tả**: Trang hiển thị thông tin user đã đăng nhập và có nút logout

## Công nghệ sử dụng

- **Node.js**: Runtime JavaScript
- **Express.js**: Web framework
- **Passport.js**: Authentication middleware
- **EJS**: Template engine
- **MongoDB**: Database với Mongoose
- **express-session**: Session management

## Cấu trúc Project thực tế

```
local_passport_website/
├── app.js                 # File chính
├── package.json           # Dependencies
├── config/
│   └── passport.js       # Cấu hình Passport
├── models/
│   └── User.js          # User model
├── routes/
│   └── auth.js          # Authentication routes
└── views/
    ├── register.ejs     # Form đăng ký
    ├── login.ejs        # Form đăng nhập
    └── profile.ejs      # Trang profile
```

## Cách chạy

```bash
npm install
node app.js
```

Truy cập: http://localhost:3000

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