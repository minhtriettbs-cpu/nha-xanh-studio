# Nhà Xanh Studio: hướng dẫn nhanh

Mở `index.html` bằng **Chrome** hoặc **Edge** bản mới. Không cần cài đặt. Ảnh và video của bạn không bị tải lên đâu cả.

1. **① Tư liệu:** kéo thả ảnh hoặc video tự quay, hoặc dán link trực tiếp tới file `.jpg` / `.mp4`.
2. **② Thông tin dự án:** dán link website (nếu bị chặn thì copy nội dung trang rồi dán vào ô văn bản) và bấm **✨ Tự trích thông tin**. Kiểm tra lại tên, vị trí, diện tích, giá, hotline và tiện ích.
3. **③ Ý tưởng:** bấm **🎲 Ý tưởng mới**. Có 16 ý tưởng, ví dụ: Một ngày xanh, Bản tin thời tiết xanh, Đếm ngược lý do, Thư gửi chủ nhà tương lai, Hành trình chiếc lá, Vlog, Hỏi nhanh đáp gọn, Sau giờ tan làm, Bộ sưu tập màu xanh, Công thức nấu tổ ấm, Hai mùa Sài Gòn, Playlist cuộc sống, Phim tài liệu thiên nhiên, Gameshow đố vui, Hẹn hò cùng tổ ấm, Truy tìm kho báu xanh. Công cụ nhớ những ý tưởng và câu thoại đã dùng nên lần sau sẽ ra nội dung khác. Bạn có thể sửa từng câu, hoặc dùng prompt AI có sẵn.
   - Nếu ô **Kết nối vị trí** ở tab ② có dữ liệu (mỗi dòng `Địa điểm – thời gian`), video sẽ có thêm cảnh bản đồ kết nối.
   - Mỗi cảnh có nút ⬆ ⬇ để đổi thứ tự, ⧉ để nhân bản, 🗑 để xóa. Nút **➕ Thêm cảnh** nằm dưới danh sách.
   - **💾 Lưu dự án** tải về một file `.json`. Lần sau bấm **📂 Mở dự án** rồi kéo thả lại ảnh và video. Công cụ tự gắn tư liệu vào đúng cảnh theo tên file. Giọng đọc đã thu không được lưu.
4. **④ Giọng đọc:** giọng trình duyệt chỉ để nghe thử. Video xuất ra cần một trong các cách sau:
   - FPT.AI (giọng `lannhi` hoặc `linhsan`, nữ miền Nam): nhập API key, rồi bấm **🤖 Tạo giọng cho tất cả**.
   - 🎙 Thu âm từng cảnh bằng micro.
   - 📁 Tải lên file MP3 của từng cảnh, hoặc một file cho cả video.
5. **⑤ Phong cách:** chọn kiểu phụ đề, nhịp dựng, phong cách nhạc. Ở mục **Thương hiệu và ưu đãi**, tải logo lên, dán link cho mã QR (website, Zalo) và gõ nội dung sticker ưu đãi.
6. **Xuất:** ngoài **🎬 Xuất video**, còn có **🖼 Ảnh bìa** và **🎞 Xuất nhiều bản khác ý tưởng** (2, 3 hoặc 5 video khác nhau trong một lần bấm, hợp để chạy thử quảng cáo). Trước khi xuất, chọn khung 9:16, 16:9, 1:1 hoặc 4:5, chọn bảng màu và nhạc (tự sáng tác mỗi lần một giai điệu, không lo bản quyền), rồi bấm **🎬 Xuất video**. Video dựng theo thời gian thực, nên giữ tab mở. Chrome và Edge xuất MP4, trình duyệt khác xuất WebM.

**Lỗi thường gặp**
- Link ảnh hoặc website báo lỗi CORS: website đó chặn đọc từ trình duyệt. Hãy tải file về rồi kéo thả vào.
- FPT.AI báo lỗi CORS hoặc mạng: tạo file MP3 trên trang FPT.AI rồi dùng nút 📁.
- File WebM không tua được: đổi sang MP4 bằng HandBrake hoặc lệnh `ffmpeg -i in.webm -c:v libx264 -c:a aac out.mp4`.
