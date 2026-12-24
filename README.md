# KyDub_Setup
VieNeu Engine Installer for KyDub extension

1.Tải bộ cài từ nút Cài VieNeu-TTS:Popup KyDub.Mở popup KyDub, chọn VieNeu Offline (Local API), sau đó bấm Cài VieNeu-TTS để tải file KyDub_Setup.exe.
Verification: Trình duyệt hoàn tất tải KyDub_Setup.exe (~119 MB) trong thư mục Downloads.

2.Mở và chạy KyDub_Setup.exe:Windows SmartScreen.Mở file KyDub_Setup.exe vừa tải và làm theo trình cài đặt (không cần quyền Admin). Nếu Windows hiện cảnh báo Windows protected your PC, bấm More info → Run anyway.Verification: Quá trình cài kết thúc không lỗi; thư mục %LOCALAPPDATA%\KyDub\ có host\kydub_host.exe, host\com.kydub.tts.json, và vieneu_api\.

3.Kiểm tra và bật server local:Popup KyDub.Quay lại popup KyDub, bấm Kiểm tra, sau đó bấm Bật server (nếu nút vẫn báo chưa cài, bấm Reload extension ở chrome://extensions / edge://extensions rồi thử lại).
Verification: Dòng trạng thái đổi sang màu xanh/sẵn sàng, nút Tắt server sáng lên và nghe được giọng VieNeu khi bật đọc phụ đề.
