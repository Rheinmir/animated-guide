# Editorial Maximalist (Bold Culture / Magazine-Brand Energy)

> Skill: `editorial-maximalist` — trigger khi muốn brand "ồn ào có gu", "magazine/culture/fashion energy", "oversized type + collage", "stop-the-scroll", biểu cảm cá tính mạnh. Invoke: `/editorial-maximalist`. Persona: `Maximal_Editor`.

## Tinh thần thiết kế

"Controlled chaos" — hỗn loạn được biên tập kỹ. Phản đề của minimalism: ôm sự dư thừa, lớp chồng, màu chọi, typography khổng lồ tràn khung, compositions như "trật tự trong hỗn độn". Mỗi chi tiết có chủ đích dù trông ngẫu hứng; collage cảm giác "người thật làm" (mép lộ, overlap cố ý) trong thế giới AI bóng bẩy → approachable, sáng tạo, dám mạo hiểm. Đây là brand kể chuyện bằng năng lượng thị giác. Variance Mandate: gieo xúc xắc chọn archetype, nhưng luôn có grid/biên tập ngầm bên dưới — maximalism KHÔNG phải bừa bãi, là "loud with underlying structure".

3 Vibe Archetype (chọn 1):
- **Fashion Spread** (fashion/beauty/lifestyle brand) — type khổng lồ đè ảnh, serif "wonky"/expressive + grotesk đậm, màu saturated táo bạo, kinetic lettering hero.
- **Zine Collage** (culture/music/festival/indie media) — cutout ảnh, texture giấy rách, sticker, doodle vẽ tay, mix font cố ý, lo-fi human, scrapbook digital.
- **Pop Editorial Tech** (brand sáng tạo/agency/campaign) — clean hơn nhưng vẫn loud: layered shapes, type biến thiên (variable font) phản ứng tương tác, màu high-energy stop-scroll.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Saturated & dám chọi: một bộ 3-5 màu high-energy (vd electric blue `#1F4FFF`, hot red `#FF2E2E`, acid yellow `#E8FF2E`, magenta `#FF2EA6`) + một neutral neo để "thở"
- Cho phép clash có kiểm soát: cặp màu "không nên hợp mà lại hợp"; nền có thể là một màu đặc táo bạo thay vì trắng
- Texture màu: grain, paper, halftone overlay để collage "human"; tránh palette nhạt nhẽo an toàn
- Vẫn neo bằng một hệ neutral (đen/kem) để mắt có điểm nghỉ giữa hỗn độn

### Typography
- Type là nhân vật chính, kể chuyện không chỉ để đọc: heading OVERSIZED tràn/cắt khung, mix nhiều font cố ý (serif biểu cảm "wonky" + grotesk đậm + đôi khi mono)
- Variable font phản ứng scroll/hover (weight/width đổi); kinetic lettering ở hero
- Type layer chồng ảnh, xoay nhẹ, scale tương phản cực mạnh (chữ rất to cạnh chú thích rất nhỏ)
- Eyebrow/kicker kiểu tạp chí; quote pull-out khổng lồ; số trang/section như magazine

### Layout / grid
1. **Broken Grid Collage:** lưới ngầm nhưng element "phá khung" — ảnh cutout overlap, shape chồng, type vượt mép; mobile → giảm lớp, giữ 1-2 điểm nhấn phá khung
2. **Magazine Spread:** dàn trang tạp chí — cột text + ảnh lớn + pull-quote + caption rải, nhịp visual mạnh; mobile → stack theo thứ tự biên tập
3. **Scroll-Narrative:** cuộn kể chuyện, mỗi section một "trang" đổi mood/màu/bố cục, kinetic type vào theo scroll; mobile → giữ narrative, đơn giản hoá layer
- Macro-contrast: chỗ rất dày chi tiết cạnh chỗ rất trống → tạo nhịp (không dày đều khắp)
- Mobile Override: dưới `768px` ép `w-full px-4`, `min-h-[100dvh]`; giảm overlap/rotation để giữ đọc được, ưu tiên type-hero + 1 lớp collage

### Shadow / depth / hiệu ứng bề mặt
- Depth bằng **layer & overlap**, không bằng shadow tinh tế: cutout chồng cutout, type chồng ảnh, sticker dán lên
- Texture vật liệu: paper rách, tape, halftone, grain, brush stroke — cảm giác thủ công/in ấn
- Mép lộ cố ý (cutout edge, torn edge); mix matte/shiny; có thể dùng outline chữ, blend mode (multiply/overlay) cho lớp
- Shadow nếu dùng: graphic, có chủ đích (hard hoặc colored), không "ambient an toàn"
- Tránh: bề mặt phẳng trơn vô hồn; quá sạch đến mức mất "human"

### Motion / animation
- Năng lượng là điểm nhấn: kinetic typography (chữ chạy/biến hình), variable font morph theo scroll/hover, element bay vào lệch nhịp tạo "đời sống"
- Parallax nhiều lớp (ảnh/type/shape khác tốc độ); hover làm lớp xê dịch, type "wobble" nhẹ
- Marquee/ticker chữ chạy ngang; reveal kịch tính (mask, clip-path) cho ảnh lớn
- Vẫn cubic-bezier có khối lượng; chỉ animate `transform`/`opacity`; parallax qua IntersectionObserver/scroll-timeline để giữ FPS
- "Có cấu trúc bên dưới": motion phục vụ kể chuyện, không random đến chóng mặt

## Quy tắc CẤM ("Absolute Zero")
- Maximalism = bừa bãi vô tổ chức: PHẢI có grid/biên tập ngầm, nhịp dày-trống có chủ đích
- Palette nhạt nhẽo an toàn, muted single-tone (đây là loud); một font duy nhất hiền lành cho mọi thứ
- Bề mặt phẳng trơn quá sạch mất "human"; bố cục đối xứng êm ru không phá khung
- Motion random gây chóng mặt không phục vụ narrative; transition `linear`/đổi state tức thì
- Quá tải đến mức không đọc được nội dung chính (controlled chaos, không phải noise); lạm dụng đến mất thông điệp
- Dùng cho ngành cần điềm tĩnh/tin cậy nghiêm túc (luật, y tế, fintech) — sai context

## Khi nào dùng / không dùng
- Dùng: fashion/beauty/lifestyle, music/festival/event, culture/media/zine, agency/campaign sáng tạo, portfolio cá tính, DTC brand muốn stop-the-scroll & kể chuyện mạnh
- Không dùng: B2B/enterprise cần lý tính (xem `swiss-international-grid`); dashboard dữ liệu (xem `data-command-pro`); brand ấm tự nhiên calm (xem `organic-biophilic-warm`); luxury trang nghiêm (xem `art-deco-luxe`); docs/minimalist
- Pre-output checklist: type oversized tràn/cắt khung ✓, layer/collage overlap có texture ✓, màu saturated chọi có kiểm soát ✓, grid biên tập ngầm + nhịp dày-trống ✓, kinetic/variable motion kể chuyện ✓, vẫn đọc được nội dung chính ✓ — đọc ra "trang bìa tạp chí có gu", không phải "rối mắt ngẫu nhiên"
- Ghi chú vận hành: sau khi hoàn thành ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
