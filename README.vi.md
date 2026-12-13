[English](README.md)

# Sun Network Manager

Sun Network Manager tinh chỉnh TCP trên thiết bị Android đã root và cho biết những thiết lập nào đã được nhân hệ điều hành áp dụng. Ứng dụng có thể tự điều chỉnh theo kết nối và khôi phục thiết lập ban đầu khi bạn tạm dừng, tắt hoặc gỡ module.

## Bạn có thể làm gì?

- Chọn chế độ Tự động hoặc chế độ dành cho chơi game, phát trực tuyến hay tiết kiệm pin.
- Chọn thuật toán TCP, hàng đợi gói tin và cửa sổ khởi tạo TCP cho Wi-Fi và mạng di động. Bạn có thể lưu thiết lập riêng cho từng mạng Wi-Fi.
- Giảm mức tinh chỉnh khi máy nóng, pin yếu hoặc sóng yếu.
- Đo độ trễ, kiểm tra độ trễ khi mạng chịu tải và đo thời gian phản hồi của DNS riêng. Xuất cấu hình để sao lưu.

## Yêu cầu

- Thiết bị ARM64 đã root, chạy Android 8.0 trở lên.
- KernelSU hoặc Magisk. Các tùy chọn TCP và hàng đợi phụ thuộc vào nhân hệ điều hành của máy.

## Cài đặt

1. Tải tệp ZIP của module và đối chiếu mã kiểm với tệp `SHA256SUMS` trong cùng bản phát hành.
2. Cài tệp ZIP bằng KernelSU hoặc Magisk rồi khởi động lại. Ứng dụng đồng hành sẽ được cài tự động.
3. Dùng nút **Action** của module để mở ứng dụng hoặc thử cài lại.

[Tải bản phát hành mới nhất](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Nhật ký và chẩn đoán

Vào **Công cụ → Nhật ký** để xem các lần đổi chế độ, hoạt động bảo vệ và kết quả áp dụng thiết lập gần đây. Mục **Chẩn đoán** cho biết cấu hình hiện tại và các thiết lập trong nhân hệ điều hành. Bật nhật ký gỡ lỗi khi cần xem chi tiết hoạt động của module.

Khi báo lỗi, hãy gửi phiên bản module, mẫu máy, phiên bản Android và nhân hệ điều hành, kèm báo cáo chẩn đoán đã xuất. [Báo lỗi trên GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues)
