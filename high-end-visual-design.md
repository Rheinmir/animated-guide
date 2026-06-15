# High-End Visual Design (Awwwards-Tier Agency)

> Skill: `high-end-visual-design` — trigger khi muốn website "đắt tiền", "agency-level", "Apple-esque / Linear-tier", chặn các default làm AI design trông rẻ/generic. Invoke: `/high-end-visual-design`. Persona: `Vanguard_UI_Architect`.

## Tinh thần thiết kế

Kỹ nghệ trải nghiệm số mức "$150k+ agency build", không chỉ là website: haptic depth (chiều sâu sờ được), nhịp không gian cinematic, micro-interaction ám ảnh chi tiết, motion mượt như vật lý thật. Có **Variance Mandate**: không bao giờ sinh ra cùng một layout/aesthetic hai lần liên tiếp — trước khi code phải "gieo xúc xắc" chọn archetype, nhưng luôn trong ngôn ngữ thiết kế elite Apple-esque/Linear-tier.

3 Vibe Archetype (chọn 1): **Ethereal Glass** (SaaS/AI/Tech — OLED black `#050505`, radial mesh gradient orb tím/ngọc phát sáng nhẹ, card vantablack `backdrop-blur-2xl`, hairline white/10, Grotesk hình học rộng); **Editorial Luxury** (Lifestyle/Real Estate/Agency — cream ấm `#FDFBF7`, sage/espresso, Variable Serif khổng lồ, noise/film-grain `opacity-[0.03]`); **Soft Structuralism** (Consumer/Health/Portfolio — nền trắng/xám bạc, Grotesk bold khổng lồ, component lơ lửng với shadow ambient cực mềm khuếch tán).

## Đặc trưng cốt lõi

### Màu sắc / palette
- Theo Vibe Archetype đã chọn: `#050505` OLED black + mesh gradient orb (Ethereal Glass); `#FDFBF7` cream + muted sage/deep espresso (Editorial Luxury); trắng/silver-grey (Soft Structuralism)
- Hairline: `ring-1 ring-black/5` hoặc `border border-white/10` — không bao giờ 1px solid gray generic

### Typography
- Giả định có font premium: `Geist`, `Clash Display`, `PP Editorial New`, `Plus Jakarta Sans`
- Heading khổng lồ (massive typography); Editorial Luxury dùng Variable Serif contrast cao; eyebrow tag trước H1/H2: pill `rounded-full px-3 py-1 text-[10px] uppercase tracking-[0.2em] font-medium`
- Icon: chỉ ultra-light, nét chính xác (Phosphor Light, Remix Line)

### Layout / grid (chọn 1 Layout Archetype)
1. **Asymmetrical Bento:** CSS Grid masonry card to nhỏ khác nhau (`col-span-8 row-span-2` cạnh stack `col-span-4`); mobile → 1 cột `gap-6`
2. **Z-Axis Cascade:** card xếp chồng vật lý, overlap nhẹ, xoay `-2deg`/`3deg`; mobile < 768px → bỏ rotation + overlap, stack dọc
3. **Editorial Split:** typography khổng lồ nửa trái, image pill/card tương tác scroll ngang nửa phải; mobile → stack dọc full-width
- Mobile Override toàn cục: dưới `768px` ép `w-full`, `px-4`, `py-8`; KHÔNG dùng `h-screen` — dùng `min-h-[100dvh]` (chống iOS Safari viewport jump)
- Macro-whitespace: gấp đôi padding thường — section `py-24` đến `py-40`

### Shadow / depth / hiệu ứng bề mặt
- **Double-Bezel (Doppelrand):** không bao giờ đặt card/ảnh phẳng trên nền. Outer shell: `bg-black/5` hoặc `bg-white/5` + `ring-1 ring-black/5` + padding `p-1.5`/`p-2` + `rounded-[2rem]`. Inner core: nền riêng + inner highlight `shadow-[inset_0_1px_1px_rgba(255,255,255,0.15)]` + radius đồng tâm `rounded-[calc(2rem-0.375rem)]`
- **Button-in-Button:** CTA là pill `rounded-full px-6 py-3`; icon mũi tên `↗` phải nằm trong vòng tròn riêng (`w-8 h-8 rounded-full bg-black/5 dark:bg-white/10`) flush mép phải — không bao giờ icon "trần" cạnh chữ
- Shadow: ambient cực mềm khuếch tán; CẤM shadow gắt tối (`shadow-md`, `rgba(0,0,0,0.3)`)
- Noise/grain: chỉ trên pseudo-element `position: fixed; pointer-events-none`

### Motion / animation
- Mọi transition mô phỏng khối lượng + spring vật lý: custom cubic-bezier, vd `transition-all duration-700 ease-[cubic-bezier(0.32,0.72,0,1)]` — CẤM `linear`/`ease-in-out`
- **Fluid Island Nav:** navbar = pill kính nổi tách khỏi mép trên (`mt-6 mx-auto w-max rounded-full`); hamburger morph mượt thành 'X' (`rotate-45`/`-rotate-45`); menu mở thành overlay full màn `backdrop-blur-3xl bg-black/80`; link stagger reveal (`translate-y-12 opacity-0` → resolve, delay 100/150/200ms)
- **Magnetic button hover:** `active:scale-[0.98]` giả lập nhấn vật lý; icon circle bên trong `group-hover:translate-x-1 group-hover:-translate-y-[1px]` + `scale-105`
- **Scroll entry:** không element nào xuất hiện tĩnh — fade-up nặng `translate-y-16 blur-md opacity-0` → resolve trong 800ms+, qua `IntersectionObserver`/Framer Motion `whileInView`
- Performance guardrails: chỉ animate `transform`+`opacity`; `backdrop-blur` chỉ trên fixed/sticky element (không bao giờ trên scrolling container); z-index kỷ luật (không `z-[9999]` tuỳ tiện)

## Quy tắc CẤM ("Absolute Zero" — vi phạm = fail ngay)
- Font cấm: Inter, Roboto, Arial, Open Sans, Helvetica
- Icon cấm: Lucide nét dày chuẩn, FontAwesome, Material Icons
- Border 1px solid gray generic; drop shadow gắt tối
- Sticky navbar dán sát mép trên edge-to-edge; grid 3 cột đối xứng kiểu Bootstrap không whitespace
- Transition `linear`/`ease-in-out`; đổi state tức thì không interpolation
- `window.addEventListener('scroll')` cho scroll reveal (giết performance mobile)
- Animate `top/left/width/height`; blur trên content scroll

## Khi nào dùng / không dùng
- Dùng: landing page/website premium muốn cảm giác agency cao cấp, SaaS/AI (Ethereal Glass), lifestyle/bất động sản (Editorial Luxury), consumer/health/portfolio (Soft Structuralism)
- Không dùng: docs site chức năng (xem `docs-site-macos`), giao diện tối giản phẳng kiểu document (xem `minimalist-ui`), dashboard dữ liệu thô (xem `industrial-brutalist-ui`)
- Có pre-output checklist 11 mục — tiêu chí cuối: tổng thể đọc ra "$150k agency build", không phải "template với font đẹp"
- Ghi chú vận hành: skill yêu cầu sau khi hoàn thành phải ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
