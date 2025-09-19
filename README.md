# Demo Chữ Ký Số Sử Dụng RSA

## Giới thiệu

Ứng dụng Demo-DigitalSignature-RSA là một dự án minh họa quá trình tạo và xác thực chữ ký số sử dụng thuật toán mã hóa RSA. Dự án được phát triển bằng ngôn ngữ C# nhằm mục đích giáo dục và thực hành về bảo mật thông tin và các nguyên tắc mật mã học.

## Tính năng chính

- **Tạo cặp khóa RSA**: Tạo cặp khóa công khai (public key) và khóa riêng tư (private key) cho thuật toán RSA
- **Ký số tài liệu**: Sử dụng khóa riêng tư để tạo chữ ký số cho văn bản hoặc tệp tin
- **Xác thực chữ ký**: Sử dụng khóa công khai để xác minh tính toàn vẹn và nguồn gốc của tài liệu đã ký
- **Lưu trữ và quản lý khóa**: Cho phép lưu trữ và tải các cặp khóa từ tệp tin
- **Giao diện người dùng thân thiện**: Cung cấp giao diện trực quan dễ sử dụng
- **Hỗ trợ nhiều định dạng tệp tin**: Có thể ký và xác thực nhiều loại tài liệu khác nhau

## Cài đặt và thiết lập

### Yêu cầu hệ thống

- .NET Framework 4.7 trở lên
- Windows 7/8/10/11
- Visual Studio 2019 trở lên (để phát triển)

### Cách cài đặt

1. Clone repository về máy:
```
git clone https://github.com/TienPMT/Demo-DigitalSignature-RSA.git
```

2. Mở solution trong Visual Studio:
```
Demo-DigitalSignature-RSA.sln
```

3. Build project và chạy ứng dụng

## Hướng dẫn sử dụng

### Tạo cặp khóa RSA

1. Khởi động ứng dụng và chọn tab "Tạo khóa"
2. Chọn độ dài khóa (khuyến nghị 2048 bits trở lên)
3. Nhấn "Tạo cặp khóa mới"
4. Lưu khóa công khai và khóa riêng tư vào các tệp tin an toàn

### Ký số tài liệu

1. Chọn tab "Ký tài liệu"
2. Tải lên tệp tin cần ký hoặc nhập văn bản trực tiếp
3. Tải lên hoặc nhập khóa riêng tư
4. Nhấn "Ký" để tạo chữ ký số
5. Lưu tài liệu đã ký và chữ ký

### Xác thực chữ ký

1. Chọn tab "Xác thực chữ ký"
2. Tải lên tài liệu c
