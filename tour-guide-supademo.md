# Tour Guide kiểu Supademo (In-App Product Tour Style)

> Skill: `tour-guide-supademo` — trigger: `/tour-guide-supademo`, "tour kiểu Supademo", "style supademo", "blinker hotspot". LƯU Ý: đây là LỚP STYLE đè lên skill `tour-guide` (component spotlight tour gốc, 0 dependency) — cơ chế đo/cuộn/step/timer nằm bên `tour-guide`, skill này chỉ quy định look & feel.

## Tinh thần thiết kế

Design language distill từ player Supademo (supademo.com, 2026-06; docs gốc không công bố hex/px chính xác — đây là recipe Tailwind/CSS quy ra dùng được ngay). Đặc trưng nhận diện: blinker hotspot pulse (chấm brand + ripple lan), tooltip card trắng bo mềm, control bar cố định với step counter + nav buttons, progress bar mảnh màu brand.

Nguyên tắc cốt lõi: brand color là 1 token duy nhất (`--tour-brand`), mọi thứ (blinker, nút Next, progress bar) ăn theo. Dùng cho onboarding tour / walkthrough trong app React/Next.js + Tailwind.

## Đặc trưng cốt lõi

### Màu sắc / palette (token-based, không hardcode hex brand)
- `--tour-brand`: màu chủ đạo duy nhất — blinker, nút Next, progress bar, autoplay bar
- Tooltip: nền trắng; dark theme `bg-slate-900 text-white`
- Counter: chữ xám nhỏ `text-xs text-slate-400`
- Theme tokens (map sang `TOUR_THEME` của tour-guide): `brand`, `theme` (`"light" | "dark"`), `showProgress`, `showNav`, `showStepCount`

### Typography
- Font tooltip **1rem cố định** — Supademo cố tình không cho chỉnh size; đừng làm chữ tooltip bé như hint
- Label nút custom được ("Tiếp", "Xong") thay vì luôn Next/Previous

### Layout / grid
- Blinker hotspot (signature): chấm tròn ~12px màu brand + vòng ripple `animate-ping` opacity ~25–30%, đặt tại tâm element cần click; hợp step mode — blinker chỉ chỗ click, tooltip giải thích bên cạnh
- Tooltip card: 3 cỡ width cố định S ≈ 200px / M ≈ 280px / L ≈ 360px — KHÔNG auto-width theo chữ; có mũi tên nhỏ chỉ vào target; padding `px-3.5 py-2.5`
- Control bar (mọi bước): hàng dưới card, layout cố định `[lối thoát] · i/n ……… [Quay lại] [Tiếp/Xong]`; trái = counter `4 / 9`; phải = Back (ghost) + Next (nền brand, `rounded-lg px-3 py-1.5`)
- Tickbox "Bỏ qua phần menu" nằm hàng riêng + `white-space: nowrap` — card 280px không nhét nổi tickbox + counter + 2 nút trên 1 hàng (sẽ overflow)
- Progress bar: thanh mảnh 2–3px màu brand chạy ngang mép trên overlay, `width = (step+1)/total*100%`, toggle được
- Autoplay timer bar: thanh 2px brand trên mép trên tooltip card (khác progress bar tổng): fill 0→100% linear đúng thời lượng (mặc định 2.5s/bước — 1.75s thực tế quá gấp); card cần `overflow:hidden` để bar ôm bo góc; hover card → bar pause (`animationPlayState:paused`), rời chuột → chạy lại từ đầu

### Shadow / depth / hiệu ứng bề mặt
- Tooltip: bo `rounded-xl` (~12px), shadow mềm `shadow-[0_4px_16px_rgba(0,0,0,0.12)]`
- Backdrop per-spot: style "Default" Supademo chỉ ring quanh element, KHÔNG dim màn hình → map sang flag `noDim?: boolean` trên TourSpot

### Motion / animation
- Tooltip vào: fade + slide-in nhẹ (`transition-all duration-200`, translate-y 4px → 0)
- Giữa các step: KHÔNG animate vị trí (nhảy thẳng), chỉ fade nội dung
- Blinker: `animate-ping` ripple liên tục
- Typewriter effect cho label: tuỳ chọn, chỉ đáng khi label dài kiểu demo

## Quy tắc CẤM / bài học thực chiến
- KHÔNG auto-open tour khi load trừ khi được yêu cầu rõ — auto-open + cache cũ/đa origin (file:// vs localhost = 2 localStorage) tạo cảm giác "tắt rồi vẫn hiện"; tour mở bằng nút trigger (`?`) là đủ; nếu buộc phải auto-open lần đầu, guard `!overlay` cả trước và sau delay
- KHÔNG auto-width tooltip theo chữ khi label dài — dùng 3 cỡ S/M/L
- KHÔNG animate vị trí tooltip giữa các step
- KHÔNG gắn listener vào input của tickbox — overlay re-render innerHTML mỗi bước; bắt bằng `change` delegation trên overlay
- KHÔNG label tickbox dài dòng — `[ ] Bỏ qua phần menu` (user feedback: ngắn gọn), và KHÔNG nhầm thành "đừng hiện tour nữa"
- Tickbox skip step trùng lặp (khung menu/sidebar/header xem 1 lần là đủ — bắt xem lại là điểm ức chế số 1): tick → hiệu lực NGAY (re-measure + nhảy về step nội dung đầu, `steps=measure(); idx=0; render()`); trang không còn step riêng → đóng tour; untick → khôi phục; persist 2 lớp `localStorage` + `window.name` (file:// có browser chặn storage), bọc try/catch
- Esc luôn đóng; click nền = bước kế (bước cuối = đóng)
- Quy ước mở rộng: style từ sản phẩm khác (Intercom, Driver.js, Stripe…) → distill thành skill riêng `tour-guide-<tên>` cùng format (token brand duy nhất, recipe copy được, không hardcode hex brand gốc, ghi nguồn + ngày distill); UX mechanic mới gửi về skill `tour-guide`, không để trong skill style

## Khi nào dùng / không dùng
- Dùng: in-app onboarding tour / product walkthrough trong React/Next.js + Tailwind muốn look Supademo (blinker pulse + tooltip card + progress); luôn dùng KÈM skill `tour-guide` làm component nền
- Không dùng: tour style sản phẩm khác (tạo skill `tour-guide-<tên>` riêng), hoặc khi cần thay đổi cơ chế tour (sửa bên `tour-guide`)
- Nguồn: Supademo docs (hotspot, HTML hotspots, workspace theme) — distill 2026-06-10
