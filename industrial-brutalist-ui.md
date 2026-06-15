# Industrial Brutalism & Tactical Telemetry UI

> Skill: `industrial-brutalist-ui` — trigger khi muốn giao diện "raw mechanical", "brutalist", "Swiss print", "military terminal", "declassified blueprint". Invoke: `/industrial-brutalist-ui`.

## Tinh thần thiết kế

Giao diện "thô cơ khí" hợp nhất Swiss Typographic print thập niên 1960 (manual máy móc công nghiệp, blueprint) với terminal quân sự/aerospace retro-futuristic (mainframe, HUD). Mục tiêu: dự án cảm giác functionality thô, độ chính xác cơ khí, mật độ dữ liệu cao — chủ động vứt bỏ pattern UI consumer thông thường. Typography là hạ tầng cấu trúc lẫn trang trí chính; hình ảnh là thứ yếu.

Có 2 archetype — **chọn MỘT cho mỗi project, không trộn**: (1) **Swiss Industrial Print** — light mode giấy newsprint, sans-serif nặng monolithic, grid kẻ đường nhìn thấy, số/chữ khổng lồ tràn viewport, đỏ làm alert; (2) **Tactical Telemetry / CRT Terminal** — dark mode độc quyền, bảng dữ liệu dày đặc, monospace thống trị, ASCII framing, phosphor glow + scanlines.

## Đặc trưng cốt lõi

### Màu sắc / palette (chọn 1 substrate, dùng nhất quán)
- **Swiss Print (Light):** nền `#F4F4F0` / `#EAE8E3` (giấy tài liệu matte); chữ `#050505`–`#111111` (carbon ink); accent DUY NHẤT `#E61919` / `#FF2A2A` (Aviation/Hazard Red) — cho strike-through, đường chia dày, data highlight quan trọng
- **Tactical Telemetry (Dark):** nền `#0A0A0A` / `#121212` (CRT tắt — tránh `#000000` thuần); chữ `#EAEAEA` (white phosphor); accent đỏ y hệt trên; Terminal Green `#4AF626` tuỳ chọn — CHỈ cho đúng 1 element (1 status indicator/1 readout), không bao giờ làm màu text chung, không có lý do rõ thì bỏ

### Typography (3 tầng, variance cực đoan về scale/weight/spacing)
- **Macro (header cấu trúc):** Neo-Grotesque nặng — Neue Haas Grotesk (Black), Inter (Extra Bold/Black), Archivo Black, Roboto Flex (Heavy), Monument Extended. Scale khổng lồ fluid `clamp(4rem, 10vw, 15rem)`; tracking âm `-0.03em`–`-0.06em`; line-height nén `0.85`–`0.95`; UPPERCASE tuyệt đối
- **Micro (data/telemetry):** Monospace — JetBrains Mono, IBM Plex Mono, Space Mono, VT323, Courier Prime. Cỡ cố định nhỏ `10px`–`14px`; tracking rộng `0.05em`–`0.1em`; UPPERCASE; cho mọi metadata, nav, unit ID, toạ độ
- **Textural (phá cách):** Serif contrast cao — Playfair Display, EB Garamond, Times New Roman. Dùng cực hiếm, bắt buộc qua post-processing (halftone, 1-bit dithering) để phá độ hoàn hảo vector

### Layout / grid
- Blueprint Grid: CSS Grid nghiêm ngặt, element neo chính xác vào track/giao điểm — không float
- Compartmentalization nhìn thấy: border solid `1px`/`2px` chia vùng thông tin; `<hr>` tràn full width
- Trick: `display: grid; gap: 1px;` + nền parent/child tương phản → đường chia mảnh hoàn hảo không cần border
- Bimodal density: dao động giữa cụm data monospace nén chặt và khoảng trống tính toán khổng lồ ôm macro-typography
- Geometry: TỪ CHỐI tuyệt đối `border-radius` — mọi góc 90 độ
- DOM semantic kỹ thuật: `<data>`, `<samp>`, `<kbd>`, `<output>`, `<dl>`

### Shadow / depth / hiệu ứng bề mặt
- Gradient, soft drop shadow, translucency hiện đại: CẤM tuyệt đối
- Depth tạo bằng analog degradation giả lập (CSS/SVG filter):
  - Halftone & 1-bit dithering: chuyển ảnh/serif lớn thành dot-matrix (`mix-blend-mode: multiply` + SVG radial dot pattern)
  - CRT scanlines: `repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.1) 2px, rgba(0,0,0,0.1) 4px)`
  - Mechanical noise: SVG static/noise filter low-opacity toàn cục trên DOM root
- Symbology thay UI thường: ASCII framing `[ DELIVERY SYSTEMS ]`, `< RE-IND >`, `>>>`, `///`; ký hiệu `®` `©` `™` làm element hình học; crosshair `+` tại giao điểm grid; barcode dọc; sọc cảnh báo ngang dày; chuỗi random `REV 2.6`, `UNIT / D-01`

### Motion / animation
(skill không quy định — không có mục motion riêng; hiệu ứng động duy nhất ngầm định là texture giả lập như scanline/noise)

## Quy tắc CẤM (anti-patterns)
- KHÔNG trộn 2 archetype (Swiss Print vs Telemetry) trong cùng 1 interface
- KHÔNG trộn substrate light và dark trong cùng project
- KHÔNG gradient, soft drop shadow, translucency hiện đại
- KHÔNG `border-radius` — mọi góc phải vuông 90°
- KHÔNG dùng Terminal Green làm màu chữ chung; chỉ 1 element duy nhất hoặc bỏ hẳn
- KHÔNG accent màu nào khác ngoài đỏ Aviation/Hazard
- KHÔNG pattern UI consumer thông thường, không web padding kiểu thường — phải compartmentalize nhìn thấy được

## Khi nào dùng / không dùng
- Dùng: dashboard dày dữ liệu, portfolio, editorial site cần cảm giác "blueprint giải mật", terminal quân sự, manual công nghiệp
- Không dùng: sản phẩm consumer cần thân thiện mềm mại, SaaS thông thường, nơi cần warm minimalism (xem `minimalist-ui`) hoặc luxury cinematic (xem `high-end-visual-design`)
- Ghi chú vận hành: skill yêu cầu sau khi hoàn thành phải ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
