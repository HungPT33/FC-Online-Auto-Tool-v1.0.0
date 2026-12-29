# Dữ liệu và nhật ký chẩn đoán

Chương trình có thể xử lý ảnh của cửa sổ mục tiêu, chữ và tọa độ OCR, thiết lập, kết quả trận đấu và trạng thái hoạt động. Khi bật debug, có thể tạo ảnh và nhật ký trên máy người dùng. Các bản trước lưu tại:

- `%LOCALAPPDATA%\FFZikRust\ffzik.log`
- `%LOCALAPPDATA%\FFZikRust\last_capture.png`
- `%LOCALAPPDATA%\FFZikRust\last_ocr.txt`
- `%LOCALAPPDATA%\FFZikRust\last_ocr.json`
- `%LOCALAPPDATA%\FFZikRust\config.json`

Tùy phiên bản và tùy chọn, file có thể không được tạo hoặc bị ghi đè. Kiểm tra vị trí và cơ chế lưu của bản phát hành bạn đang sử dụng.

## Khi gửi báo lỗi

GitHub Issues là nơi có thể được xem công khai. Chỉ gửi phần log cần thiết; che tên, ID, số liệu tài khoản, thông báo, đường dẫn chứa tên người dùng và các thông tin nhạy cảm. Không gửi thông tin đăng nhập.

Bạn có thể tắt tùy chọn lưu ảnh OCR nếu không cần, và xóa log/ảnh sau khi đóng chương trình. Đừng xóa cấu hình nếu muốn giữ thiết lập.

## Dịch vụ ngoài

GitHub và OneDrive là dịch vụ bên thứ ba có chính sách riêng. Một kênh ủng hộ, nếu được thêm sau này, cũng có chính sách thanh toán và dữ liệu riêng. Không cung cấp dữ liệu thanh toán qua Issue.

Chi tiết về việc truyền dữ liệu, telemetry (nếu có) và thời gian lưu phụ thuộc bản phát hành. Người phát hành cần xác nhận các chi tiết này trước khi công bố; điều này không phải một cam kết rằng phiên bản chưa được kiểm tra không gửi dữ liệu.
