# Data Command Pro (Bloomberg-Terminal / Analytics Console)

> Skill: `data-command-pro` — trigger khi muốn UI "dày dữ liệu chuyên nghiệp", "dashboard/analytics console", "observability/command-center", "Bloomberg-tier", "trader/SRE-grade". Invoke: `/data-command-pro`. Persona: `Telemetry_Operator`.

## Tinh thần thiết kế

Mật độ thông tin cao nhưng vẫn đọc lướt được hàng nghìn dòng không mỏi mắt — UI cho người "sống trong nó cả ngày". Không phải landing đẹp; đây là công cụ ra quyết định: ưu tiên scanability, hierarchy, density, tốc độ. Triết lý "ít trang trí, nhiều tín hiệu" — màu chỉ để mã hóa trạng thái (xanh = healthy, đỏ = critical, hổ phách = warn), không bao giờ để "cho đẹp". Số là công dân hạng nhất: căn phải, tabular figures, monospace. Variance Mandate: gieo xúc xắc chọn archetype, nhưng luôn trong ngôn ngữ "console nghiêm túc, kỷ luật tín hiệu".

3 Vibe Archetype (chọn 1):
- **Terminal Dark** (observability/DevOps/SRE/infra console) — nền gần đen `#0A0B0D`, JetBrains Mono, accent neon-green `#3DD68C` semantics "healthy", grid dày, mã trạng thái phát sáng nhẹ.
- **Trading Floor** (fintech/risk/order-book/P&L) — nền đen có chiều sâu, hổ phách `#F2A900` + đỏ/lục semantics, bảng dày monospace numerics, sparkline khắp nơi, layout quét dọc nghìn dòng.
- **Enterprise Slate Light** (SaaS analytics/ops nội bộ, theme sáng a11y) — nền slate-50 `#F8FAFC`, accent xanh dương `#2563EB` đơn sắc, card nhẹ ring hairline, dành cho người không ở dark-mode cả ngày.

## Đặc trưng cốt lõi

### Màu sắc / palette
- Dark-first: nền `#0A0B0D` / `#101317`, surface `#16191F`, surface-raised `#1C2128`; text-primary gray sáng `#E6E8EB`, text-secondary `#8B939C` (phân cấp bằng độ sáng, không bằng size)
- Semantics kỷ luật: success `#3DD68C`, warn `#F2A900`, danger `#F0506E`, info `#4C9AFF` — chỉ dùng để mã trạng thái/ngưỡng, KHÔNG decorate
- Accent thương hiệu DUY NHẤT một màu; mọi thứ khác là thang xám trung tính
- Light variant: nền `#F8FAFC`, border `#E2E8F0`, dùng cùng bộ semantics nhưng đậm hơn cho contrast

### Typography
- Số liệu/metric/bảng: monospace tabular — `JetBrains Mono`, `IBM Plex Mono`, `Geist Mono`; bật `font-variant-numeric: tabular-nums` để cột số thẳng hàng
- Nhãn/UI chrome: grotesk đặc, dễ đọc cỡ nhỏ — `Inter Tight`, `Geist`, `IBM Plex Sans` (chấp nhận grotesk neutral vì đây là tool, không phải art-direction)
- Font-size nhỏ có kỷ luật: `text-xs`/`text-[13px]` cho dày dữ liệu; weight hơi nặng hơn trên dark để bù độ mảnh
- Eyebrow/label: uppercase `tracking-[0.08em] text-[10px] text-secondary`; KPI số khổng lồ `text-4xl tabular-nums font-medium` cạnh delta nhỏ có dấu ▲▼ + màu semantic

### Layout / grid
1. **Modular Grid Tiles:** dashboard chia ô module (KPI card, chart, table, log) trên 12-col; ô kéo-thả/resize được; mobile → stack 1 cột, KPI lên trên
2. **Master-Detail Split:** sidebar list dày bên trái + panel chi tiết bên phải (order book, incident, asset); mobile → drill-down full-screen
3. **Dense Table First:** bảng là nhân vật chính — sticky header, zebra cực nhẹ, cột số căn phải, sparkline inline, row-hover highlight; mobile → ẩn cột phụ, cho phép horizontal scroll có shadow mép
- Density toggle: hỗ trợ `comfortable`/`compact` (đổi padding row `py-2` ↔ `py-1`)
- Mobile Override: dưới `768px` ép `w-full px-3`, ưu tiên KPI + 1 chart chính, table cho cuộn ngang; `min-h-[100dvh]`, không `h-screen`

### Shadow / depth / hiệu ứng bề mặt
- Depth bằng **layer độ sáng**, không bằng shadow gắt: surface → surface-raised sáng dần 1-2 bước; hairline `ring-1 ring-white/5` (dark) / `ring-1 ring-black/5` (light) phân tách module
- Card phẳng, bo nhẹ `rounded-lg`/`rounded-xl`; KHÔNG double-bezel cầu kỳ, KHÔNG gloss
- Status dot/badge nhỏ có thể glow rất nhẹ (`shadow-[0_0_8px_rgba(61,214,140,0.4)]`) chỉ cho trạng thái live/critical
- Chart: grid line mờ `opacity-10`, trục tối giản, line/area mảnh sắc; tooltip nền surface-raised + hairline
- CẤM: drop shadow tối gắt, gradient trang trí lớn, glassmorphism nặng làm chậm scroll

### Motion / animation
- Tinh tế và tức thời — đây là tool, không phải show diễn: transition `duration-150`–`200` ease-out cho hover/focus; KHÔNG fade-up nặng kiểu marketing
- Số đếm động (count-up) khi load metric; sparkline/line vẽ tiến vào nhẹ
- Live update: row mới highlight flash rồi tắt (`bg-success/10` → fade), KHÔNG nhảy layout (giữ vị trí ổn định khi data đổi)
- Skeleton shimmer cho loading; chỉ animate `transform`/`opacity`; tránh reflow khi cập nhật realtime
- Focus ring rõ ràng cho keyboard nav (tool phải bàn phím-first)

## Quy tắc CẤM ("Absolute Zero")
- Dùng màu semantic để decorate (đỏ/xanh rải cho vui mà không mang nghĩa trạng thái)
- Số liệu dùng font proportional làm cột lệch hàng (phải tabular-nums)
- Fade-up nặng / animation marketing rườm rà làm chậm thao tác; chuyển layout nhảy khi data realtime đổi
- Drop shadow tối gắt, gradient trang trí lớn, glassmorphism nặng trên scrolling container
- Quá nhiều accent màu (giới hạn 1 brand accent + bộ semantics); padding rộng phá density (đây không phải landing macro-whitespace)
- Chart 3D, hiệu ứng "đẹp" che mờ dữ liệu; chú giải/đơn vị thiếu

## Khi nào dùng / không dùng
- Dùng: dashboard analytics, observability/monitoring, fintech/trading/risk, admin console, ops nội bộ, BIM/IoT/procurement telemetry (CTD-Core), bất kỳ UI nào người dùng ở lại lâu và cần đọc nhiều số
- Không dùng: landing/marketing cần "wow" cảm xúc (xem `high-end-visual-design`); brand kể chuyện ấm áp (xem `organic-biophilic-warm`); trang luxury trình diễn (xem `art-deco-luxe`); docs site (xem `docs-site-macos`)
- Pre-output checklist: density cao + scanability tốt ✓, số tabular-nums căn phải ✓, màu chỉ mã trạng thái ✓, 1 brand accent + semantics ✓, depth bằng layer sáng không shadow gắt ✓, realtime không nhảy layout ✓, keyboard nav + focus ring ✓ — đọc ra "console của dân chuyên", không phải "landing gắn vài cái chart"
- Ghi chú vận hành: sau khi hoàn thành ghi output report draft vào `llmwiki/wiki/draft/uiux/DDMMYY-<ten>.md` + cập nhật wiki index/log
