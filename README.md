# Video Translation — bản cài

Dịch và lồng tiếng video sang tiếng Việt. Repo này chỉ chứa **bản cài**, không có mã nguồn.

## Tải bản mới nhất

| Máy | Tải về |
|---|---|
| **Windows 10/11** (64-bit) | [VideoTranslation-Setup.exe](https://github.com/huyduc2712git/video-translation-releases/releases/latest/download/VideoTranslation-Setup.exe) |
| **macOS** (chip Apple M1 trở lên, macOS 11+) | [VideoTranslation-mac.dmg](https://github.com/huyduc2712git/video-translation-releases/releases/latest/download/VideoTranslation-mac.dmg) |

Các bản cũ và ghi chú từng bản: [Releases](https://github.com/huyduc2712git/video-translation-releases/releases).

## Cài đặt

### Windows
1. Chạy `VideoTranslation-Setup.exe`.
2. Nếu Windows hiện **"Windows protected your PC"** (app chưa có chữ ký số): bấm **More info** → **Run anyway**.
3. Cài xong mở app từ Start menu hoặc biểu tượng ngoài màn hình.

### macOS
1. Mở `VideoTranslation-mac.dmg`, kéo **Video Translation** vào **Applications**.
2. Lần đầu mở, macOS sẽ chặn (app chưa được Apple chứng nhận). Vào **System Settings → Privacy & Security**, kéo xuống mục **Security**, bấm **Open Anyway**, rồi **Open**.
3. Nếu macOS báo app "bị hỏng": mở Terminal, chạy lệnh dưới đây rồi mở lại app.
   ```
   xattr -cr "/Applications/Video Translation.app"
   ```

Trong file `.dmg` có sẵn **Hướng dẫn mở lần đầu.html** với các bước chi tiết.

## Lần đầu dùng

App tự kiểm tra máy và hướng dẫn nhập khóa ở cửa sổ **Thiết lập lần đầu**:

- **Gemini API key** (miễn phí, lấy tại [aistudio.google.com/apikey](https://aistudio.google.com/apikey)): nhập trong **Cài đặt → Khóa & mật khẩu**, từng ô hoặc tải file mẫu, điền rồi tải lên lại. Khóa được mã hóa và chỉ lưu trên máy bạn.
- **Google Drive** (không bắt buộc): để video làm xong tự lưu lên Drive.
- Mô hình AI (khoảng 2 GB) tự tải ở lần dịch đầu tiên, cần có mạng.

Tính năng **Dịch game** chỉ có trên Windows.
