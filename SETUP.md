# Cài đặt bản MVP
1. Tạo Google Cloud project, bật Drive API, tạo OAuth client và lấy refresh token của tài khoản sở hữu thư mục Drive (scope drive). OAuth app ở trạng thái Testing có thể hết hạn refresh token sau 7 ngày.
2. Tạo thư mục Drive riêng và lấy folder ID.
3. npm install
4. npx wrangler login
5. Dùng npx wrangler secret put TÊN cho từng biến ADMIN_PASSWORD (ASCII, mạnh), GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_REFRESH_TOKEN, GOOGLE_FOLDER_ID.
6. npm run deploy. Đăng nhập bằng admin và mật khẩu đã đặt.
Bản MVP dùng HTTP Basic Auth qua HTTPS, liệt kê, tìm kiếm, tải lên và tải xuống file trong một thư mục. Upload multipart có giới hạn request và RAM Workers; chưa hỗ trợ file lớn/resumable, D1, phân loại, phiên bản hay OAuth UI. Chưa kiểm thử triển khai thực tế.
