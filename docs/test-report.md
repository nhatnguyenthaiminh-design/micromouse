# Test Report - Micromouse Simulator V0.1

Môi trường kiểm thử: Ubuntu 24.04, GCC 13.3.0, CMake 3.28.3, Git 2.43.0.
Kiểm thử trên bản clone mới của repository (không dùng tệp có sẵn trên máy phát triển).

| Mã | Nội dung kiểm thử | Kết quả mong đợi | Kết quả thực tế | Đạt/Không đạt |
|----|-------------------|------------------|-----------------|---------------|
| TC01 | Cấu hình dự án bằng `cmake -S . -B build` | Thành công | Configuring done, Generating done, exit 0 | Đạt |
| TC02 | Biên dịch dự án bằng `cmake --build build` | Thành công | Built target MicromouseSimulator, không có cảnh báo (-Wall -Wextra -Wpedantic) | Đạt |
| TC03 | Khởi chạy chương trình | Thành công | Chương trình chạy, mã thoát 0 | Đạt |
| TC04 | Gọi `Application::initialize()` | Hiển thị thông báo | In `Initializing Micromouse Simulator...` | Đạt |
| TC05 | Gọi `Application::run()` | Hiển thị thông báo | In `Micromouse Simulator is running.` | Đạt |
| TC06 | Gọi `Application::shutdown()` | Hiển thị thông báo | In `Shutting down application.` | Đạt |
| TC07 | Kiểm tra Repository | Không chứa tệp build | `git ls-files` không có `build/`, `.exe`, `.o`, `.obj`, `.pdb`, `.log`, `.vscode/` | Đạt |
| TC08 | Clone dự án và biên dịch lại | Thành công | Clone về thư mục mới, cấu hình và biên dịch thành công, chạy đúng 3 dòng thông báo | Đạt |

Lưu ý: cần chạy lại bộ kiểm thử trên máy Windows của từng thành viên (GCC/MinGW-w64 hoặc MSVC) và ghi kết quả bổ sung nếu khác.
