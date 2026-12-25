# AUTO FB REAL ESTATE — Android MVP

Ứng dụng Android dạng WebView, giao diện tối ưu cho điện thoại, lưu dữ liệu cục bộ.

## Tính năng hiện có
- Quản lý tối đa 100 hội nhóm Facebook (tên + URL).
- Nhập thông tin bất động sản.
- Tạo 3 bản nháp quảng cáo theo mẫu tại máy.
- Sao chép / chia sẻ nội dung.
- Lên lịch theo từng hội nhóm.
- Mở nhóm Facebook, chép nội dung và tự xác nhận đã đăng.
- Xuất / nhập sao lưu JSON.

## Giới hạn quan trọng
Meta đã gỡ Facebook Groups API và quyền `publish_to_groups`; ứng dụng không tự động bấm đăng bài vào nhóm. Người dùng cần kiểm tra quy định nhóm và tự bấm Đăng. Không nhập mật khẩu Facebook vào ứng dụng.

Nút tạo nội dung hiện là bộ tạo bản nháp theo mẫu, KHÔNG phải AI tạo sinh thực sự. Muốn tích hợp AI thật, cần một backend riêng giữ API key an toàn; không nhúng API key vào APK.

## Tạo APK bằng Android Studio
1. Cài Android Studio bản mới.
2. Chọn Open và mở thư mục dự án này.
3. Chờ Gradle Sync hoàn tất.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug ở `app/build/outputs/apk/debug/app-debug.apk`.

## Tạo APK bằng GitHub Actions
1. Tạo repository GitHub và tải toàn bộ thư mục dự án lên nhánh `main`.
2. Mở tab Actions.
3. Chạy workflow `Build Android APK` (hoặc push code).
4. Tải artifact `AutoFB-RealEstate-debug-apk` chứa file `app-debug.apk`.

## Cấu hình
- Application ID: `vn.autofb.realestate`
- Min Android: Android 6.0 (API 23)
- Target SDK: 35
- Phiên bản: 1.0.0
- Dữ liệu lưu trên thiết bị bằng localStorage của WebView.
