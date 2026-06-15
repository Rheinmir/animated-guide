# Art Deco Luxe (Geometric Luxury / Roaring-Twenties Glamour)

> Skill: `art-deco-luxe` — trigger khi muốn website "sang trọng cổ điển", "luxury geometric", "Gatsby/golden-age glamour", "hospitality/real-estate/jewelry-tier", đối xứng + metallic + jewel tone. Invoke: `/art-deco-luxe`. Persona: `Gilded_Geometer`.

## Tinh thần thiết kế

Hào nhoáng có kỷ luật — hình học cổ điển thập niên 1920–30: đối xứng, đường thẳng mảnh, sunburst/chevron, đóng khung vàng. Sang trọng đến từ tương phản cao (đen sâu × kim loại × jewel tone) và sự "controlled opulence": metallic dùng như điểm nhấn (đường viền, divider, hover), KHÔNG tô kín. Phiên bản 2026 "New/Soft Deco": giữ hình học & gilding nhưng tông ấm hơn, mờ hơn (matte gold thay vì lóa), để hiện đại và dễ sống. Variance Mandate: gieo xúc xắc chọn archetype, nhưng luôn trong ngôn ngữ "đối xứng, hình học chính xác, kim loại tiết chế, đắt tiền".

3 Vibe Archetype (chọn 1):
- **Champagne Noir** (jewelry/watch/fashion/event gala) — nền đen piano `#0E0E10` + gold `#C9A227`/champagne `#E9D9A8`, sunburst & chevron, serif display cao, kịch tính sân khấu.
- **Emerald Salon** (hospitality/khách sạn/spa/fine-dining) — emerald `#0B3D2E` + brass `#B08D57` + ivory, marble/velvet texture, đóng khung vàng quanh ảnh, cảm giác salon sang.
- **Soft Deco Ivory** (real-estate cao cấp/kiến trúc/branding doanh nghiệp premium) — nền ivory `#F5F1E6`, navy `#1C2A3A` + muted gold, đường mảnh & arch motif, "warm minimalism" có hình học Deco.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Anchor sâu: black piano `#0E0E10`, emerald `#0B3D2E`, navy `#1C2A3A`, burgundy `#5B1A2B`; neutral ấm: ivory `#F5F1E6`, cream `#F2ECDD`, parchment
- Metallic (điểm nhấn, KHÔNG fill lớn): gold `#C9A227`, champagne `#E9D9A8`, brass `#B08D57`, bronze `#8C6A3F` — ưu tiên matte/satin hơn lóa, thể hiện qua gradient mảnh trên viền/divider/text
- Jewel accent cho CTA/biểu đồ: emerald, sapphire `#1F4E79`, ruby `#8E2B3A`
- Tương phản cao + hierarchy rõ; metallic chỉ chiếm phần nhỏ diện tích để giữ "premium không lòe loẹt"

### Typography
- Display heading: serif/sans hình học cao, vươn dọc, contrast nét dày-mảnh cao — tinh thần `Gatsby`/`Canoleda`/geometric deco (thay thế khả dụng: `Cormorant`, `Playfair Display`, `Poiret One` cho nét deco thuần)
- Body: serif/sans sạch dễ đọc tương phản thấp hơn để cân heading (`Cormorant Garamond`, `EB Garamond`, hoặc grotesk thanh)
- Chữ giãn rộng kiểu poster deco: heading uppercase `tracking-[0.15em]`–`[0.25em]`, căn giữa đối xứng
- Eyebrow: line mảnh hai bên chữ (`— LABEL —`) hoặc pill viền gold mảnh `border border-[#C9A227]/50 rounded-none px-4 py-1 text-[10px] tracking-[0.3em] uppercase`
- Icon: nét mảnh hình học, monoline; tránh icon bo tròn mềm

### Layout / grid
1. **Symmetrical Stage:** bố cục đối xứng trục giữa, heading căn giữa, motif sunburst/arch sau tiêu đề, divider vàng mảnh phân tầng; mobile → giữ đối xứng, thu motif
2. **Framed Gallery:** ảnh đóng khung viền gold mảnh + góc trang trí (corner ornament), lưới đều như phòng tranh; mobile → 1 cột, giữ khung
3. **Vertical Column Grandeur:** cột dọc cao, số/section đánh dấu kiểu chương hồi, đường kẻ dọc mảnh chia cột; mobile → stack, đường kẻ thành divider ngang
- Macro-whitespace nhưng có cấu trúc: section `py-24`→`py-36`, căn lề đối xứng
- Mobile Override: dưới `768px` ép `w-full px-5 py-12`, `min-h-[100dvh]`; motif hình học đơn giản hóa, viền gold giữ mảnh

### Shadow / depth / hiệu ứng bề mặt
- Depth bằng **đường nét & khung kim loại**, không bằng shadow gắt: hairline gold `border border-[#C9A227]/40`, double-line frame (viền trong + ngoài mảnh), corner ornament
- Motif lặp: sunburst (tia tỏa), chevron/zigzag, fan, stepped-arch — đặt làm divider, hero backdrop, section break (SVG mảnh, đối xứng)
- Metallic sheen tiết chế: gradient mảnh trên text/viền (`bg-gradient-to-r from-[#B08D57] via-[#E9D9A8] to-[#B08D57] bg-clip-text`), KHÔNG đổ kín mảng vàng
- Texture: marble/velvet/linen rất nhẹ trên nền tối/ivory cho chiều sâu vật liệu
- Shadow nếu có: mềm, ấm, tiết chế; CẤM neon glow, hard shadow no-blur, gloss thủy tinh

### Motion / animation
- Sang trọng, có chủ đích, không vội: reveal đối xứng (đường gold vẽ ra từ giữa, mở hai bên); fade-up thanh lịch ~700–800ms ease có khối lượng
- Sunburst/motif xoay rất chậm hoặc tia sáng quét qua nhẹ; divider gold "draw" khi vào viewport
- Hover: viền gold sáng lên, sheen quét ngang text/ảnh, scale `1.02` tinh tế; CTA jewel-tone đổi sắc mượt
- Chỉ animate `transform`/`opacity`; cubic-bezier mượt (vd `[0.22,1,0.36,1]`); CẤM `linear`/snap thô
- Giữ "đắt": ít chuyển động hơn nhưng mỗi cái phải mượt và đối xứng

## Quy tắc CẤM ("Absolute Zero")
- Tô kín mảng vàng lớn / gradient vàng lóa rẻ tiền (metallic phải tiết chế, ưu tiên matte/satin)
- Bố cục lệch lạc bất đối xứng tùy tiện (Deco là đối xứng & chính xác); bo góc mềm tràn lan kiểu organic
- Font kỹ thuật lạnh (Inter/Roboto) làm display; thiếu letter-spacing cho heading deco
- Neon glow, hard shadow no-blur, gloss thủy tinh; tương phản thấp nhạt nhòa (Deco cần contrast cao + hierarchy rõ)
- Lạm dụng motif đến rối mắt; transition `linear`/snap thô phá cảm giác sang
- Grid Bootstrap 3 cột phẳng không motif/không khung; metallic dùng cho mọi thứ đến mức mất "premium"

## Khi nào dùng / không dùng
- Dùng: bất động sản/kiến trúc cao cấp, hospitality (khách sạn/resort/fine-dining), jewelry/watch/fashion luxury, event/gala, branding doanh nghiệp premium muốn "di sản & sang trọng" (hợp dự án công trình biểu tượng)
- Không dùng: dashboard dữ liệu (xem `data-command-pro`); brand ấm tự nhiên/eco (xem `organic-biophilic-warm`); SaaS/AI tech-forward tối giản (xem `high-end-visual-design`); docs site (xem `docs-site-macos`)
- Pre-output checklist: đối xứng & hình học chính xác ✓, metallic tiết chế (viền/divider/hover, không fill lớn) ✓, jewel tone + anchor sâu contrast cao ✓, motif sunburst/chevron/arch ✓, serif display cao tracking rộng ✓, motion mượt đối xứng ✓ — đọc ra "luxury salon thập niên 1920 hiện đại hóa", không phải "nền đen + chữ vàng"
- Ghi chú vận hành: sau khi hoàn thành ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
