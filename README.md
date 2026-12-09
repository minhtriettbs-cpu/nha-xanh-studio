# 🌿 Nhà Xanh Studio

Công cụ dựng **video quảng bá căn hộ** vui tươi, xanh mát, chạy ngay trên trình duyệt. Không cần cài đặt, và ảnh, video của người dùng không bị tải lên máy chủ nào.

**👉 Dùng ngay:** https://minhtriettbs-cpu.github.io/nha-xanh-studio/

<p align="center"><img src="qr-code.png" width="320" alt="Mã QR mở Nhà Xanh Studio"></p>

## Tính năng
- **Nguồn tư liệu:** ảnh hoặc video tự quay (kéo thả), link trực tiếp tới file, nội dung lấy từ website dự án (tự trích tên, vị trí, diện tích, giá, hotline, tiện ích và thời gian kết nối tới các địa điểm).
- **16 ý tưởng dẫn chuyện**, ví dụ: Bản tin thời tiết xanh, Đếm ngược lý do, Hành trình chiếc lá, Phim tài liệu thiên nhiên, Gameshow đố vui (hiện đáp án A/B/C), Hẹn hò cùng tổ ấm, Truy tìm kho báu xanh…
- **Chống trùng lặp:** công cụ ghi nhớ ý tưởng, câu thoại và giai điệu đã dùng.
- **Cảnh bản đồ kết nối:** đường đi và thời gian tới từng địa điểm hiện lên lần lượt.
- **Thương hiệu:** logo ở góc mọi cảnh, mã QR ở cảnh kết (website, Zalo), sticker ưu đãi nhấp nháy.
- **Lời thoại kiểu MC nữ miền Nam.** Giọng đọc có thể tạo bằng FPT.AI (giọng `lannhi` hoặc `linhsan`), tự thu âm, hoặc tải file lên.
- **Phụ đề:** 3 kiểu (karaoke tô màu từng chữ, chữ to viền màu kiểu TikTok, hộp nền tối). Chọn được nhịp dựng thong thả, vừa hoặc nhanh.
- **Nhạc nền tự sáng tác, 4 phong cách:** vui tươi, chill lofi, sang trọng, nhiệt đới. Mỗi lần ra một giai điệu khác.
- **Quản lý cảnh:** thêm, xóa, nhân bản, đổi thứ tự. Lưu và mở lại dự án bằng file `.json`, tự lưu bản gần nhất.
- **Xuất file:** video 9:16, 16:9, 1:1 hoặc 4:5 (MP4 trên Chrome và Edge), **xuất nhiều phiên bản khác ý tưởng một lần**, ảnh bìa `.png`, phụ đề `.srt`, kịch bản `.txt`.

Hướng dẫn chi tiết: [HUONG-DAN.md](HUONG-DAN.md). Các repo GitHub liên quan: [GITHUB_REPOS.md](GITHUB_REPOS.md).

## Chạy trên máy
Tải repo về và mở `index.html` bằng Chrome hoặc Edge.

## Lưu ý
- Giọng đọc của trình duyệt chỉ để nghe thử, không ghi được vào video.
- API key FPT.AI của mỗi người chỉ lưu trong trình duyệt của chính người đó.
- Mã QR trong video được tạo bằng thư viện [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT) nhúng sẵn trong file.
