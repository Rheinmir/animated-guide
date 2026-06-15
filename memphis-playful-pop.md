# Memphis Playful Pop (Postmodern Geometric / Sottsass-Revival)

> Trigger khi muốn brand "vui tươi/trẻ trung", "geometric pop", "playful consumer/startup", "80s Memphis revival", màu rực + shape hình học + squiggle. Invoke: `/memphis-playful-pop`. Persona: `Pop_Geometer`.

## Tinh thần thiết kế

Postmodern, vui, dám "phá good taste" — di sản nhóm Memphis của Ettore Sottsass (Milan, 1980) chống lại "form follows function" lạnh lùng: tạo phản ứng cảm xúc bằng màu rực chọi nhau, hình học cơ bản (tam giác, tròn, zigzag), squiggle, sọc đen-trắng, terrazzo. Năng lượng trẻ trung, friendly, hơi kitsch có duyên. Bản 2026 "modern Memphis" mềm và tinh tế hơn: giữ color/shape/play nhưng cân bằng để không rối. Variance Mandate: gieo xúc xắc chọn archetype, nhưng luôn "playful có kiểm soát", không thành mớ hỗn độn trẻ con.

3 Vibe Archetype (chọn 1):
- **Primary Pop** (startup/app/consumer tech vui) — nền trắng/kem, shape primary rực (pink/yellow/blue) rải có nhịp, squiggle + chấm bi, font geometric bo tròn friendly.
- **Terrazzo Soft** (F&B/kids/education/creative studio) — nền pastel kem, terrazzo speckle, shape bo mềm, teal/coral/mustard muted, cảm giác craft vui mà sang.
- **Stripe & Squiggle Bold** (event/festival/brand campaign) — sọc đen-trắng + màu neon, zigzag, shape lớn táo bạo, pattern-on-pattern, năng lượng cao.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Bright & clash có chủ đích: pink `#FF5DA2`, yellow `#FFD23F`, blue `#3A86FF`, coral `#FF6B5C`, teal `#2EC4B6`, tím `#8338EC` — phối tương phản vui, KHÔNG hòa sắc nhẹ nhàng
- Sọc đen-trắng `#111`/`#FFF` làm điểm nhấn stark giữa biển màu (chữ ký Memphis)
- Bản mềm 2026: thêm muted teal/coral/mustard + pastel nền cho "sang hơn", bớt chói
- Nền thường sáng (trắng/kem/pastel) để shape rực nổi; terrazzo speckle (đốm màu rải) như texture

### Typography
- Geometric sans bo tròn, friendly, đậm — `Poppins`, `Fredoka`, `Sora`, `Hanken Grotesk`; display có thể quirky/bo cong vui
- Heading đậm tròn, vui mắt; có thể nghiêng/đặt trong shape (chữ trong vòng tròn/băng cờ)
- Mix weight tương phản vui; cho phép một display font cá tính cho tiêu đề lớn
- Eyebrow: pill màu rực bo tròn `rounded-full px-3 py-1 text-xs font-semibold`; tránh font serif trang nghiêm hay kỹ thuật lạnh

### Layout / grid
1. **Scattered Shapes Grid:** lưới ngầm + shape hình học (tròn/tam giác/zigzag/squiggle) rải "haphazard có nhịp" quanh nội dung; mobile → giảm số shape, giữ vài điểm nhấn
2. **Block Color Sections:** mỗi section một mảng màu đặc khác nhau, chuyển màu tạo nhịp vui; card bo tròn nổi nhẹ; mobile → stack giữ block màu
3. **Pattern-on-Pattern:** sọc + chấm + zigzag layer có kiểm soát làm nền/divider; mobile → đơn giản hoá pattern tránh rối
- Asymmetry vui: đặt lệch, shape phá khung nhẹ nhưng vẫn cân bằng thị giác
- Mobile Override: dưới `768px` ép `w-full px-4 py-8`, `min-h-[100dvh]`; giảm shape/pattern để giữ thoáng và đọc được

### Shadow / depth / hiệu ứng bề mặt
- Phẳng/graphic là chính: shape flat màu đặc, có thể có hard offset shadow màu vui (`shadow-[6px_6px_0_0_#111]`) cho card/button kiểu pop
- Bo góc tròn friendly `rounded-2xl`/`rounded-3xl`; shape hữu cơ/hình học bo mềm xen kẽ
- Outline đậm cho shape/illustration (kiểu pop-art); contrast shiny/matte (laminate/terrazzo cảm hứng vật liệu)
- Terrazzo/speckle texture, halftone dot cho bề mặt vui; tránh shadow ambient mềm "nghiêm túc"
- KHÔNG gloss thủy tinh sang chảnh, KHÔNG gradient mờ tinh tế — đây là flat-pop vui

### Motion / animation
- Vui, nảy, có nhịp: shape "bounce"/float nhẹ, squiggle wiggle, hover shape xoay/scale tinh nghịch (spring nảy)
- Element vào lệch nhịp vui (stagger), button nhấn `active:translate` vào hard-shadow kiểu pop
- Pattern/shape nền chuyển động nhẹ; hover đổi màu block tươi vui
- Cubic-bezier có "bounce" (vd `cubic-bezier(0.34,1.56,0.64,1)`); chỉ animate `transform`/`opacity`; giữ nhẹ để không rối/chậm
- "Playful có kiểm soát": chuyển động thêm niềm vui, không gây nhiễu nội dung

## Quy tắc CẤM ("Absolute Zero")
- Palette muted buồn tẻ / hòa sắc nhẹ nhàng nghiêm túc (Memphis cần màu rực + clash vui)
- Gloss thủy tinh sang chảnh, gradient mờ tinh tế, shadow ambient "trang nghiêm"
- Font serif trang trọng / kỹ thuật lạnh (Inter/Roboto khô) cho display chính (cần geometric bo tròn friendly)
- Bố cục đối xứng cứng nhắc không shape/pattern; thiếu hẳn yếu tố hình học vui (squiggle/zigzag/chấm)
- Quá tải pattern-on-pattern đến rối mắt mất nội dung (playful CÓ kiểm soát); màu chói đến mức hại a11y contrast cho text
- Dùng cho ngành cần trang nghiêm/tin cậy nặng (luật, ngân hàng, y tế) — sai tông

## Khi nào dùng / không dùng
- Dùng: consumer app/startup vui, F&B/kids/education, event/festival/campaign, creative studio/agency trẻ, DTC brand muốn năng lượng friendly & dễ mến, landing sản phẩm vui tươi
- Không dùng: B2B/enterprise rationalist (xem `swiss-international-grid`); dashboard dữ liệu (xem `data-command-pro`); luxury trang nghiêm (xem `art-deco-luxe`); brand ấm tự nhiên calm (xem `organic-biophilic-warm`); culture/fashion biểu cảm dày (xem `editorial-maximalist`)
- Pre-output checklist: màu rực + clash có chủ đích ✓, shape hình học (tròn/tam giác/zigzag/squiggle) có nhịp ✓, sọc đen-trắng/terrazzo điểm nhấn ✓, font geometric bo tròn friendly ✓, motion nảy vui có kiểm soát ✓, vẫn thoáng + đọc được + đủ contrast ✓ — đọc ra "pop vui có gu", không phải "rối loè loẹt trẻ con"
- Ghi chú vận hành: sau khi hoàn thành ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
