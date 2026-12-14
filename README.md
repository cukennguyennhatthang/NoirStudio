<div align="center">

<img src="./logo.PNG" alt="NoirStudio Logo" width="180" />

# NoirStudio

**Trạm Sáng Tạo Đa Năng Toàn Diện — All-in-One Web Studio**  
*Một phần của hệ sinh thái **NoirSuite** bởi **NNTW***

[![Single File](https://img.shields.io/badge/Architecture-Single--File%20HTML-000000?style=flat-square&logo=html5&logoColor=white)](#)
[![Client-Side](https://img.shields.io/badge/Processing-100%25%20Client--Side-111111?style=flat-square)](#)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20CDN-1a1a1a?style=flat-square)](#)
[![Languages](https://img.shields.io/badge/Languages-8%20Built--in-222222?style=flat-square)](#)
[![UI](https://img.shields.io/badge/Design-Liquid%20Glass-333333?style=flat-square)](#)

</div>

---

## Giới thiệu

**NoirStudio** là ứng dụng web chỉnh sửa đa phương tiện và lập trình **tất cả trong một**, được đóng gói trọn vẹn trong **một tệp HTML duy nhất**. Không cần cài đặt phần mềm nặng máy, không cần tải thư viện ngoài (Zero CDN) và không gửi dữ liệu lên máy chủ — mọi thao tác xử lý âm thanh, dựng video, viết mã nguồn và quản lý phiên bản Git đều chạy trực tiếp trên trình duyệt với quyền riêng tư tuyệt đối.

Thiết kế theo ngôn ngữ **NoirSuite Liquid Glass** tối giản, độ tương phản cao trên nền OLED đen sâu (`#000000`), tối ưu trải nghiệm mượt mà trên cả máy tính lẫn thiết bị di động (Mobile-First).

---

## Tính năng cốt lõi

### 1. Audio Studio
- Hiển thị **sóng âm tương tác** trực quan, hỗ trợ kéo chọn điểm cắt **In / Out**.
- Hiệu ứng **viền phát sáng theo Bass** thời gian thực.
- Tùy chỉnh tốc độ phát (Speed/Pitch), âm lượng, **EQ 3 băng tần**, Fade In / Fade Out.
- Tích hợp sẵn các preset phổ biến (**Slowed**, **Sped Up**, **Bass Boost**...) và trình **tạo nhạc mẫu** để thử nghiệm tức thì.
- Xuất tệp âm thanh **WAV** trực tiếp từ trình duyệt.

### 2. Video Studio
- Bộ dựng **compositor thời gian thực** trên nền Canvas.
- Cắt đoạn video, xoay/lật khung hình, chỉnh màu và áp dụng các **Noir Presets**.
- Chèn chữ trực tiếp lên khung hình video.
- Tích hợp trình **tạo video mẫu**, chụp ảnh khung hình (**PNG**) và xuất video **WebM**.

### 3. Code, HTML, Markdown & Mini Git Studio
- Quản lý đa tệp trực tiếp trong không gian làm việc, hỗ trợ kéo-thả tệp tự động phân loại.
- Trình soạn thảo hỗ trợ số dòng, Tìm & Thay thế nhanh.
- **Live Preview** tức thì cho **HTML** (tự động nhúng CSS/JS liên kết) và **Markdown**.
- **Mini Git cục bộ**: tạo bản lưu (Commit snapshot), xem so sánh thay đổi trực quan (**Diff Viewer**) và khôi phục phiên bản cũ (**Checkout**).

### 4. Giao diện & Trải nghiệm
- **NoirSuite Liquid Glass**: Hiệu ứng kính mờ `blur(32px) saturate(180%)` với viền specular 1px sắc nét.
- **Fullscreen Stage + Floating HUD**: Thanh điều hướng Pill nổi, Dock nổi ở đáy màn hình, **Control Center** nổi bên phải (tự chuyển thành **Bottom-Sheet** trên điện thoại).
- **Chế độ hiển thị**: Chuyển đổi linh hoạt **Dark (OLED) / Light / Auto** và **Zen Mode (`H`)** ẩn toàn bộ thanh công cụ.
- **Đa ngôn ngữ tức thì (8 ngôn ngữ)**: Tiếng Việt (mặc định), English, 日本語, 한국어, 中文, Français, Español, Deutsch.

---

## Bắt đầu nhanh

Vì toàn bộ ứng dụng nằm gọn trong một tệp HTML độc lập không phụ thuộc CDN, bạn có thể chạy ngay lập tức:

1. Tải tệp `index.html` (hoặc `omni_studio.html`) từ kho lưu trữ về máy.
2. Nhấp đúp để mở trực tiếp bằng bất kỳ trình duyệt hiện đại nào (**Chrome**, **Edge**, **Safari**, **Firefox**).

Hoặc triển khai trực tiếp qua **GitHub Pages** / máy chủ cục bộ:

```bash
# Clone kho lưu trữ
git clone https://github.com/<your-username>/NoirStudio.git
cd NoirStudio

# Mở nhanh bằng local server (tùy chọn)
npx serve .
```

---

## Phím tắt

| Phím tắt | Chức năng |
| :--- | :--- |
| `1` – `4` | Chuyển nhanh giữa **Giới thiệu**, **Audio**, **Video**, **Code & Git** |
| `Space` | Phát / Tạm dừng trong Audio & Video Studio |
| `H` | Bật / Tắt **Zen Mode** (ẩn toàn bộ HUD & Dock) |
| `T` | Chuyển đổi chế độ giao diện (**Dark / Light / Auto**) |
| `B` | Mở hộp thoại **Góp ý & Liên hệ** |
| `Ctrl + S` / `⌘ + S` | Lưu nhanh & Commit tệp đang chỉnh sửa trong Code Studio |

---

## Công nghệ sử dụng

- **Core**: Vanilla HTML5, CSS3 (Glassmorphism / Liquid Glass), JavaScript (ES6+)
- **Audio Engine**: Web Audio API, OfflineAudioContext (xuất WAV thuần trình duyệt)
- **Video Engine**: HTML5 Canvas 2D Compositor, MediaRecorder API (xuất WebM / PNG)
- **Brand Identity**: Favicon SVG tối giản nhúng trực tiếp kèm tự động kết xuất PNG 180×180 (Apple Touch Icon)

---

## Hệ sinh thái NoirSuite

**NoirStudio** là thành viên trong hệ sinh thái ứng dụng web tối giản **NoirSuite** phát triển bởi **NNTW**:

- **NoirLight** — Đèn studio màn hình toàn diện với dải nhiệt màu và hiệu ứng ánh sáng thời gian thực.
- **NoirFlash** — Bảng điều khiển ánh sáng & flash Liquid Glass tối giản.
- **NoirBass** — Không gian trải nghiệm và tinh chỉnh âm trầm chuyên sâu.
- **NoirStudio** — Trạm sáng tạo đa năng cho Audio, Video, Code & Mini Git.

---

## Liên hệ & Góp ý

Mọi ý kiến đóng góp, báo lỗi hoặc đề xuất tính năng mới vui lòng liên hệ trực tiếp:

- **Tác giả**: NNTW · NoirSuite Creator
- **Email**: [noirsuite@hotmail.com](mailto:noirsuite@hotmail.com)
- **TikTok**: [@nnt.nw](https://www.tiktok.com/@nnt.nw)

---

<div align="center">
  <sub>Crafted with precision by <strong>NNTW</strong> · <strong>NoirSuite Ecosystem</strong></sub>
</div>
