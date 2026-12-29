# Nhật ký thực hiện StudyNote

## Bước 1. Xây dựng prompt

Ý tưởng là ứng dụng ghi chú học tập bằng tiếng Việt. Yêu cầu gồm thêm, sửa, xóa, phân loại theo môn, tìm kiếm không dấu, đánh dấu yêu thích và lưu dữ liệu trên thiết bị. Qua trao đổi với trợ lý, yêu cầu được thu gọn thành một Activity Java tự dựng giao diện. Prompt cuối được lưu trong [prompt-ai-studio.md](prompt-ai-studio.md).

![Prompt đề xuất trong trình soạn thảo](images/02-prompt.png)

## Bước 2. Sinh mã bằng Google AI Studio

Đã gửi prompt cho Google AI Studio và nhận một tệp MainActivity.java. Sau đó yêu cầu AI Studio soạn README.md. Mã Java được đưa vào dự án Gradle, kiểm tra và biên dịch. README được định dạng lại và điều chỉnh cấu trúc thư mục.

![Kết quả AI Studio sinh Java](images/06-ai-studio.jpg)

Mã nguồn được lưu trong app/src/main/java/vn/studynote/app/MainActivity.java. README giữ trống thông tin tác giả để sinh viên điền.

## Bước 3. Quản lý và biên dịch

Dự án được cấu hình với Gradle 8.9, Android Gradle Plugin 8.7.3, JDK 17 và SDK 35. Đã chạy tác vụ :app:assembleDebug bằng Gradle và nhận BUILD SUCCESSFUL. APK debug nằm trong apk/StudyNote-debug.apk.

![Kết quả build Gradle xem trong VS Code](images/08-gradle-build.png)

Repo nộp bài là https://github.com/tranngocminh476/app2. Git trên máy gặp lỗi xác thực nên gói dự án và tài liệu đã được tải lên bằng giao diện GitHub. Tải StudyNote.zip, giải nén và mở thư mục StudyNote bằng Android Studio, đồng bộ Gradle và chọn thiết bị để chạy.

## Bước 4. Chạy thử

Máy ảo Android API 35 đã được chuẩn bị nhưng chưa khởi động hoàn tất trong lần thử. Máy hiện tại thiếu bộ tăng tốc ảo hóa phù hợp. Chưa xác nhận ứng dụng chạy trên thiết bị và chưa có ảnh chụp ứng dụng đang chạy. Cài APK trên thiết bị Android hoặc chạy bằng Android Studio để kiểm tra và chụp ảnh bước này.

## Ảnh hỗ trợ

Các ảnh 01, 03, 04 và 05 được chụp khi xem lại bản mã ban đầu trong VS Code. Bản Java hiện tại được sinh lại bằng AI Studio theo bước 2. Ảnh 08 là ảnh nhật ký Gradle thực tế, không phải cửa sổ Android Studio.
## Bước 5. Nộp lên GitHub

Đã tải gói StudyNote.zip và các tài liệu lên repo app2 bằng giao diện GitHub. Mã nguồn và ảnh đầy đủ nằm trong gói ZIP.

![Repo sau khi tải lên](images/09-github.png)
