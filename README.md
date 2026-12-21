# K Studio

Repo của K Studio, web giới thiệu studio thiết kế UI/UX và mỹ thuật số, có bản PC (1920 px) và mobile web (390 px). Hiện có design token: các biến thiết kế lấy từ bộ biến trong [tệp Figma K-studio](https://www.figma.com/design/t4voH0lIDk0fWe5UGpaKdg/K-studio?node-id=3352-34818). Lấy ngày 21/12/2026.

| Tệp | Dùng để |
|---|---|
| `design-tokens/tokens.json` | Nguồn gốc, giữ nguyên tên biến trong Figma. Sửa ở đây. |
| `design-tokens/tokens.css` | Biến CSS, tự sinh từ `tokens.json`. Không sửa tay. |
| `design-tokens/build.mjs` | Sinh lại `tokens.css` và báo lỗi nếu token trỏ sai. |

## Chọn token nào

Màu chia 3 cấp, cấp sau trỏ về cấp trước:

```
palette            semantic                 component
red/300        →   text/state/error     →   input/text-error
#ff1941            chữ báo lỗi              lỗi trong ô nhập

green/100      →                        →   button/primary/bg-normal
#d3ffed                                     nền nút chính
```

1. Nút, ô nhập và dropdown: dùng token **component**. Nút có các trạng thái normal, hover, active, inactive. Ô nhập và dropdown có normal, focus, error.
2. Phần còn lại: dùng token **semantic** theo vai trò (surface là nền, text là chữ, icons là biểu tượng, border là viền).
3. Chỉ dùng thẳng **palette** khi chưa có token theo vai trò.

Khoảng cách dùng `gap & margin`, bo góc dùng `corner radius`, không dùng `root`. Chữ dùng cả kiểu chữ, không ghép lẻ cỡ chữ với chiều cao dòng.

```css
@import './design-tokens/tokens.css';

.cta {
  background: var(--kst-button-primary-bg-normal);
  color: var(--kst-button-primary-text-nomal);
  padding: var(--kst-gap-margin-8) var(--kst-gap-margin-16);
  border-radius: var(--kst-corner-radius-8);
}
```

`tokens.css` không kèm font, dự án cần tự nạp Inter.

## Cập nhật khi Figma đổi

1. Sửa giá trị trong `tokens.json`.
2. Chạy `node design-tokens/build.mjs` (không cần cài gói nào).
3. Sửa bảng dưới đây nếu thêm, xoá hoặc đổi giá trị token, rồi commit cả ba tệp.

## Semantic (27)

Cột "Có trên màn" đánh dấu token đã gắn vào ít nhất một lớp ở 22 màn PC và mobile, tính cả component bên trong và khi gắn qua token khác. Ô trống nghĩa là đã khai báo nhưng chưa thấy gắn.

| Token Figma | Biến CSS | Trỏ tới | Giá trị | Có trên màn |
|---|---|---|---|---|
| badget/primary | `--kst-badget-primary` | `yellow/300` | `#d9ff00` | ✓ |
| badget/second | `--kst-badget-second` | `green/400` | `#00bf7c` |  |
| badget/tertiary | `--kst-badget-tertiary` | `red/300` | `#ff1941` |  |
| border/neutral/primary | `--kst-border-neutral-primary` | `neutral/700` | `#1d242d` | ✓ |
| border/neutral/second | `--kst-border-neutral-second` | `neutral/300` | `#acb2b9` | ✓ |
| border/primary/primary | `--kst-border-primary-primary` | `green/400` | `#00bf7c` |  |
| border/primary/second | `--kst-border-primary-second` | `green/300` | `#00ffa6` | ✓ |
| icons/neutral/primary | `--kst-icons-neutral-primary` | `neutral/100` | `#ffffff` | ✓ |
| icons/neutral/second | `--kst-icons-neutral-second` | `neutral/300` | `#acb2b9` | ✓ |
| icons/neutral/tertiary | `--kst-icons-neutral-tertiary` | `neutral/900` | `#12171c` | ✓ |
| icons/state/error | `--kst-icons-state-error` | `red/300` | `#ff1941` |  |
| icons/state/success | `--kst-icons-state-success` | `green/300` | `#00ffa6` | ✓ |
| icons/state/warning | `--kst-icons-state-warning` | `orange/400` | `#ff7919` | ✓ |
| surface color/primary/primary | `--kst-surface-color-primary-primary` | `neutral/900` | `#12171c` | ✓ |
| surface color/primary/secondary | `--kst-surface-color-primary-secondary` | `neutral/800` | `#171d24` | ✓ |
| surface color/primary/tertiary | `--kst-surface-color-primary-tertiary` | `neutral/700` | `#1d242d` | ✓ |
| surface color/second/primary | `--kst-surface-color-second-primary` | `yellow/300` | `#d9ff00` |  |
| surface color/second/secondary | `--kst-surface-color-second-secondary` | `green/400` | `#00bf7c` | ✓ |
| surface color/second/tertiary | `--kst-surface-color-second-tertiary` | `neutral/100` | `#ffffff` | ✓ |
| text/brand/nomal | `--kst-text-brand-nomal` | `yellow/300` | `#d9ff00` | ✓ |
| text/brand/primary | `--kst-text-brand-primary` | `green/300` | `#00ffa6` | ✓ |
| text/neutral/h1 | `--kst-text-neutral-h1` | `neutral/100` | `#ffffff` | ✓ |
| text/neutral/h2 | `--kst-text-neutral-h2` | `neutral/300` | `#acb2b9` | ✓ |
| text/neutral/h3 | `--kst-text-neutral-h3` | `neutral/900` | `#12171c` | ✓ |
| text/state/error | `--kst-text-state-error` | `red/300` | `#ff1941` |  |
| text/state/success | `--kst-text-state-success` | `text/brand/primary` | `#00ffa6` | ✓ |
| text/state/warning | `--kst-text-state-warning` | `orange/400` | `#ff7919` | ✓ |

## Component (43)

| Token Figma | Biến CSS | Trỏ tới | Giá trị | Có trên màn |
|---|---|---|---|---|
| button/alpha/green/bg-active | `--kst-button-alpha-green-bg-active` | `alpha/green/32%` | `#00996452` |  |
| button/alpha/green/bg-normal | `--kst-button-alpha-green-bg-normal` | `alpha/white/16%` | `#ffffff29` | ✓ |
| button/alpha/green/icon-hover | `--kst-button-alpha-green-icon-hover` | `alpha/green/16%` | `#00996429` |  |
| button/alpha/red/bg-active | `--kst-button-alpha-red-bg-active` | `alpha/red/40%` | `#ff194166` |  |
| button/alpha/red/bg-hover | `--kst-button-alpha-red-bg-hover` | `alpha/red/32%` | `#ff194152` |  |
| button/alpha/red/bg-normal | `--kst-button-alpha-red-bg-normal` | `alpha/red/24%` | `#ff19413d` | ✓ |
| button/alpha/red/icon-normal | `--kst-button-alpha-red-icon-normal` | `red/300` | `#ff1941` | ✓ |
| button/primary/bg-active | `--kst-button-primary-bg-active` | `green/400` | `#00bf7c` |  |
| button/primary/bg-hover | `--kst-button-primary-bg-hover` | `green/100` | `#d3ffed` |  |
| button/primary/bg-inactive | `--kst-button-primary-bg-inactive` | `neutral/400` | `#4a5768` |  |
| button/primary/bg-normal | `--kst-button-primary-bg-normal` | `green/100` | `#d3ffed` | ✓ |
| button/primary/border-active | `--kst-button-primary-border-active` | `green/200` | `#4dffc1` |  |
| button/primary/icon-hover | `--kst-button-primary-icon-hover` | `green/500` | `#009964` |  |
| button/primary/text-hover | `--kst-button-primary-text-hover` | `green/500` | `#009964` |  |
| button/primary/text-inactive | `--kst-button-primary-text-inactive` | `neutral/100` | `#ffffff` |  |
| button/primary/text-nomal | `--kst-button-primary-text-nomal` | `neutral/900` | `#12171c` |  |
| button/second/bg-active | `--kst-button-second-bg-active` | `green/400` | `#00bf7c` |  |
| button/second/bg-hover | `--kst-button-second-bg-hover` | `green/100` | `#d3ffed` |  |
| button/second/bg-inactive | `--kst-button-second-bg-inactive` | `neutral/400` | `#4a5768` | ✓ |
| button/second/bg-normal | `--kst-button-second-bg-normal` | `green/300` | `#00ffa6` | ✓ |
| button/second/border-active | `--kst-button-second-border-active` | `green/200` | `#4dffc1` |  |
| button/second/text-hover | `--kst-button-second-text-hover` | `green/500` | `#009964` |  |
| button/second/text-inactive | `--kst-button-second-text-inactive` | `neutral/100` | `#ffffff` | ✓ |
| button/second/text-nomal | `--kst-button-second-text-nomal` | `neutral/900` | `#12171c` |  |
| button/tertiary/bg-active | `--kst-button-tertiary-bg-active` | `yellow/500` | `#8da600` |  |
| button/tertiary/bg-hover | `--kst-button-tertiary-bg-hover` | `yellow/100` | `#f6ffc7` |  |
| button/tertiary/bg-inactive | `--kst-button-tertiary-bg-inactive` | `neutral/400` | `#4a5768` |  |
| button/tertiary/bg-normal | `--kst-button-tertiary-bg-normal` | `yellow/300` | `#d9ff00` | ✓ |
| button/tertiary/border-active | `--kst-button-tertiary-border-active` | `yellow/200` | `#e6ff59` |  |
| button/tertiary/text-hover | `--kst-button-tertiary-text-hover` | `yellow/600` | `#627300` |  |
| button/tertiary/text-inactive | `--kst-button-tertiary-text-inactive` | `neutral/100` | `#ffffff` |  |
| button/tertiary/text-nomal | `--kst-button-tertiary-text-nomal` | `neutral/900` | `#12171c` |  |
| dropdown/bg-focus | `--kst-dropdown-bg-focus` | `alpha/white/24%` | `#ffffff3d` | ✓ |
| dropdown/bg-normal | `--kst-dropdown-bg-normal` | `alpha/white/8%` | `#ffffff14` | ✓ |
| dropdown/placeholder | `--kst-dropdown-placeholder` | `text/neutral/h2` | `#acb2b9` | ✓ |
| dropdown/text-error | `--kst-dropdown-text-error` | `text/state/error` | `#ff1941` |  |
| dropdown/text-focus | `--kst-dropdown-text-focus` | `text/neutral/h1` | `#ffffff` | ✓ |
| input/bg-focus | `--kst-input-bg-focus` | `alpha/white/24%` | `#ffffff3d` | ✓ |
| input/bg-normal | `--kst-input-bg-normal` | `alpha/white/8%` | `#ffffff14` | ✓ |
| input/border-focus | `--kst-input-border-focus` | `border/primary/primary` | `#00bf7c` |  |
| input/placehoder-nomral | `--kst-input-placehoder-nomral` | `text/neutral/h2` | `#acb2b9` | ✓ |
| input/text-error | `--kst-input-text-error` | `text/state/error` | `#ff1941` |  |
| input/text-nomral | `--kst-input-text-nomral` | `text/neutral/h1` | `#ffffff` | ✓ |

## Palette (79)

| Nhóm | Biến CSS | Bậc |
|---|---|---|
| neutral | `--kst-neutral-*` | 100 `#ffffff`, 200 `#d0d4d8`, 300 `#acb2b9`, 400 `#4a5768`, 500 `#323e4e`, 600 `#28323e`, 700 `#1d242d`, 800 `#171d24`, 900 `#12171c` |
| violet | `--kst-violet-*` | 100 `#f0e9f6`, 200 `#e8def2`, 300 `#6425a7`, 400 `#5a2196`, 500 `#2d114b`, 600 `#230d3a` |
| green | `--kst-green-*` | 100 `#d3ffed`, 200 `#4dffc1`, 300 `#00ffa6`, 400 `#00bf7c`, 500 `#009964`, 600 `#006642`, 700 `#004d32`, 800 `#003321`, 900 `#001a11` |
| yellow | `--kst-yellow-*` | 100 `#f6ffc7`, 200 `#e6ff59`, 300 `#d9ff00`, 400 `#b9d900`, 500 `#8da600`, 600 `#627300`, 700 `#364000`, 800 `#202600`, 900 `#161a00` |
| orange | `--kst-orange-*` | 100 `#fff1e7`, 200 `#ffd4b0`, 300 `#ffad66`, 400 `#ff7919`, 500 `#d95e00`, 600 `#a84400` |
| red | `--kst-red-*` | 100 `#ffd7de`, 200 `#ff3d5f`, 300 `#ff1941`, 400 `#da0026` |
| alpha/green | `--kst-alpha-green-*` | 8%, 16%, 24%, 32%, 40%, 48%, 56%, 62%, 70%, 78%, 86%, 92% |
| alpha/red | `--kst-alpha-red-*` | 8%, 16%, 24%, 32%, 40%, 48%, 56%, 62%, 70%, 78%, 86%, 92% |
| alpha/white | `--kst-alpha-white-*` | 8%, 16%, 24%, 32%, 40%, 48%, 56%, 62%, 70%, 78%, 86%, 92% |

Nhóm `alpha/white` là trắng, `alpha/green` là `#009964`, `alpha/red` là `#ff1941`, số phía sau là độ mờ tính bằng %.

## Kích thước (39)

| Nhóm | Biến CSS | Giá trị |
|---|---|---|
| border | `--kst-border-*` | 1, 2 |
| corner radius | `--kst-corner-radius-*` | 4, 8, 12 |
| gap & margin | `--kst-gap-margin-*` | 4, 8, 12, 16, 24, 32, 48, 64 |
| opacity | `--kst-opacity-*` | 8%, 16%, 24%, 32%, 40%, 48%, 56%, 64% |
| root | `--kst-root-*` | 0, 1, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 40, 48, 56, 64 |

## Kiểu chữ (23)

| Kiểu trong Figma | Class CSS | Font | Cỡ / cao dòng (px) | Có trên màn |
|---|---|---|---|---|
| headline/32/bold.ag | `.kst-headline-32-bold` | Inter 700 | 32 / 44.8 |  |
| headline/32/Exb.AG | `.kst-headline-32-exb` | Inter 800 | 32 / 44.8 |  |
| headline/24/bold.ag | `.kst-headline-24-bold` | Inter 700 | 24 / 33.6 | ✓ |
| headline/24/ExB.AG | `.kst-headline-24-exb` | Inter 800 | 24 / 33.6 | ✓ |
| headline/16/ExB.AG | `.kst-headline-16-exb` | Inter 800 | 16 / 22.4 | ✓ |
| headline/16/bold.ag | `.kst-headline-16-bold` | Inter 700 | 16 / 22.4 | ✓ |
| body/20px/bold.ag | `.kst-body-20-bold` | Inter 700 | 20 / 28 | ✓ |
| body/20px/regular.ag | `.kst-body-20-regular` | Inter 400 | 20 / 28 | ✓ |
| body/16px/bold.ag | `.kst-body-16-bold` | Inter 700 | 16 / 22.4 | ✓ |
| body/16px/medium.ag | `.kst-body-16-medium` | Inter 600 | 16 / 22.4 | ✓ |
| body/16px/regular.ag | `.kst-body-16-regular` | Inter 400 | 16 / 22.4 | ✓ |
| body/14px/bold.ag | `.kst-body-14-bold` | Inter 700 | 14 / 19.6 | ✓ |
| body/14px/semi.ag | `.kst-body-14-semi` | Inter 600 | 14 / 19.6 | ✓ |
| body/14px/regular.ag | `.kst-body-14-regular` | Inter 400 | 14 / 19.6 | ✓ |
| body/12px/bold.ag | `.kst-body-12-bold` | Inter 700 | 12 / 16.8 | ✓ |
| body/12px/semi.ag | `.kst-body-12-semi` | Inter 600 | 12 / 16.8 | ✓ |
| body/12px/regular.ag | `.kst-body-12-regular` | Inter 400 | 12 / 16.8 | ✓ |
| body/10px/bold.ag | `.kst-body-10-bold` | Inter 700 | 10 / 14 |  |
| body/10px/semi.ag | `.kst-body-10-semi` | Inter 600 | 10 / 14 | ✓ |
| body/10px/regular.ag | `.kst-body-10-regular` | Inter 400 | 10 / 14 | ✓ |
| Token/cta/20px..ag | `.kst-token-cta-20` | Inter 700 | 20 / 28 |  |
| Token/cta/16px.ag | `.kst-token-cta-16` | Inter 700 | 16 / 22.4 | ✓ |
| Token/cta/14px.ag | `.kst-token-cta-14` | Inter 700 | 14 / 19.6 | ✓ |

Các biến lẻ (`size/*`, `font inter/*`, tổng 14) nằm trong `tokens.json`.

## Gradient (3)

| Style trong Figma | Biến CSS | Góc | Màu | Màu nền bên dưới | Có trên màn |
|---|---|---|---|---|---|
| gradient/token button/primary/normal | `--kst-gradient-button-normal` | 92° | `#d3ffed00` → `#ffffff` → `#d3ffed00` | `#d3ffed` | ✓ |
| gradient/token button/primary/active | `--kst-gradient-button-active` | 92° | `#d3ffed00` → `#ffffffe5` → `#d3ffed00` | `#00ffa6` |  |
| gradient/token border/primary | `--kst-gradient-border-primary` | 216° | `#12d4911f` → `#3a4ba02d` → `#a7ff4e3d` → `#4ef9ff3d` | không có | ✓ |

Dùng với `background`, không dùng với `background-image`, vì hai gradient của nút có kèm màu nền. Góc và vị trí màu được đổi từ Figma theo khung vuông, nên trên khung dẹt có thể lệch nhẹ.

## Điểm cần lưu ý trong tệp Figma

- **Chỉ có một mode.** Giao diện là nền tối, chưa có bộ màu cho nền sáng.
- **`opacity/40%` đang có giá trị 20**, không phải 40. Token giữ đúng giá trị trong tệp (0.2). Nên sửa trong Figma rồi sửa lại ở đây.
- **`headline/32/Exb` và `headline/24/ExB`** lấy nét ExtraBold (800) theo bản Figma đang dùng. Bản tệp `.fig` xuất trước đó còn ghi Inter Regular (400).
- **`body/16px/medium`** thực ra là Semi Bold (600).
- **Tên giữ đúng như Figma, kể cả chỗ sai chính tả**, để tra hai bên khớp nhau: `nomal` và `nomral` (normal), `placehoder` (placeholder), `badget` (badge).
- **Có hai bộ cùng tên "1. Color collection".** Bộ thứ hai chỉ có `white/100` (`#ffffff`), trùng `neutral/100`, nên không đưa vào đây.
- **Style màu lẻ** `TURQOISE`, `White200`, `gray/50`, `Grey/01`, `Grey / 10` và `Style` không gắn biến, nên không đưa vào đây.
- **Hiệu ứng kính `Glass primary`** không có tương đương trực tiếp trong CSS, nên không khai báo.
- **Đuôi `.ag`** trong tên kiểu chữ được bỏ ở class CSS cho gọn.
