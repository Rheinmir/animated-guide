# Premium Utilitarian Minimalism (Editorial UI)

> Skill: `minimalist-ui` — trigger khi muốn giao diện "clean editorial-style", "minimalist", "document-style" kiểu Notion/workspace platform cao cấp. Invoke: `/minimalist-ui` hoặc mô tả "warm monochrome, flat bento grid, không gradient".

## Tinh thần thiết kế

Giao diện ultra-minimalist kiểu "tài liệu" (document-style), tương tự các workspace platform hàng đầu. Cảm giác editorial — sạch, phẳng, nhiều whitespace, dựa vào contrast typography thay vì màu sắc. Màu là "tài nguyên khan hiếm", chỉ dùng cho ngữ nghĩa hoặc accent rất nhẹ.

Phù hợp cho: docs, workspace tool, SaaS landing kiểu tinh gọn, sản phẩm muốn cảm giác cao cấp – uncluttered, chủ động từ chối trend SaaS generic.

## Đặc trưng cốt lõi

### Màu sắc / palette (Warm Monochrome + Spot Pastels)
- Canvas/background: trắng thuần `#FFFFFF` hoặc warm bone `#F7F6F3` / `#FBFBFA`
- Surface (cards): `#FFFFFF` hoặc `#F9F9F8`
- Border/divider: ultra-light gray `#EAEAEA` hoặc `rgba(0,0,0,0.06)` — mọi card/divider phải đúng `1px solid #EAEAEA`
- Body text: KHÔNG bao giờ đen tuyệt đối `#000000` — dùng off-black `#111111` / `#2F3437`; secondary text `#787774`
- Accent: chỉ pastel washed-out cho tags/inline code/icon background:
  - Pale Red `#FDEBEC` (text `#9F2F2D`) · Pale Blue `#E1F3FE` (text `#1F6C9F`)
  - Pale Green `#EDF3EC` (text `#346538`) · Pale Yellow `#FBF3DB` (text `#956400`)

### Typography
- Sans-serif (body, UI, button): `SF Pro Display`, `Geist Sans`, `Helvetica Neue`, `Switzer`
- Editorial Serif (hero heading, quote): `Lyon Text`, `Newsreader`, `Playfair Display`, `Instrument Serif` — tracking chặt `-0.02em` đến `-0.04em`, line-height `1.1`
- Monospace (code, keystroke, metadata): `Geist Mono`, `SF Mono`, `JetBrains Mono`
- Body: line-height `1.6`; contrast typography cực đoan để tạo cảm giác editorial

### Layout / grid
- Macro-whitespace trước tiên: padding dọc giữa section rất lớn (`py-24`/`py-32`)
- Content typography giới hạn `max-w-4xl` hoặc `max-w-5xl`
- Bento grid bất đối xứng (asymmetrical CSS Grid); card border-radius crisp `8px`–`12px` max, padding trong `24px`–`40px`
- FAQ/accordion: bỏ hết box, chỉ ngăn bằng `border-bottom: 1px solid #EAEAEA`, icon toggle `+`/`-`
- Faux-OS window chrome khi mock software: top bar trắng + 3 chấm tròn xám nhạt kiểu macOS

### Shadow / depth / hiệu ứng bề mặt
- Ultra-flat: shadow gần như không tồn tại, hoặc custom ultra-diffuse opacity < 0.05
- Depth tạo bằng: ảnh nền opacity rất thấp, radial light spot warm (`opacity: 0.03`), pattern line hình học tối giản — section không được trống trơn phẳng lì
- Button CTA: nền `#111111`, chữ trắng, radius `4-6px`, KHÔNG box-shadow
- Tags/badges: pill (`border-radius: 9999px`), `text-xs`, uppercase, tracking `0.05em`, nền pastel
- Keystroke: `<kbd>` với border `#EAEAEA`, radius 4px, nền `#F7F6F3`, font mono
- Icon: Phosphor Icons (Bold/Fill) hoặc Radix UI Icons — stroke dày hơn, đồng nhất
- Ảnh: desaturated tone ấm, overlay grain `opacity: 0.04`; placeholder `https://picsum.photos/seed/{context}/1200/800`

### Motion / animation
- Triết lý: motion "vô hình" — có mặt nhưng không gây chú ý
- Scroll entry: fade-in `translateY(12px)` + `opacity: 0` → resolve trong `600ms` với `cubic-bezier(0.16, 1, 0.3, 1)`, dùng `IntersectionObserver` (không bao giờ `window.addEventListener('scroll')`)
- Hover card: shadow chuyển từ `0 0 0` → `0 2px 8px rgba(0,0,0,0.04)` trong `200ms`; button `:active` → `scale(0.98)`
- Stagger reveal: `animation-delay: calc(var(--index) * 80ms)` cho list/grid
- Ambient (tuỳ chọn): 1 blob radial gradient trôi rất chậm (`20s+`, opacity `0.02-0.04`) trên layer `position: fixed; pointer-events: none`
- Performance: chỉ animate `transform` + `opacity`

## Quy tắc CẤM (anti-patterns)
- KHÔNG dùng font Inter, Roboto, Open Sans
- KHÔNG dùng icon thin-line generic: Lucide, Feather, Heroicons chuẩn
- KHÔNG dùng `shadow-md/lg/xl` mặc định của Tailwind
- KHÔNG nền màu primary cho element/section lớn (không hero xanh/đỏ chói)
- KHÔNG gradient, neon, 3D glassmorphism (trừ blur nhẹ ở navbar)
- KHÔNG `rounded-full` cho container/card/button chính lớn
- KHÔNG emoji ở bất kỳ đâu (code, markup, heading, alt text)
- KHÔNG placeholder generic: "John Doe", "Acme Corp", "Lorem Ipsum"
- KHÔNG cliché AI copywriting: "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve"

## Khi nào dùng / không dùng
- Dùng: workspace/docs platform, sản phẩm muốn cảm giác editorial cao cấp – tinh gọn, landing page tối giản từ chối trend SaaS generic
- Không dùng: khi cần dark mode dày đặc dữ liệu (xem `industrial-brutalist-ui`), hoặc cần cảm giác cinematic/haptic depth nhiều lớp (xem `high-end-visual-design`)
- Ghi chú vận hành: skill yêu cầu sau khi hoàn thành phải ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
