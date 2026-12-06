# Repo GitHub cho video quảng bá căn hộ "xanh"

**Kết luận chung:** chưa có repo mã nguồn mở nào đáp ứng **trọn bộ** tiêu chí: video bất động sản, dựng từ ảnh, video, link và website, giọng nữ miền Nam, ý tưởng không lặp lại. Mỗi repo dưới đây giải quyết một phần. `index.html` (Nhà Xanh Studio) ghép các phần đó lại để chạy ngay trên trình duyệt.

Độ phù hợp: ★ = 1 điểm, tối đa 5.

## 1. Dựng video từ ảnh và video tự quay

| Repo | Nền tảng | Dùng để làm gì | Phù hợp |
|---|---|---|---|
| [mifi/editly](https://github.com/mifi/editly) | Node.js + ffmpeg | Dựng video từ file JSON: ảnh, video, chữ, chuyển cảnh, nhạc. Hợp nhất để làm slideshow căn hộ hàng loạt trên máy chủ. | ★★★★★ |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | React | Viết video bằng code. Hợp để làm template thương hiệu riêng. Công ty lớn phải mua giấy phép. | ★★★★ |
| [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut) | Web | Phần mềm dựng phim mã nguồn mở chạy trên web, thay thế CapCut, để chỉnh tay. Bản ổn định: opencut-app/opencut-classic. | ★★★ |
| [gl-transitions/gl-transitions](https://github.com/gl-transitions/gl-transitions) | GLSL | Hàng trăm hiệu ứng chuyển cảnh WebGL, Editly đã tích hợp sẵn. | ★★★ |
| [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) | TypeScript | Đồ họa chuyển động: bản đồ vị trí, chữ động. | ★★ |

## 2. AI viết kịch bản và dựng tự động

| Repo | Nền tảng | Dùng để làm gì | Phù hợp |
|---|---|---|---|
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | Từ một chủ đề: AI viết kịch bản, tạo giọng đọc, phụ đề, nhạc, rồi ghép video. Dùng được tư liệu tự quay. Giọng Việt qua Edge TTS (HoaiMy), không phải giọng miền Nam rõ. | ★★★★ |
| [linyqh/NarratoAI](https://github.com/linyqh/NarratoAI) | Python | AI xem video rồi viết lời bình và tự cắt ghép. Hợp với video tự quay dài. | ★★★ |
| [gyoridavid/short-video-maker](https://github.com/gyoridavid/short-video-maker) | TS + Remotion | Biến văn bản thành video ngắn qua REST API hoặc MCP. Giọng Kokoro chủ yếu tiếng Anh. | ★★★ |

## 3. Dựng và xuất video ngay trong trình duyệt (để nâng cấp công cụ HTML)

| Repo | Dùng để làm gì | Phù hợp |
|---|---|---|
| [webav-tech/WebAV](https://github.com/webav-tech/WebAV) | Dựng và xuất video bằng WebCodecs, nhanh hơn thời gian thực | ★★★ |
| [Vanilagy/mediabunny](https://github.com/Vanilagy/mediabunny) | Ghi file MP4/WebM chuẩn trong trình duyệt | ★★★ |
| [ffmpegwasm/ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) | FFmpeg trong trình duyệt: đổi WebM sang MP4, nén video | ★★★ |

## 4. Giọng đọc nữ miền Nam

| Nguồn | Ghi chú | Phù hợp |
|---|---|---|
| **FPT.AI TTS v5** (dịch vụ, không phải repo) | Có sẵn giọng **lannhi** và **linhsan**, là giọng nữ miền Nam. Đã tích hợp vào công cụ. | ★★★★★ |
| [pnnbao97/VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) | TTS tiếng Việt chạy trên máy, nhân bản giọng từ vài giây mẫu. Bản v4 mới nhất chỉ có qua API. | ★★★★ |
| [thinhlpg/vixtts-demo](https://github.com/thinhlpg/vixtts-demo) | viXTTS nhân bản giọng tiếng Việt. Chủ yếu để demo, giấy phép không cho dùng thương mại. | ★★★ |
| [nguyenthienhy/F5-TTS-Vietnamese](https://github.com/nguyenthienhy/F5-TTS-Vietnamese) | F5-TTS cho tiếng Việt, nhân bản giọng zero-shot | ★★★ |
| [rany2/edge-tts](https://github.com/rany2/edge-tts) | Giọng Microsoft miễn phí (vi-VN-HoaiMyNeural, nữ), không phải giọng miền Nam rõ | ★★ |

Với các mô hình nhân bản giọng (VieNeu, viXTTS, F5), giọng ra miền Nam hay miền Bắc **tùy vào file giọng mẫu** bạn đưa vào. Chỉ nhân bản giọng của người đã đồng ý.

## Gợi ý lộ trình
1. **Dùng ngay:** mở `index.html`, dùng FPT.AI (giọng Lan Nhi) hoặc tự thu âm.
2. **Làm hàng loạt nhiều dự án:** xuất kịch bản `.txt` và `.srt` từ công cụ, đưa vào Editly hoặc Remotion để render trên máy chủ.
3. **Giọng thương hiệu riêng:** thu 10–30 giây giọng một MC nữ miền Nam (có hợp đồng), dựng máy chủ VieNeu-TTS, rồi nối vào tab ④ qua mục "Máy chủ TTS riêng".
