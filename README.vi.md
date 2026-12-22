[English](README.md)

# Sun Network Manager

Sun Network Manager là module tinh chỉnh TCP và hàng đợi gói tin cho thiết bị Android đã root (KernelSU và Magisk), đi kèm ứng dụng đồng hành Jetpack Compose. Daemon C11 Netlink đọc lại trạng thái thực tế từ kernel để hiển thị trên ứng dụng, khôi phục toàn bộ sysctl và qdisc đã thay đổi khi tạm dừng, tắt hoặc gỡ module, đồng thời phát hiện xung đột thay vì ghi đè chéo lên hệ thống hoặc công cụ khác.

## Tính năng

- **Chế độ hoạt động.** Chuyển đổi giữa `Tự động`, `Chơi game`, `Tốc độ cao`, `Xem video` và `Tiết kiệm pin`. Chế độ `Tốc độ cao` mở rộng hàng đợi gửi TCP cho tác vụ truyền tệp lớn; tùy chọn `Tự động` chạy nền điều chỉnh khi màn hình bật.
- **Tinh chỉnh TCP, hàng đợi và tuyến mạng.** Thiết lập riêng thuật toán kiểm soát tắc nghẽn (`bbr3`, `bbr`, `cubic`, `westwood`, `reno` tùy kernel hỗ trợ), hàng đợi (`fq`, `fq_codel`, `cake`, `pie`, `fq_pie`) và cửa sổ khởi tạo TCP (`CWND`/`RWND`) cho Wi-Fi và mạng di động. Tùy chọn ghi đè IPv4 TTL tự lưu giá trị gốc lúc khởi động và khôi phục khi tắt.
- **Quy tắc theo ứng dụng và mạng Wi-Fi.** Gán chế độ riêng cho tối đa 256 ứng dụng (hỗ trợ gán 1 chạm từ mục `Ứng dụng gần đây`) và lưu tối đa 16 hồ sơ theo SSID/BSSID ngay trong trang chi tiết Wi-Fi hoặc từ Auto-Tune.
- **Cơ chế bảo vệ.** Tự động giảm mức tinh chỉnh hoặc tạm hoãn khi pin nóng (nhiệt độ CPU, GPU và Wi-Fi chỉ dùng để theo dõi), pin yếu (`5%–50%` khi không cắm sạc), bật điểm phát sóng/chia sẻ mạng, bật VPN hoặc Wi-Fi kép, sóng Wi-Fi/di động yếu, và khi chuyển mạng cuộc gọi VoWiFi. Tùy chọn Wi-Fi độ trễ thấp khi chơi game có nhật ký giải phóng tự động khi thoát game, tắt màn hình, tạm dừng hoặc ngắt kết nối. Khi chế độ này hoạt động, daemon kiểm tra nhiệt độ pin và điều kiện bật Eco mỗi giây.
- **Phòng đo mạng.** Tích hợp `Ping`, `Bufferbloat` (xếp hạng `A+` đến `D` kèm độ trễ rảnh/có tải và tốc độ HTTP), `Auto-Tune` (3 mục tiêu `Cân bằng`, `Chơi game`, `Tốc độ` kèm tự khôi phục khi hủy hoặc đổi mạng), và `So sánh DNS` (đo thời gian kết nối TCP cổng `853` qua Cloudflare, Google, Quad9, AdGuard, Control D, hỗ trợ áp dụng Private DNS 1 chạm và hoàn tác). Tự động hiển thị so sánh `Trước -> Sau`, sao chép tóm tắt 1 chạm và lưu lịch sử 50 phiên đo cục bộ.
- **Điều khiển nhanh và sao lưu.** Ô Cài đặt nhanh (`Tạm dừng / Tiếp tục` hoặc `Đổi chế độ`), lối tắt ứng dụng (`So sánh DNS`, `Auto-Tune`, `Chẩn đoán`), và xuất/nhập gộp cấu hình JSON chọn lọc (toàn bộ, chỉ quy tắc ứng dụng, hoặc chỉ hồ sơ Wi-Fi, có tùy chọn ẩn danh SSID và hoàn tác).

## Kiến trúc và bảo mật

- **Ứng dụng đồng hành 0 quyền.** Bản APK phát hành khai báo `0` thẻ `<uses-permission>` (được kiểm tra tự động bằng `aapt2` khi build). Ứng dụng không xin quyền mạng hay bộ nhớ; thao tác sao lưu và xuất báo cáo dùng Storage Access Framework của Android.
- **Giao tiếp cục bộ.** Ứng dụng giao tiếp với `tcp_daemon` hoàn toàn qua Unix domain socket có xác thực thuộc quyền sở hữu của ứng dụng và cầu nối JNI ARM64 căn lề `16 KiB`.
- **Phạm vi tài khoản.** Ứng dụng chỉ hoạt động trên tài khoản chủ sở hữu Android (`user 0`). Không hỗ trợ tài khoản phụ hoặc hồ sơ công việc.
- **Khôi phục nguyên trạng và kiểm soát xung đột.** Tạm dừng, tắt hoặc gỡ module sẽ trả lại các thông số do module thay đổi. Nếu Android hoặc công cụ khác sửa giá trị trước, daemon giữ nguyên giá trị đó và báo xung đột.

## Yêu cầu

- Thiết bị Android ARM64 đã root, chạy Android 8.0 (API 26) trở lên.
- KernelSU, KernelSU Next hoặc Magisk.
- Danh sách thuật toán TCP và hàng đợi khả dụng phụ thuộc vào kernel của máy.

## Cài đặt

1. Tải tệp ZIP của module và đối chiếu mã SHA-256 với `SHA256SUMS` trong cùng bản phát hành.
2. Cài tệp ZIP trong KernelSU hoặc Magisk rồi khởi động lại. Module tự cài ứng dụng đồng hành sau khi khởi động.
3. Nhấn nút **Action** của module để thử cài lại hoặc mở ứng dụng đồng hành. Nếu Action trả về mã 4 sau 10 giây, thao tác có thể tiếp tục chạy nền. Mở ứng dụng từ màn hình chính để kiểm tra kết quả.

[Tải bản phát hành mới nhất](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Giới hạn mạng và chế độ nghỉ

- **VPN và Wi-Fi kép.** Khi VPN hoạt động, module tạm hoãn chỉnh cửa sổ khởi tạo TCP (`CWND`/`RWND`) và khóa thay đổi Private DNS. Khi cả hai giao diện Wi-Fi đều mang tuyến mạng, module hoãn chỉnh `CWND`/`RWND` trên Wi-Fi cho đến khi kết nối ổn định.
- **MQ do trình điều khiển quản lý.** Trên các kernel mà trình điều khiển mạng quản lý gốc đa hàng đợi (`mq`), daemon giữ nguyên gốc `mq` và chỉ thử nghiệm trên các hàng đợi nhánh đã xác minh. Hàng đợi hiển thị có thể khác với qdisc không phải `mq` mà bạn chọn.
- **Qualcomm IPA.** Các giao diện điều khiển như `rmnet_ipa0` nằm ngoài danh sách hàng đợi quản lý.
- **Chế độ nghỉ ổn định (`0 Hz`).** Khi ứng dụng đã đóng, không có tác vụ đo hay công việc chờ, `tcp_daemon` chờ sự kiện trong `epoll_wait` và không thăm dò định kỳ (`0 Hz`). Thay đổi mạng đánh thức daemon; các nhịp bật/tắt AOD lúc khóa máy được gộp lại mà không đánh thức vòng lặp tinh chỉnh.

## Nhật ký và báo lỗi

Vào **Công cụ → Nhật ký** để xem lịch sử đổi chế độ, hoạt động bảo vệ và kết quả áp dụng nhóm theo ngày, kèm bộ lọc `Tất cả`, `Chế độ`, `Mạng`, `Lỗi`. Vào **Chẩn đoán** để xem thông số đọc trực tiếp từ kernel, bộ đếm **Sức khỏe mạng** thụ động (chuyển vùng Wi-Fi, chuyển mạng, rớt gói, bảo vệ sóng yếu, bảo vệ VoWiFi) và xuất báo cáo đã lọc thông tin nhạy cảm. Bật nhật ký gỡ lỗi (`snm-debug.log`) khi cần tái hiện lỗi daemon.

Trong shell root trên thiết bị, bạn có thể đối chiếu trực tiếp bằng cách so sánh `cat /dev/.tcp_optimizer/status.json` với `tc qdisc show` trên giao diện mạng đang dùng.

Khi mở issue báo lỗi, hãy đính kèm phiên bản module, mẫu máy, phiên bản Android và kernel cùng báo cáo chẩn đoán đã xuất. [Báo lỗi trên GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues)
