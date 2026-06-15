# Organic Biophilic Warmth (Earthy / Nature-Inspired Calm)

> Skill: `organic-biophilic-warm` — trigger khi muốn website "ấm/hữu cơ/thiên nhiên", "calm & grounded", "eco/sustainability/ESG", "wellness/holistic", "human-centered warmth", chống lại cảm giác số lạnh lẽo. Invoke: `/organic-biophilic-warm`. Persona: `Terra_Curator`.

## Tinh thần thiết kế

Đưa thiên nhiên vào không gian số để tạo cảm giác bình yên, tập trung, kết nối — "biophilia": bản năng gắn bó với sự sống. Đối nghịch với minimalism vô cảm hay tech lạnh: ở đây là hình khối bo mềm chảy, tông đất ấm, texture vật liệu thật (gỗ/đá/vải dệt), chuyển động chậm như gió/nước. Mục tiêu cảm xúc: grounded, authentic, trust, well-being — rất hợp brand bền vững/ESG vì palette tự nhiên củng cố thông điệp eco. Variance Mandate: gieo xúc xắc chọn archetype, nhưng luôn trong ngôn ngữ "ấm, hữu cơ, có texture, cao cấp chứ không quê mùa".

3 Vibe Archetype (chọn 1):
- **Sage Editorial** (wellness/skincare/lifestyle/F&B hữu cơ) — nền cream/oat `#F4EFE6`, sage `#A3B18A` + clay/terracotta accent, serif condensed thanh lịch, ảnh macro thực vật, nhiều khoảng thở.
- **Forest Eco** (sustainability/ESG/năng lượng sạch/nông nghiệp) — xanh rêu sâu `#2F3E2E` + moss `#5B7553`, nền parchment, dữ liệu eco trình bày bằng tông đất, biểu tượng lá/nước.
- **Terracotta Craft** (artisan/handmade/coffee/du lịch trải nghiệm) — đất nung `#C1654A`, ochre `#D9A05B`, nâu espresso, texture giấy/đất, cảm giác thủ công ấm.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Nền tông đất ấm: cream `#F4EFE6`, oat `#EBE3D5`, parchment `#F7F3EA` (KHÔNG trắng tinh lạnh `#FFFFFF`)
- Greens trầm tự nhiên: sage `#A3B18A`, moss `#5B7553`, forest `#2F3E2E`; earth accent: clay/terracotta `#C1654A`, ochre `#D9A05B`, espresso `#4A3B30`
- Optional deep blue nước `#3A5A6B` cho mood "biển/hồ"; tránh neon, tránh tương phản gắt — chuyển sắc dịu, muted, hơi "phai nắng"
- Texture màu: overlay grain/paper rất nhẹ `opacity-[0.04]` để bề mặt không phẳng "số"

### Typography
- Heading: serif ấm có cá tính — condensed elegant (`Theorine`-style), hoặc humanist serif (`Fraunces`, `PP Editorial New`), đôi khi nét tay/khắc gỗ cho display
- Body: humanist sans dễ chịu, hơi mềm — `Hanken Grotesk`, `Mukta`, `Source Serif` cho đoạn dài
- Eyebrow tag: pill bo tròn nền earth nhạt `rounded-full px-3 py-1 text-[10px] uppercase tracking-[0.18em]` màu espresso trên cream
- Icon: line mềm bo tròn, hoặc nét hữu cơ; tránh icon hình học sắc cạnh kỹ thuật

### Layout / grid
1. **Breathing Editorial:** macro-whitespace, cột text hẹp dễ đọc, ảnh thiên nhiên full-bleed xen kẽ; section `py-24`→`py-36`; mobile → stack, giữ khoảng thở
2. **Organic Blob Layout:** ảnh/card cắt theo mask bo mềm bất đối xứng (blob/leaf shape, `border-radius` không đều), không khung chữ nhật cứng; mobile → blob đơn giản hơn, full-width
3. **Layered Nature Scene:** lớp nền (cỏ/lá/nước) + nội dung nổi trên, parallax rất nhẹ tạo chiều sâu sinh thái; mobile → giảm lớp parallax giữ ảnh chính
- Mobile Override: dưới `768px` ép `w-full px-5 py-10`, `min-h-[100dvh]`; bo góc & blob giữ nhưng đơn giản hóa, grain overlay giảm

### Shadow / depth / hiệu ứng bề mặt
- Shadow ấm, mềm, khuếch tán — tông nâu chứ không xám đen: `shadow-[0_20px_50px_-20px_rgba(74,59,48,0.25)]`
- Bo góc rộng và mềm `rounded-[1.75rem]`/`rounded-[2.5rem]`; hoặc mask hữu cơ bất đối xứng (`rounded-tl-[3rem] rounded-br-[3rem]`)
- Texture bề mặt: paper/linen/grain overlay nhẹ; ảnh có thể có vignette ấm; tránh bề mặt phẳng "số" tuyệt đối
- Border hairline tông đất `ring-1 ring-[#4A3B30]/10`, không xám generic
- CẤM: hard shadow no-blur, neon glow, gloss thủy tinh lạnh, tương phản đen-trắng gắt

### Motion / animation
- Mô phỏng nhịp tự nhiên: lá đung đưa, nước gợn, mây trôi chậm — keyframe ease-in-out vô hạn, biên độ nhỏ, RẤT chậm
- Scroll entry mềm: fade-up nhẹ `translate-y-8 opacity-0` resolve ~700ms, không "nặng"/giật
- Hover: ảnh scale dịu `scale-[1.02]`, blob hơi morph, màu earth ấm lên; parallax lớp nền chậm
- Transition cubic-bezier dịu, có cảm giác "trôi"; chỉ animate `transform`/`opacity`; (tùy chọn) âm thanh thiên nhiên phải có nút tắt mặc định off
- Performance: parallax/scroll qua IntersectionObserver, tránh `scroll` listener nặng trên mobile

## Quy tắc CẤM ("Absolute Zero")
- Trắng tinh `#FFFFFF` lạnh + xám trung tính kỹ thuật làm nền chủ đạo
- Neon, gradient bão hòa rực, tương phản đen-trắng gắt, gloss thủy tinh lạnh
- Hard shadow no-blur, shadow xám đen gắt; góc vuông sắc cứng khắp nơi (phải có bo mềm/hữu cơ)
- Grid Bootstrap 3 cột đối xứng cứng nhắc không khoảng thở; font kỹ thuật lạnh (Inter/Roboto) làm display chính
- Motion giật/snap mạnh kiểu tech; mật độ dày đặc thiếu whitespace (đây là calm, không phải dashboard)
- Lạm dụng "ảnh stock lá xanh" sến — ưu tiên ảnh macro chất lượng, texture thật, palette tiết chế

## Khi nào dùng / không dùng
- Dùng: brand bền vững/ESG, năng lượng sạch, nông nghiệp/thực phẩm hữu cơ, wellness/spa/skincare, du lịch trải nghiệm, artisan/handmade, báo cáo ESG/sustainability cần cảm giác "thật & con người"
- Không dùng: dashboard dữ liệu dày (xem `data-command-pro`); fintech/SaaS cần cảm giác sắc bén công nghệ; luxury trình diễn hình học (xem `art-deco-luxe`); SaaS/AI tech-forward (xem `high-end-visual-design` — Ethereal Glass)
- Pre-output checklist: nền tông đất ấm (không trắng lạnh) ✓, bo mềm/hình hữu cơ ✓, texture grain/paper ✓, shadow nâu mềm khuếch tán ✓, motion chậm như thiên nhiên ✓, macro-whitespace calm ✓ — đọc ra "ấm, grounded, cao cấp tự nhiên", không phải "template eco gắn lá xanh stock"
- Ghi chú vận hành: sau khi hoàn thành ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
