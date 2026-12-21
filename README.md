# LIFLO (GitHub Pages + Google Apps Script + Google Sheets)

Giao diện tĩnh (`index.html`) chạy trên GitHub Pages. Dữ liệu nằm trong Google Sheet của bạn, truy cập qua API Apps Script (`Code.gs`).

## 1. Backend (Apps Script)
1. Tạo Google Sheet MỚI > Tiện ích mở rộng > Apps Script. Dán toàn bộ `Code.gs` vào `Code.gs` (không cần file Index).
2. Cài đặt dự án: múi giờ `Asia/Ho_Chi_Minh`.
3. Triển khai > Tùy chọn triển khai mới > Ứng dụng web. Thực thi dưới tên: **Tôi**. Quyền truy cập: **Bất kỳ ai** (bắt buộc để GitHub Pages gọi được). Cấp quyền (Nâng cao > Đi tới).
4. Sao chép URL kết thúc bằng `/exec`. Mở URL đó trên trình duyệt, thấy `{"ok":1,"name":"LIFLO API"}` là đúng.
5. Mỗi lần sửa Code.gs: Triển khai > Quản lý triển khai > Chỉnh sửa > Phiên bản mới > Triển khai.

## 2. Frontend (GitHub Pages)
1. Tạo repo GitHub, tải `index.html` lên nhánh `main`.
2. Settings > Pages > Deploy from a branch > `main` / root. Chờ 1 đến 2 phút, mở `https://<tên>.github.io/<repo>/`.
3. Lần đầu, dán URL `/exec` vào màn hình "Kết nối máy chủ" (hoặc sửa hằng số `API_URL` ở đầu phần script cuối file).

## 3. Tùy chọn
- Nhắc khi đóng trình duyệt: chạy hàm `caiNhacViec` một lần; thêm `TELEGRAM_TOKEN` (Thuộc tính tập lệnh) và nhập chat ID trong Cài đặt, hoặc bật email.
- AI: mặc định dùng AI tích hợp chạy trong trình duyệt, KHÔNG cần khoá. Nếu muốn dùng Claude chất lượng cao, thêm `ANTHROPIC_KEY` (chỉ cho các hàm AI phía server cũ). "AI mở rộng không cần khoá" trong Cài đặt gọi một dịch vụ bên thứ ba, mặc định tắt.

## 4. Bổ sung (v4)
- **Đăng nhập Google** (tuỳ chọn): tạo OAuth Client ID (Web) trong Google Cloud Console, thêm địa chỉ GitHub Pages của bạn vào "Authorized JavaScript origins". Thêm thuộc tính tập lệnh `GOOGLE_CLIENT_ID` trong Apps Script, và dán cùng Client ID vào Cài đặt (hoặc hằng số `GOOGLE_CLIENT_ID` trong index.html). Đăng nhập Apple/Facebook cần tài khoản nhà phát triển riêng nên chưa có.
- **Lịch ngoài**: Cài đặt > Lịch ngoài. Nhập tệp .ics hoặc địa chỉ iCal bí mật (một chiều), và xuất lịch LIFLO ra .ics để nhập vào Google/Apple/Outlook.
- Sau khi cập nhật `Code.gs` nhớ tạo phiên bản triển khai mới.
