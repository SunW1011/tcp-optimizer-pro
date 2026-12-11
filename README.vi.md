[English](README.md)

# Sun Network Manager (SNM)

SNM điều chỉnh thuật toán kiểm soát tắc nghẽn TCP, hàng đợi gói tin (Qdisc), cửa sổ ban đầu và giới hạn gửi theo nhiệt độ trên thiết bị Android ARM64 đã có quyền quản trị (API 26–37). Sau mỗi thay đổi, ứng dụng đọc lại giá trị từ nhân hệ điều hành để xác nhận.

## Tính năng

- **Dịch vụ nền** viết bằng C11, ngừng lấy mẫu khi không có thay đổi. Dịch vụ lưu thiết lập gốc của ROM lúc khởi động và khôi phục khi bạn tạm dừng, tắt hoặc gỡ SNM.
- **Ứng dụng đồng hành** dùng Jetpack Compose và kết nối cục bộ qua UDS. Ứng dụng không dùng WebView, không yêu cầu quyền Internet hay quyền đọc toàn bộ bộ nhớ.
- **Kiểm tra mạng** hiển thị tên thuật toán mà nhân đang dùng (`bbr3`, `fq`, `fq_codel`, `cake`), phân biệt hàng đợi đa luồng do trình điều khiển quản lý với hàng đợi được thiết lập rõ ràng. Bạn có thể đo độ trễ, kiểm tra độ trễ khi mạng chịu tải và kiểm tra DNS qua TLS (DoT).
- **Cấu hình riêng cho từng mạng Wi-Fi** hỗ trợ tối đa 16 quy tắc theo SSID hoặc BSSID. Mỗi mạng có thể dùng TCP, Qdisc, cửa sổ tắc nghẽn ban đầu (CWND) và thời hạn duy trì thiết lập Wi-Fi riêng. Ứng dụng cảnh báo khi hàng đợi không tương thích.
- **Bảo vệ khi phát điểm truy cập hoặc khi pin yếu** hạn chế việc điều chỉnh mạng trong lúc chia sẻ kết nối và tự tiếp tục sau đó. Bạn có thể chọn ngưỡng pin từ 5% đến 50% để bật chế độ tiết kiệm khi không cắm sạc. Trên mạng di động, SNM cũng xét chất lượng sóng và tỷ lệ mất gói.
- **Trình hướng dẫn tự tinh chỉnh** thử và chấm điểm các cặp TCP và Qdisc tương thích. Phép thử dừng khi tuyến mạng thay đổi và khôi phục thiết lập ban đầu khi bạn hủy. Bạn có thể lưu và so sánh tối đa 50 phiên đo trên thiết bị.
- **Đo độ trễ DNS** so sánh năm dịch vụ phân giải công cộng và cho phép áp dụng nhà cung cấp DNS riêng bằng một lần chạm.
- **Ô Cài đặt nhanh** mở danh sách để chọn Tự động, Chơi game, Tiết kiệm pin hoặc Tạm dừng/Tiếp tục. Bạn có thể mở SNM từ danh sách hoặc nhấn giữ ô. Các lối tắt của ứng dụng mở thẳng màn hình đo DNS, tự tinh chỉnh hoặc chẩn đoán.

## Báo cáo và bản sao lưu

| Nội dung | Tên tệp hoặc vị trí |
| --- | --- |
| Báo cáo chẩn đoán | `snm-diag-YYYYMMDD-HHMM.txt` |
| Nhật ký gỡ lỗi xuất từ ứng dụng | `snm-debug-YYYYMMDD-HHMM.log` |
| Cấu hình xuất từ ứng dụng | `snm-config-YYYYMMDD-HHMM.json` |
| Nhật ký của daemon | `/sdcard/Download/snm-debug.log` |
| Bản sao lưu cấu hình bằng dòng lệnh kiểu cũ | `TCP-Optimizer-Pro-config-*.json` |

## Cài đặt

1. Đối chiếu mã kiểm SHA-256 của `TCP-Optimizer-Pro-<tag>-KSU.zip` với tệp `SHA256SUMS` trong cùng bản phát hành.
2. Cài tệp ZIP bằng KernelSU hoặc Magisk rồi khởi động lại. Module sẽ tự cài ứng dụng đồng hành. Dùng nút **Action** để mở hoặc cài lại ứng dụng.
3. Khi cập nhật, hãy dùng bản được ký bằng cùng một khóa. Nếu chuyển sang bản dùng khóa khác, hãy gỡ ứng dụng đồng hành cũ trước.

## Lưu ý khi sử dụng

- Chế độ Tự động chỉ lấy mẫu khi màn hình sáng và dừng khi màn hình tắt hoặc chuyển sang chế độ luôn hiển thị (AOD).
- Khi dùng Wi-Fi kép, VPN, sóng Wi-Fi yếu, pin nóng hoặc ROM tự điều chỉnh TSQ, SNM chỉ tạm ngừng điều chỉnh những thiết lập bị ảnh hưởng.
- Trên giao diện có nhiều hàng đợi do trình điều khiển quản lý, tùy chọn thiết lập lúc khởi động đặt `default_qdisc` cho hàng đợi mới và giữ nguyên cây hàng đợi gốc.

Khi báo lỗi, hãy gửi phiên bản SNM, mẫu máy, phiên bản Android và nhân hệ điều hành, kèm báo cáo chẩn đoán xuất từ ứng dụng. [Báo lỗi trên GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues)
