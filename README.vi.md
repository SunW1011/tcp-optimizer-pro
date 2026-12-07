[English](readme.md)

# TCP Optimizer Pro

Điều phối thuật toán TCP, Qdisc, CWND/RWND và hàng đợi gửi theo nhiệt độ có xác nhận readback trực tiếp từ kernel cho thiết bị Android ARM64 đã root (`API 26–37`).

## Kiến trúc

- **Daemon (`tcp_daemon`):** Viết bằng C11 theo sự kiện, ngủ 0 Hz khi rảnh, chụp trạng thái gốc của ROM mỗi lần khởi động và tự hoàn nguyên khi tạm dừng, tắt hoặc gỡ bỏ.
- **Companion (`vn.sunw.tcpoptimizer`):** Jetpack Compose (không WebView, không quyền `INTERNET` hay bộ nhớ diện rộng), kết nối qua Unix socket nội bộ và JNI căn chỉnh 16 KiB, xác thực theo UID, ánh xạ tiến trình và chứng chỉ ký APK đã ghim.
- **Đọc trực tiếp từ kernel:** Tên định danh kernel chữ thường nguyên bản (`bbr3`, `fq`, `fq_codel`, `cake`) xếp hạng ưu tiên, phân biệt Driver MQ / Explicit MQ, báo cáo tương thích 8 lớp, đo Ping/Bufferbloat/DoT native và sao lưu JSON qua SAF.

## Cài đặt & Nâng cấp

1. Đối chiếu `TCP-Optimizer-Pro-<tag>-KSU.zip` với `SHA256SUMS` của cùng bản phát hành.
2. Flash trong KernelSU hoặc trình quản lý root tương thích rồi khởi động lại (tự cài APK Companion đã ký; nút **Action** dùng để mở hoặc cài lại).
3. Giữ cùng khóa ký khi flash đè; gỡ APK Companion cũ trước nếu đổi sang bản build khác khóa ký.

## Cơ chế bảo vệ

- `Auto` nền chỉ lấy mẫu khi màn hình tương tác và dừng hẳn khi tắt màn hình hoặc vào AOD.
- Dual Wi-Fi hoàn nguyên CWND/RWND trên Wi-Fi và trả lease tiết kiệm điện; VPN, tín hiệu yếu, ngưỡng nhiệt pin và việc ROM ghi đè TSQ tạm hoãn độc lập từng tham số liên quan.
- Trên Driver MQ, khởi tạo lúc boot đặt `default_qdisc` cho các lá tạo mới mà không thay thế cây gốc của driver.

Khi báo lỗi tại [GitHub Issues](https://github.com/SunW1011/tcp-optimizer-pro/issues), đính kèm phiên bản module, phiên bản Android, mẫu máy, kernel và báo cáo chẩn đoán xuất từ ứng dụng.
