# StudyNote

**Tải [StudyNote.zip](StudyNote.zip) và giải nén** để lấy toàn bộ mã nguồn Android, APK và ảnh nhật ký. Các đường dẫn cấu trúc dưới đây tính từ thư mục StudyNote sau khi giải nén.


## Giới thiệu ý tưởng

StudyNote là ứng dụng ghi chú học tập trên Android được phát triển bằng Java Android SDK thuần, hướng tới trải nghiệm gọn nhẹ, trực quan với giao diện tiếng Việt tông màu tím. Ứng dụng giúp người học lưu nhanh kiến thức theo từng môn học, tra cứu thuận tiện và quản lý các ghi chú quan trọng hoàn toàn ngoại tuyến trên thiết bị.

## Chức năng chính

- Thêm, sửa, xóa ghi chú: Tạo mới ghi chú theo tiêu đề, môn học, nội dung; chỉnh sửa trực tiếp; xóa có hộp thoại xác nhận để tránh thao tác nhầm.

- Lọc theo môn học: Phân loại và lọc nhanh theo 5 nhóm: Toán, Lập trình, Tiếng Anh, Khoa học, Khác (hoặc Tất cả).

- Tìm kiếm không dấu: Hỗ trợ tìm kiếm theo tiêu đề, nội dung và tên môn học ngay cả khi người dùng nhập tiếng Việt không dấu.

- Đánh dấu yêu thích: Gắn/bỏ sao yêu thích trên từng ghi chú và bật chế độ lọc riêng danh sách ghi chú yêu thích.

- Lưu trữ cục bộ: Tự động lưu dữ liệu trên thiết bị bằng SharedPreferences kết hợp định dạng JSON (org.json), khởi tạo sẵn ghi chú mẫu ở lần mở đầu tiên.

## Cấu trúc dự án

```text
StudyNote/
├── README.md
├── nhatky.md
├── prompt-ai-studio.md
├── settings.gradle
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── gradle/wrapper/
├── images/
├── apk/
└── app/
    ├── build.gradle
    └── src/main/
        ├── AndroidManifest.xml
        ├── res/values/styles.xml
        └── java/vn/studynote/app/MainActivity.java
```

## Hướng dẫn mở và build bằng Android Studio

Yêu cầu môi trường:

Android Studio (hỗ trợ AGP 8.x)

JDK 17

Android SDK Platform 35 (compileSdk 35, minSdk 23)

Các bước thực hiện:

Mở Android Studio, chọn Open và trỏ tới thư mục gốc StudyNote.

Vào File > Settings > Build, Execution, Deployment > Build Tools > Gradle, thiết lập Gradle JDK là phiên bản 17.

Kiểm tra SDK Manager để đảm bảo đã cài đặt Android SDK Platform 35 và Android SDK Build-Tools 35.

Nhấn Sync Project with Gradle Files để đồng bộ cấu hình Gradle.

Chọn Build > Build Bundle(s) / APK(s) > Build APK(s) hoặc chọn thiết bị/máy ảo Android (API 23 trở lên) và nhấn Run.

Thông tin kỹ thuật

Package: vn.studynote.app

Ngôn ngữ: Java 17 (Android SDK thuần, không dùng thư viện ngoài)

SDK: minSdk 23, targetSdk 35, compileSdk 35

## Tác giả

- Họ và tên: Trần Ngọc Minh

- Mã sinh viên:K235480106050

- Lớp:K59KTP.K01

## APK

Bản debug đã biên dịch bằng Gradle được lưu tại `apk/StudyNote-debug.apk`.

## Nguồn mã

MainActivity.java và phần nội dung giới thiệu README được Google AI Studio sinh theo prompt. Cấu hình dự án và nhật ký được rà soát, điều chỉnh trong quá trình biên dịch. Xem [nhật ký](nhatky.md).
