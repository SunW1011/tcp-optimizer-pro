[English](README.md)

# Sun Network Manager

Sun Network Manager tinh chỉnh TCP trên thiết bị Android đã root. Ứng dụng đồng hành hiển thị các thiết lập đọc từ kernel. Khi bạn tạm dừng, tắt hoặc gỡ module, module sẽ khôi phục những thiết lập đã thay đổi. Nếu Android hoặc công cụ khác đã đổi một thiết lập trong thời gian đó, module có thể giữ giá trị hiện tại và báo xung đột.

## Bạn có thể làm gì?

- Chọn Tự động, Chơi game, Tải nhanh, Video hoặc Tiết kiệm. Chế độ Tải nhanh dùng hàng đợi gửi TCP lớn hơn khi truyền tệp lớn.
- Chọn thuật toán TCP, hàng đợi gói tin và cửa sổ khởi tạo TCP cho Wi-Fi và mạng di động. Bạn có thể lưu thiết lập riêng cho từng mạng Wi-Fi.
- Giảm mức tinh chỉnh khi máy nóng, pin yếu hoặc sóng yếu. Nếu bật tùy chọn Tự động chạy nền, tính năng này hoạt động khi màn hình bật.
- Đo độ trễ khi mạng rảnh và khi chịu tải. Phép so sánh máy chủ DNS đo thời gian kết nối TCP trên cổng 853, không tính bước bắt tay TLS hay truy vấn DNS. Xuất hoặc khôi phục bản sao lưu cấu hình.

## Yêu cầu

- Dùng ứng dụng đồng hành trong tài khoản chủ sở hữu Android (người dùng 0). Không hỗ trợ tài khoản phụ hay hồ sơ công việc.
- Thiết bị ARM64 đã root, chạy Android 8.0 trở lên.
- KernelSU hoặc Magisk. Các tùy chọn TCP và hàng đợi phụ thuộc vào nhân hệ điều hành của máy.

## Cài đặt

1. Tải tệp ZIP của module và đối chiếu mã SHA-256 với tệp `SHA256SUMS` trong cùng bản phát hành.
2. Cài tệp ZIP bằng KernelSU hoặc Magisk rồi khởi động lại. Module sẽ thử cài ứng dụng đồng hành sau khi máy khởi động.
3. Dùng nút **Action** của module để thử cài lại và mở ứng dụng đồng hành.

[Tải bản phát hành mới nhất](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Giới hạn mạng và hoạt động khi máy rảnh

- **VPN và Wi-Fi kép.** Khi VPN hoạt động, module hoãn thay đổi cửa sổ khởi tạo TCP (CWND/RWND). Khi cả hai kết nối Wi-Fi đều có tuyến mạng, module hoãn các thay đổi này trên Wi-Fi. Module có thể tiếp tục tinh chỉnh khi kết nối ổn định.
- **MQ do trình điều khiển quản lý.** Trên một số thiết bị, trình điều khiển mạng quản lý cơ chế đa hàng đợi (MQ). Module giữ nguyên cấu hình hàng đợi gốc. Các hàng đợi bạn thấy có thể khác với lựa chọn của bạn.
- **Khi máy đã ổn định và rảnh.** Khi ứng dụng đồng hành đã đóng, không có tác vụ lấy mẫu hay công việc đang chờ, daemon chỉ đợi sự kiện và không thăm dò định kỳ (0 Hz). Thay đổi mạng có thể đánh thức daemon. Chế độ Tự động chạy nền có thể lấy mẫu khi màn hình bật.

## Nhật ký và chẩn đoán

Vào **Công cụ → Nhật ký** để xem các lần đổi chế độ, hoạt động bảo vệ và kết quả áp dụng thiết lập gần đây. Mục **Chẩn đoán** cho biết cấu hình hiện tại và các thiết lập trong nhân hệ điều hành. Bật nhật ký gỡ lỗi khi cần xem chi tiết hoạt động của daemon.

Trong shell có quyền root trên thiết bị, đối chiếu kết quả của `cat /dev/.tcp_optimizer/status.json` và `tc qdisc show` trên giao diện mạng đang dùng. Giao diện điều khiển Qualcomm IPA như `rmnet_ipa0` nằm ngoài phạm vi quản lý.

Khi báo lỗi, hãy gửi phiên bản module, mẫu máy, phiên bản Android và nhân hệ điều hành, kèm báo cáo chẩn đoán đã xuất. [Báo lỗi trên GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues)
