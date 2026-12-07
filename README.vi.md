[English](readme.md)

# TCP Optimizer Pro

Tối ưu thuật toán TCP, hàng đợi gói tin (Qdisc), cửa sổ khởi tạo và giới hạn gửi theo nhiệt độ cho máy Android ARM64 đã root (`API 26–37`), có đọc lại trực tiếp từ kernel để xác nhận.

## Điểm chính

- **Daemon chạy nền nhẹ:** Viết bằng C11, giữ 0 Hz khi không có thay đổi, tự lưu cấu hình gốc của ROM lúc khởi động và trả về như cũ khi tạm dừng, tắt hoặc gỡ module.
- **Ứng dụng Companion native:** Giao diện Jetpack Compose kết nối qua Unix socket nội bộ — không WebView, không xin quyền mạng hay quyền đọc toàn bộ bộ nhớ.
- **Kiểm chứng trực tiếp từ kernel:** Hiển thị đúng tên gốc của kernel (`bbr3`, `fq`, `fq_codel`, `cake`), phân biệt Driver MQ / Explicit MQ, tích hợp đo Ping, Bufferbloat, DoT và sao lưu JSON.

## Cài đặt

1. Đối chiếu `TCP-Optimizer-Pro-<tag>-KSU.zip` với `SHA256SUMS` trong cùng bản phát hành.
2. Flash trong KernelSU hoặc Magisk rồi khởi động lại — ứng dụng Companion sẽ tự cài (dùng nút **Action** để mở hoặc cài lại).
3. Giữ cùng khóa ký khi cập nhật đè; nếu đổi bản build khác khóa ký, gỡ ứng dụng Companion cũ trước.

## Lưu ý khi sử dụng

- Chế độ Tự động chạy nền chỉ lấy mẫu khi màn hình sáng và dừng hẳn khi tắt màn hình hoặc vào AOD.
- Khi có Wi-Fi kép, VPN, sóng Wi-Fi yếu, pin nóng hoặc ROM tự chỉnh TSQ, module chỉ tạm nhường đúng phần bị ảnh hưởng.
- Với giao diện Driver MQ, tùy chọn khởi tạo lúc boot sẽ đặt `default_qdisc` cho các hàng đợi tạo mới mà không phá cây gốc của driver.

Báo lỗi tại [GitHub Issues](https://github.com/SunW1011/tcp-optimizer-pro/issues) kèm phiên bản module, mẫu máy, Android/kernel và báo cáo chẩn đoán xuất từ ứng dụng.
