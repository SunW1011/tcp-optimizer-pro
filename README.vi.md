[English](README.md)

# Sun Network Manager

Sun Network Manager tinh chỉnh TCP và hàng đợi gói tin trên thiết bị Android đã root. Ứng dụng đồng hành hiển thị thông số mà kernel thực sự áp dụng.

## Tính năng

- **Chế độ hoạt động.** Chuyển đổi giữa `Tự động`, `Chơi game`, `Tốc độ cao`, `Xem video` và `Tiết kiệm pin`. Chế độ `Tốc độ cao` mở rộng hàng đợi gửi TCP khi truyền tệp lớn. Tùy chọn `Tự động` chạy nền điều chỉnh khi màn hình bật.
- **Tinh chỉnh TCP, hàng đợi và tuyến mạng.** Thiết lập riêng thuật toán kiểm soát tắc nghẽn (`bbr3`, `bbr`, `cubic`, `westwood`, `reno` tùy kernel hỗ trợ), hàng đợi (`fq`, `fq_codel`, `cake`, `pie`, `fq_pie`) và cửa sổ khởi tạo TCP (`CWND`/`RWND`) cho Wi-Fi và mạng di động. Tùy chọn ghi đè IPv4 TTL tự lưu giá trị gốc lúc khởi động và khôi phục khi tắt.
- **Quy tắc theo ứng dụng và mạng Wi-Fi.** Gán chế độ riêng cho tối đa 256 ứng dụng (hỗ trợ gán một chạm từ mục `Ứng dụng gần đây`) và lưu tối đa 16 hồ sơ theo SSID/BSSID ngay trong trang chi tiết Wi-Fi hoặc từ Auto-Tune.
- Module có thể giảm mức tinh chỉnh khi pin nóng, pin yếu (5%–50% khi không cắm sạc), chia sẻ mạng, sóng yếu hoặc chuyển mạng trong cuộc gọi VoWiFi. Nhiệt độ CPU, GPU và Wi-Fi chỉ dùng để theo dõi. Khi Android cho phép đọc trạng thái, chế độ Chơi game có thể tạm bật Wi-Fi độ trễ thấp. Trong thời gian này, daemon kiểm tra nhiệt độ pin và điều kiện tiết kiệm pin mỗi giây.
- **Phòng đo mạng.** Tích hợp `Ping`, `Bufferbloat` (xếp hạng `A+` đến `D` kèm độ trễ rảnh/có tải và tốc độ HTTP), `Auto-Tune` (3 mục tiêu `Cân bằng`, `Chơi game`, `Tốc độ` kèm tự khôi phục khi hủy hoặc đổi mạng), và `So sánh DNS` (đo thời gian kết nối TCP cổng `853` qua Cloudflare, Google, Quad9, AdGuard, Control D, hỗ trợ áp dụng Private DNS một chạm và hoàn tác). Tự động hiển thị so sánh `Trước -> Sau`, sao chép tóm tắt một chạm và lưu lịch sử 50 phiên đo cục bộ.
- **Điều khiển nhanh và sao lưu.** Ô Cài đặt nhanh (`Tạm dừng / Tiếp tục`, `Đổi chế độ` hoặc `Hộp chọn chế độ`), lối tắt ứng dụng (`So sánh DNS`, `Auto-Tune`, `Chẩn đoán`), và xuất/nhập gộp cấu hình JSON chọn lọc (toàn bộ, chỉ quy tắc ứng dụng, hoặc chỉ hồ sơ Wi-Fi, có tùy chọn ẩn danh SSID và hoàn tác).

## Kiến trúc và bảo mật

- Ứng dụng phát hành không yêu cầu quyền Android nào. Bạn chọn nơi lưu bản sao và báo cáo bằng trình chọn tệp của Android.
- Ứng dụng kiểm tra xem tiến trình kết nối cục bộ có chạy với quyền root hay không. Daemon kiểm tra danh tính ứng dụng và chứng thư ký APK. Các phép đo dùng kết nối mạng của thiết bị qua daemon. Thư viện ARM64 hỗ trợ trang bộ nhớ 16 KiB.
- **Phạm vi tài khoản.** Ứng dụng chỉ hoạt động trên tài khoản chủ sở hữu Android (người dùng 0). Không hỗ trợ tài khoản phụ hoặc hồ sơ công việc.
- Khi bạn tạm dừng, tắt hoặc gỡ module, daemon cố khôi phục các thông số còn do mình quản lý. Nếu công cụ khác đã thay đổi giá trị, nhật ký bị lỗi hoặc kernel từ chối truy cập, quá trình khôi phục có thể chưa hoàn tất. Hãy xem mục Chẩn đoán trước khi thử lại.

## Yêu cầu

- Thiết bị Android ARM64 đã root, chạy Android 8.0 (API 26) trở lên.
- KernelSU, KernelSU Next hoặc Magisk. Trình cài đặt nhận diện được APatch. Quy trình cài đặt và gỡ bỏ trên APatch vẫn chưa được xác minh đầy đủ.
- Danh sách thuật toán TCP và hàng đợi khả dụng phụ thuộc vào kernel của máy.

## Cài đặt

1. Tải tệp ZIP của module và đối chiếu mã SHA-256 với `SHA256SUMS` trong cùng bản phát hành.
2. Cài tệp ZIP bằng trình quản lý root rồi khởi động lại. Module thử cài ứng dụng đồng hành ngay lúc cài đặt và thử lại sau khi khởi động nếu cần.
3. Nhấn nút **Action** của module để thử cài lại hoặc mở ứng dụng đồng hành. Action chờ tối đa khoảng 10 giây. Nếu mã 4 đi kèm thông báo đang xử lý, tác vụ có thể tiếp tục chạy nền. Hãy kiểm tra ứng dụng trước khi thử lại. Khi hết thời gian xác định chủ sở hữu, Action cũng trả mã 4 nhưng chưa gửi lệnh mở ứng dụng. Hãy chuyển sang người dùng 0 rồi thử lại.

[Tải bản phát hành mới nhất](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Cập nhật và gỡ module

- Xuất cấu hình trước khi nâng cấp. Kiểm tra tệp ZIP mới, cài qua trình quản lý root rồi khởi động lại. Đối chiếu phiên bản ứng dụng và daemon với bản phát hành. Action có thể mở ứng dụng cũ nếu nâng cấp thất bại. Hãy lưu thông báo lỗi và thử lại bằng tài khoản người dùng 0. Không bảo đảm có thể hạ phiên bản tại chỗ.
- Trước khi gỡ, hãy tạm dừng tinh chỉnh và xuất báo cáo chẩn đoán. Gỡ module qua trình quản lý, lưu thông báo và mã kết quả khôi phục và dọn dẹp rồi khởi động lại. Dù ứng dụng đã được gỡ, cài đặt mạng có thể mới được khôi phục một phần. Kiểm tra mục Cài đặt của Android ở tài khoản người dùng 0. Nếu ứng dụng vẫn còn, hãy xác minh đúng ứng dụng trước khi gỡ. Giữ nguyên dữ liệu khôi phục.
- Trước khi đổi Private DNS, ghi lại chế độ và tên máy chủ hiện tại. Tính năng Hoàn tác chỉ dùng được khi phiên ứng dụng còn giữ giá trị cũ và cài đặt Android vẫn khớp. Sau khi tiến trình kết thúc hoặc máy khởi động lại, hãy dùng thông tin đã ghi để khôi phục trong Cài đặt.

## Giới hạn mạng và chế độ nghỉ

- Nếu máy khởi động chậm quá 5 phút, daemon có thể bị hoãn khởi chạy. Một số trình quản lý không gọi lại module sau đó. Action cho biết nếu daemon đang chờ khởi chạy hoặc lần cài ứng dụng trước thất bại. Nếu vẫn mất kết nối, hãy kiểm tra xem module đã bật chưa rồi khởi động lại.

- Trên máy dùng nhiều SIM hoặc eSIM, thông tin mạng di động dựa trên kết nối dữ liệu. Khi chuyển vùng, máy có thể hiện tên nhà mạng đang phục vụ. Thông tin có thể tạm ẩn khi chuyển SIM hoặc khi Android trả về dữ liệu mâu thuẫn. Với 5G NSA, máy có thể hiện RSRP của LTE nếu thiếu số đo NR. Nhãn 5G không đủ để xác nhận mạng 5G độc lập.
- Cảnh báo Wi-Fi chỉ xuất hiện khi có ít nhất ba lần mất kết nối rồi kết nối lại trên cùng giao diện Wi-Fi trong vòng 15 phút. Cảnh báo ẩn khi dùng mạng di động. Mục Chẩn đoán có bộ đếm tích lũy riêng.
- VPN có tuyến mạng, kể cả tuyến riêng cho từng ứng dụng hoặc một phần lưu lượng, có thể tạm hoãn chỉnh cửa sổ khởi tạo và chặn thay đổi Private DNS. Chỉ tạo đường hầm mà chưa có tuyến sẽ không kích hoạt cơ chế này. Wi-Fi kép cũng có thể tạm hoãn chỉnh cửa sổ khởi tạo.
- Khi Android liên tục ghi đè hạn mức TSQ, daemon tạm ngừng điều chỉnh trong 60 giây sau hai lần tự sửa trong vòng 30 giây.
- **MQ do trình điều khiển quản lý.** Trên các kernel mà trình điều khiển mạng quản lý gốc đa hàng đợi (`mq`), daemon giữ nguyên gốc `mq` và chỉ thử nghiệm trên các hàng đợi nhánh đã xác minh. Hàng đợi hiển thị có thể khác với hàng đợi bạn chọn.
- **Qualcomm IPA.** Các giao diện điều khiển như `rmnet_ipa0` nằm ngoài danh sách hàng đợi quản lý.
- Khi ứng dụng đã đóng, không còn tác vụ đo hay công việc chờ, daemon chờ sự kiện và không thăm dò định kỳ (0 Hz).

## Nhật ký và báo lỗi

Vào **Công cụ → Nhật ký** để xem lịch sử đổi chế độ, hoạt động bảo vệ và kết quả áp dụng nhóm theo ngày, kèm bộ lọc `Tất cả`, `Chế độ`, `Mạng`, `Lỗi`. Vào **Chẩn đoán** để xem thông số đọc trực tiếp từ kernel, bộ đếm **Sức khỏe mạng** thụ động (chuyển vùng Wi-Fi, chuyển mạng, mất kết nối Wi-Fi, bảo vệ sóng yếu, bảo vệ VoWiFi) và xuất báo cáo đã lọc thông tin nhạy cảm. Bật nhật ký gỡ lỗi khi cần tái hiện lỗi daemon.

Nếu có quyền root, hãy đối chiếu hàng đợi trong mục Chẩn đoán với kết quả lệnh `tc qdisc show` trên giao diện đang dùng.

Khi báo lỗi, hãy đính kèm phiên bản module, mẫu máy, phiên bản Android và kernel cùng báo cáo chẩn đoán đã xuất. [Báo lỗi trên GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues)
