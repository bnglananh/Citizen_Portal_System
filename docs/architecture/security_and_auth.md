# 🔒 BẢO MẬT & PHÂN QUYỀN (SECURITY & AUTHORIZATION)

## 1. Cơ chế xác thực & Mật khẩu
- **Mật khẩu**: Băm bảo mật bằng BCrypt (`PasswordEncoder`).
- **JWT (JSON Web Token)**: Access Token có thời hạn (`application.security.jwt.expiration-ms`, mặc định 24h), chứa claims `roles` và `sub` (username).
- **Xử lý lỗi xác thực chuẩn hóa (401 vs 403)**:
  - `SecurityConfig` cấu hình tường minh `authenticationEntryPoint` trả về **HTTP 401 Unauthorized** (JSON `ApiResponse`) khi request chưa đăng nhập hoặc JWT hết hạn/không hợp lệ, và `accessDeniedHandler` trả về **HTTP 403 Forbidden** khi không đủ quyền.
  - Phía Frontend (`TokenService` & `AuthService`) tự động kiểm tra hạn `exp` của JWT khi khởi động app và trước khi gửi request; tự dọn session nếu token hết hạn để tránh gọi API ngầm bằng token cũ.

---

## 2. Phân quyền đa tầng & Chống IDOR (Insecure Direct Object References)
- **Role-based Authorization**: Sử dụng `@PreAuthorize("hasRole('STAFF')")`, `@PreAuthorize("hasAnyRole('STAFF', 'ADMIN')")`, `@PreAuthorize("hasRole('ADMIN')")` và `isAuthenticated()`.
- **Ownership Verification (Chống IDOR)**: 
  - Tại tầng Service, luôn kiểm tra quyền sở hữu đối với tài nguyên:
    - `ApplicationService`: xác thực `application.getCitizen().getId().equals(currentUserId)` cho mọi thao tác nộp/upload/xóa/bổ sung và xem chi tiết.
    - `ChatbotService`: xác thực quyền sở hữu phiên hội thoại (`conversation.getUser().getId().equals(currentUser.getId())`) khi xem hoặc xóa lịch sử chat.
    - `SupportService`: chỉ cho phép công dân chủ phiên hoặc cán bộ (`ROLE_STAFF`) được gán độc quyền truy cập; chặn hoàn toàn `ROLE_ADMIN`.

---

## 3. Quy chuẩn Upload & Download File an toàn
- **Xác thực định dạng**: Kiểm tra danh sách extension được phép (`pdf`, `jpg`, `jpeg`, `png`, `doc`, `docx`).
- **Giới hạn dung lượng**: Cấu hình giới hạn kích thước tối đa cho mỗi file upload (tối đa 15MB ở `GlobalExceptionHandler`).
- **Tên file, Đường dẫn & Chống Path Traversal**: Backend tự động sinh tên file ngẫu nhiên / UUID (`applications/{applicationId}/{uuid}_{filename}` hoặc `support/{uuid}_{filename}`), không dùng đường dẫn gốc từ client. `FileStorageService` luôn chuẩn hóa đường dẫn (`normalize()`) và kiểm tra `startsWith(fileStorageLocation)` khi lưu, tải và xóa tệp để chặn tuyệt đối tấn công Path Traversal (`../`).

---

## 4. Quản lý Bí mật (Secrets) & CORS
- **Secrets**: `GEMINI_API_KEY`, `DB_PASSWORD`, `JWT_SECRET` bắt buộc đặt trong biến môi trường hoặc file cấu hình `application-local.yml` (đã được thêm vào `.gitignore`).
- **Log an toàn**: Không log password, token, API key ra console hay file log.
- **CORS**: Chỉ cho phép các origin cụ thể của Frontend (ví dụ `http://localhost:4200`), không dùng wildcard `*` khi có `allowCredentials(true)`.
