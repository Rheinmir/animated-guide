# Swiss International Grid (International Typographic Style / Müller-Brockmann)

> Skill: `swiss-international-grid` — trigger khi muốn brand "hệ thống/lý tính", "type-led identity", "grid kỷ luật", "rationalist B2B/museum/transit/editorial", clarity tuyệt đối. Invoke: `/swiss-international-grid`. Persona: `Grid_Rationalist`.

## Tinh thần thiết kế

Form follows function — thông tin được trình bày khách quan, rõ ràng, không cảm tính trang trí. Đây KHÔNG phải minimalism "trống cho thoáng", mà là grid kỷ luật làm xương sống: type là cấu trúc chính, whitespace là công cụ tổ chức, bất đối xứng có chủ đích trong lưới chặt. Di sản Müller-Brockmann / Hofmann / Max Bill → đẻ ra modern design system + 8pt grid. Sang trọng đến từ sự chính xác và tiết chế, không từ hiệu ứng. Variance Mandate: gieo xúc xắc chọn archetype, nhưng luôn trong ngôn ngữ "lưới chặt, neo-grotesque, một accent, clarity trên hết".

3 Vibe Archetype (chọn 1):
- **Editorial Black/Red** (xuất bản/báo chí/agency/portfolio) — trắng tinh `#FFFFFF` + đen `#0A0A0A` + một đỏ chuẩn `#E2231A`, Helvetica/Akzidenz khổng lồ, bất đối xứng kịch tính, ảnh image-led.
- **Rationalist Tech** (premium B2B SaaS/fintech/enterprise) — nền trắng/xám hệ thống, một accent off-spec (xanh cobalt/cam), grid 12-col lộ logic, dữ liệu trình bày sạch, "Apple/Stripe-lineage".
- **Institutional Signage** (museum/transit/education/civic) — đen-trắng + accent, type như biển chỉ dẫn, hierarchy mạnh, ảnh tư liệu, cảm giác công cộng tin cậy.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Tối giản & contrast cao: trắng `#FFFFFF`, đen `#0A0A0A`, một đỏ chuẩn Swiss `#E2231A` (hoặc một accent duy nhất: cobalt `#1A4FE0`, cam `#FF5A00`)
- Hai system gray trung tính `#6B6B6B` / `#C9C9C9` cho phân cấp; KHÔNG dùng màu để "trang trí cảm xúc" — accent chỉ để nhấn/định hướng mắt
- High contrast tối đa cho legibility; tránh gradient, tránh pastel, tránh nhiều màu

### Typography
- Neo-grotesque là linh hồn: `Helvetica Now`, `Neue Haas Grotesk`, `Akzidenz-Grotesk`, `Univers` (free equivalent: `Inter`, `Archivo`)
- Type là cấu trúc: heading khổng lồ một weight, body một weight; flush-left ragged-right (căn trái, lề phải tự do) — bố cục đọc tự nhiên nhất
- Hierarchy bằng size/weight/khoảng cách, KHÔNG bằng màu hay trang trí; tracking chặt cho heading lớn
- Số/label theo grid; eyebrow đơn giản uppercase nhỏ; không font biểu cảm, không serif trang trí

### Layout / grid
1. **Asymmetric 12-col:** lưới 12 cột lộ logic, nội dung đặt bất đối xứng nhưng align tuyệt đối; baseline grid cho dọc; mobile → 4-6 col, giữ align
2. **Type-as-Image Hero:** heading cực lớn chiếm hero làm "hình", ảnh phụ trợ trong ô grid; mobile → thu type, giữ tỉ lệ
3. **Modular Editorial Spread:** dàn trang kiểu tạp chí — cột text + ảnh module + chú thích nhỏ, đường kẻ mảnh phân block; mobile → 1 cột theo thứ tự đọc
- Whitespace là cấu trúc (không phải để "cho đẹp"): khoảng trống dẫn mắt, tạo nhịp
- Mobile Override: dưới `768px` ép `w-full px-5`, `min-h-[100dvh]`; grid co cột nhưng giữ baseline + flush-left, không phá alignment

### Shadow / depth / hiệu ứng bề mặt
- Gần như phẳng có chủ đích: depth bằng **alignment, tỉ lệ, contrast**, không bằng shadow
- Đường kẻ mảnh (rule line) `1px` đen/accent làm phân tách & cấu trúc — đây là Swiss "đúng", khác border generic vì nó nằm trong hệ grid
- Ảnh đặt full-bleed trong ô grid hoặc căn mép cột; không bo góc cầu kỳ (góc vuông hoặc bo rất nhẹ)
- KHÔNG gloss, KHÔNG gradient trang trí, KHÔNG glassmorphism — bề mặt sạch tuyệt đối
- (Tùy chọn) một mảng màu accent đặc làm khối cấu trúc, không phải hiệu ứng

### Motion / animation
- Tiết chế, chính xác, có nhịp: reveal theo grid (element vào đúng cột, fade/slide ngắn ~400-600ms ease-out)
- Type lớn có thể "set" vào vị trí dứt khoát; đường kẻ "draw" theo trục; chuyển trang giữ alignment liên tục
- Hover: gạch chân accent xuất hiện, đổi màu link sang accent, dịch tinh tế — không bay nhảy
- Chỉ animate `transform`/`opacity`; cubic-bezier sạch; tránh motion phô trương phá tính khách quan
- "Less but precise": ít animation, mỗi cái phục vụ rõ chức năng

## Quy tắc CẤM ("Absolute Zero")
- Nhiều màu trang trí / pastel / gradient cảm xúc — Swiss chỉ 1 accent + neutral
- Font serif trang trí, script, hay font biểu cảm cho UI chính (phải neo-grotesque)
- Căn giữa toàn bộ text dài (Swiss là flush-left ragged-right); hierarchy bằng màu thay vì size/grid
- Bố cục lệch tùy tiện KHÔNG theo grid; whitespace ngẫu nhiên không có logic cấu trúc
- Gloss, glassmorphism, drop shadow tối, bo góc cầu kỳ, hiệu ứng phô trương
- Lưu ý phân biệt với `minimalist-ui`: Swiss KHÔNG phải "trống cho nhẹ" — nó là grid chặt + type khổng lồ + bất đối xứng có cấu trúc + accent đỏ dứt khoát

## Khi nào dùng / không dùng
- Dùng: brand identity hệ thống, agency/portfolio design, xuất bản/editorial, premium B2B SaaS/fintech rationalist, museum/transit/civic/education, bất kỳ brand cần "clarity, order, trí tuệ"
- Không dùng: brand cần ấm áp/cảm xúc/gia đình (xem `organic-biophilic-warm`); luxury trình diễn (xem `art-deco-luxe`); consumer vui tươi (xem `memphis-playful-pop`); tài liệu chức năng thuần (xem `docs-site-macos`); tối giản phẳng kiểu document (xem `minimalist-ui`)
- Pre-output checklist: grid 12-col/baseline lộ logic ✓, neo-grotesque type-led khổng lồ ✓, flush-left ragged-right ✓, 1 accent + neutral contrast cao ✓, whitespace là cấu trúc ✓, bất đối xứng có chủ đích ✓, motion tiết chế theo grid ✓ — đọc ra "Müller-Brockmann duyệt qua", không phải "trang trắng có chữ to"
- Ghi chú vận hành: sau khi hoàn thành ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
