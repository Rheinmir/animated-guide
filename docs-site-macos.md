# macOS Docs Site (Glassmorphism Documentation)

> Skill: `docs-site-macos` — trigger khi user muốn docs site / landing / showcase / guide / feature overview, nhất là khi nói "clean", "modern", "Apple-like", "macOS style", "glass", "frosted", "animated diagrams", "single HTML file", hoặc có nhiều file markdown muốn render thành 1 trang HTML cohesive. Nói "6 file"/tách trang → 1 HTML per wiki file (index.html + N topic files).

## Tinh thần thiết kế

Documentation site single-file HTML lấy cảm hứng macOS: nền tím-xám nhạt, card glassmorphism (kính mờ), window chrome traffic-light (3 chấm đỏ-vàng-xanh), SVG diagram động kéo-thả được, mỗi section một accent color riêng xoay vòng. Output là 1 file `.html` tự chứa — không JS library, không build step.

Dùng cho: docs sản phẩm, tutorial/guide, feature overview, portfolio, prototype tương tác (editable data-grid demo) — đặc biệt khi cần render nhiều file markdown wiki thành trang visual đẹp.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Base: `#f2f0f7` (purple-ish light gray); text `#0f0f12` / `#4a4a55`
- Glass: `rgba(255,255,255,.7)` + `backdrop-filter: blur(8px)`; border `rgba(255,255,255,.6)` hoặc `rgba(0,0,0,.06)`
- Section accent cycle 6 màu (index `i % 6`): 0 indigo `#6366f1` (dark `#4338ca`) · 1 emerald `#059669` (`#047857`) · 2 amber `#d97706` (`#b45309`) · 3 pink `#db2777` (`#be185d`) · 4 cyan `#0891b2` (`#0e7490`) · 5 purple `#9333ea` (`#7e22ce`)
- Mỗi section: accent cho `.tag` (nền 12% opacity), `.card h4`, bullet `›` (`.card li::before`); dark shade cho `.section-header h2`; gradient overlay `::before` ở 4% opacity
- Hero heading gradient 3 stop: `linear-gradient(135deg, #6366f1, #a855f7, #ec4899)`; nav logo gradient `linear-gradient(135deg, #6366f1, #a855f7)`
- macOS chrome: `#ff5f57` / `#ffbd2e` / `#28c840` (3 chấm 12px tròn)

### Typography
- Inter từ Google Fonts (weight 400–800); stack: `'Inter', -apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Helvetica Neue', sans-serif`
- Hero heading: `font-size: clamp(32px, 5vw, 56px)`
- SVG label: `font-size 9-11`, `font-weight 600`, `text-anchor="middle"`

### Layout / grid
- Kiến trúc trang: `<nav>` fixed (48px, `rgba(242,240,247,.82)` + `blur(24px) saturate(1.4)`, scroll spy bằng IntersectionObserver) → hero → repo-card (optional, có chrome + collapse) → N `<section id="sec-{i}">` (mỗi section: `.tag` badge "0{i+1} · Title" + h2 + p, `.diagram-box` SVG động, `.content-grid` 2 cột card, bảng so sánh optional, footer link "Chi tiết: file.md") → footer
- Section: `padding: 64px 24px 72px; max-width: 1100px; margin: 0 auto;`
- Responsive: `@media (max-width: 700px) { .content-grid { grid-template-columns: 1fr; } }`
- SVG viewBox width thống nhất 900 cho mọi diagram

### Shadow / depth / hiệu ứng bề mặt
- Glass card chuẩn: nền `rgba(255,255,255,.7)`, `blur(8px)`, border `rgba(255,255,255,.6)`, `border-radius: 16px`, `box-shadow: 0 4px 20px rgba(0,0,0,.06)`, padding 20px — áp cho `.card`, `.diagram-box`, `table`, `.repo-card`, converter mockup
- Repo card + mockup dùng macOS window header (traffic lights + url-bar)
- Section background: gradient overlay nhẹ qua `::before` pseudo-element, `pointer-events: none`

### Motion / animation
- Bộ keyframes tái dùng trong SVG `<defs><style>`: `flowArrow` (mũi tên dashed chảy), `pulse`, `float`, `glow`, `bounce`, `blink`, `orbit`, `scanLine`, `stack`
- **Diagram kéo-thả (BẮT BUỘC mọi `.diagram-box`):** node graph tương tác, không phải ảnh tĩnh — kéo từng box riêng (connector `<line>` tự re-route theo), kéo nền = pan, wheel = zoom về con trỏ, double-click/⟲ = reset, box resize dọc được; JS tự detect `<rect>` ≥ 70×30 làm node, dùng `getScreenCTM().inverse()`, auto-fit viewBox khi thả
- Collapse "Xem thêm": `max-height` transition `.35s cubic-bezier(.4,0,.2,1)` + arrow xoay 90°
- **Copy button (BẮT BUỘC mọi `pre.code-block`):** hiện khi hover, Clipboard API + fallback `execCommand`, capture `textContent` TRƯỚC khi inject button

## Quy tắc CẤM (anti-patterns)
- KHÔNG external SVG file — luôn inline SVG trong HTML
- KHÔNG dùng Unicode `☐` cho checklist — phải dùng `<input type="checkbox">` + `<label for>` thật (có CSS checklist chuẩn kèm skill)
- KHÔNG connector bằng `<path>` nếu cần follow node — chỉ `<line>` mới auto-track
- KHÔNG ghi HTML ra project root hay thư mục khác — CHỈ `llmwiki/html/`, filename bắt buộc prefix `DDMMYY-` (vd `040626-cell-formula-override.html`)
- KHÔNG `confirm()` chặn mọi edit trong prototype — modal styled chỉ dành cho hành động destructive
- KHÔNG quên auto-host: sau khi tạo file phải start server preview (`npx serve -p 8765`, báo user mở `http://localhost:8765/llmwiki/html/...`; port bận thì skip)

## Khi nào dùng / không dùng
- Dùng: docs site, guide, tutorial, showcase, feature overview "Apple-like/glass"; render nhiều markdown thành 1 trang; prototype tương tác editable grid (locale-aware number input, override amber `✦` vs cascade emerald `↻`, attribution hover, modal đúng chỗ)
- Multi-file mode: `DDMMYY-index.html` (card grid) + `DDMMYY-{slug}.html` mỗi topic, chung design system, mỗi trang accent riêng + nav liên kết chéo + SVG diagram riêng
- Không dùng: landing marketing premium kiểu agency (xem `high-end-visual-design`), giao diện editorial phẳng (xem `minimalist-ui`)
- Ghi chú vận hành: skill yêu cầu output report draft vào `llmwiki/wiki/sources/draft/DDMMYY-<ten>.md` + cập nhật wiki index/log
