# SimMatch Rust

**Công cụ hỗ trợ theo dõi trận đấu bóng đá trên Windows, phát triển bằng Rust.**

Dự án cung cấp giao diện tiếng Việt, nhận diện thông tin hiển thị trên màn hình bằng OCR và thống kê kết quả trận đấu. Đây là dự án độc lập, không phải sản phẩm chính thức của EA, Garena hoặc FFZik.

## Tải xuống

Ưu tiên tải bản chính thức trong tab **Releases** của repository. Chọn phiên bản đúng với kiến trúc Windows của bạn.

| Phiên bản | Môi trường | Link dự phòng OneDrive |
| :--- | :--- | :--- |
| Windows ARM64 (AArch64) | Windows 11 ARM, ví dụ Parallels trên Mac Apple Silicon | [Tải ARM64](https://1drv.ms/u/c/053633849392a133/IQAXHcxkQ3KqQLXaGtYJWF8QAQb5bxugfmbvbKoymNx45lw?e=C0YTu7) |
| Windows 64 Bit (x64) | Windows 64-bit trên CPU Intel/AMD | [Tải x64](https://1drv.ms/u/c/053633849392a133/IQCSngJ9TC2DSKQ-ZHvzMaKQAbPkGZqSDDmK8Oy2b-pBqls?e=KwkdiT) |
| Windows 32 Bit (x86) | Windows 64-bit trên CPU Intel/AMD | [Tải x32](https://1drv.ms/u/c/053633849392a133/IQApkLvjdMFkTZFgSYgXLm6PAZeCQLn9TivWtCLA68WOkPs?e=9mg3gx) |

Mac chạy macOS không thể mở trực tiếp file Windows EXE. Nếu dùng Parallels trên Apple Silicon, hãy chọn bản ARM64 bên trong Windows. Không có bản Windows x86 32-bit trong đợt phát hành này.

Kiểm tra kiến trúc Windows bằng PowerShell:

```powershell
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
```

`Arm64` → chọn ARM64; `64 Bit` → chọn x64; `32 Bit` → chọn x32

## Tính năng

- Giao diện tiếng Việt, cấu hình theo phiên làm việc.
- Chụp cửa sổ ứng dụng và đọc thông tin hiển thị bằng Windows OCR.
- Đọc tỉ số, thống kê thắng/hòa/thua, chuỗi kết quả và hạng hiện tại.
- Tùy chọn thiết lập luật chiến thuật và thao tác tự động **chỉ trong môi trường được phép**.
- Dry-run để kiểm tra nhận diện mà không gửi input; nhật ký và ảnh OCR phục vụ chẩn đoán.

Xem ghi chú của từng bản phát hành để biết các tính năng, giới hạn và môi trường đã được kiểm thử.

## Hướng dẫn sử dụng

1. Kiểm tra đúng kiến trúc, tải file EXE từ Releases.
2. So sánh SHA-256 với tệp `SHA256SUMS.txt` trong cùng bản phát hành trước khi chạy. Kiểm tra chữ ký số nếu có và quét file bằng phần mềm bảo mật.
3. Mở EXE trên Windows. Với Windows OCR, kiểm tra gói nhận dạng ngôn ngữ English (United States) trong Settings nếu chương trình báo thiếu OCR.
4. Dùng Dry-run hoặc Thử OCR để kiểm tra kết quả trên ảnh/màn hình của môi trường được phép. Giữ cửa sổ mục tiêu ở chế độ hiển thị bình thường, không thu nhỏ hoặc che khuất.
5. Khi kiểm thử xong, tạm dừng chương trình. Không dùng tính năng tự động hóa nơi điều khoản không cho phép.

Nếu Windows hoặc phần mềm bảo mật cảnh báo, không tắt SmartScreen, Defender hay anti-cheat để chạy ứng dụng. Kiểm tra nguồn tải và thông tin bản phát hành trước.

## Kiểm tra SHA-256

Mở PowerShell tại thư mục chứa file đã tải, thay tên file cho phù hợp:

```powershell
Get-FileHash -LiteralPath ".\SimMatch-Rust-windows-arm64.exe" -Algorithm SHA256
```

Đối chiếu chuỗi Hash với dòng tương ứng trong `SHA256SUMS.txt` của release. Hash khớp xác nhận nội dung file khớp với bản công bố, không tự chứng minh file an toàn.

## Báo lỗi

Mở tab **Issues** → New issue. Cung cấp:

- Phiên bản Release và kiến trúc ARM64/x64.
- Phiên bản Windows, Parallels nếu có.
- Các bước tái hiện, kết quả mong đợi và kết quả thực tế.
- Đoạn log liên quan và ảnh đã che thông tin tài khoản.

Theo cấu hình mặc định của dòng phiên bản trước, log và ảnh debug nằm trong:

```text
%LOCALAPPDATA%\FFZikRust\
```

Xem [PRIVACY.md](PRIVACY.md) trước khi gửi ảnh và nhật ký. Không đăng mật khẩu, token, mã xác thực hoặc dữ liệu cá nhân trong Issue.

## Ủng hộ dự án

Bản tải được cung cấp miễn phí. Nếu dự án hữu ích, bạn có thể ủng hộ bằng cách Star repository, gửi báo lỗi có chất lượng hoặc chia sẻ góp ý để cải thiện dự án.

<!-- Khi có kênh nhận ủng hộ đã xác minh, thêm link thật tại đây. Không cần thanh toán để tải bản miễn phí. -->

## Phạm vi sử dụng & lưu ý

Dự án có tính năng tương tác với cửa sổ ứng dụng. Người dùng cần kiểm tra điều khoản của nền tảng/game trước khi sử dụng; việc tự động hóa ở môi trường không được phép có thể dẫn đến hạn chế hoặc khóa tài khoản. Không cam kết tương thích với anti-cheat, không cung cấp cách vượt cơ chế bảo vệ.

Tên, nhãn hiệu và tài sản của bên thứ ba thuộc về các chủ sở hữu tương ứng. Không có sự bảo trợ hay liên kết chính thức với nhà phát hành game.

Repository này dành cho tài liệu, phản hồi và bản phân phối nhị phân; không phải repository mã nguồn mở. Quyền sử dụng và phân phối phần thuộc dự án theo điều khoản đính kèm từng release. Các thành phần bên thứ ba giữ giấy phép riêng.
