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



## Bước 4. Chạy thử
<img width="1920" height="1080" alt="Screenshot 2026-12-29 235534" src="https://github.com/user-attachments/assets/abcfe7c3-9c89-4d83-8ecd-7b378c6c4379" />

<img width="1920" height="1080" alt="Screenshot 2026-12-30 002602" src="https://github.com/user-attachments/assets/91d55a2d-1ee8-4324-bf5a-0542950c175d" />

## Ảnh hỗ trợ

Các ảnh 01, 03, 04 và 05 được chụp khi xem lại bản mã ban đầu trong VS Code. Bản Java hiện tại được sinh lại bằng AI Studio theo bước 2. Ảnh 08 là ảnh nhật ký Gradle thực tế, không phải cửa sổ Android Studio.
## Bước 5. Nộp lên GitHub

Đã tải gói StudyNote.zip và các tài liệu lên repo app2 bằng giao diện GitHub. Mã nguồn và ảnh đầy đủ nằm trong gói ZIP.

![Repo sau khi tải lên](images/09-github.png)
