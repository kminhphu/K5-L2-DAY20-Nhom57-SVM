# Báo cáo đồng thuận (IAA)

- File: N57_clip_086_giap.xml, N57_clip_086_khang.xml, N57_clip_086_phu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## giap ↔ khang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 42 | 21 | 8 | 0,67 | 0,84 | 0,74 | — | — |
| lane | polyline | 69 | 14 | 0 | 0,83 | 1,00 | 0,91 | 2,0 | 0,99 |
| road_curb | polyline | 98 | 0 | 1 | 1,00 | 0,99 | 0,99 | 5,3 | 0,54 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,91**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 69 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 69 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **3** trên 219 track-frame đã khớp → **1,37 / 100 track-frame**

## giap ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 42 | 21 | 8 | 0,67 | 0,84 | 0,74 | — | — |
| lane | polyline | 69 | 14 | 0 | 0,83 | 1,00 | 0,91 | 1,9 | 0,96 |
| road_curb | polyline | 76 | 14 | 23 | 0,84 | 0,77 | 0,80 | 5,0 | 0,57 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,83**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 69 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 69 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **9** trên 197 track-frame đã khớp → **4,57 / 100 track-frame**

## khang ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 63 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 82 | 1 | 1 | 0,99 | 0,99 | 0,99 | 1,2 | 0,98 |
| road_curb | polyline | 76 | 14 | 22 | 0,84 | 0,78 | 0,81 | 2,3 | 0,88 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,92**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 82 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 82 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **7** trên 231 track-frame đã khớp → **3,03 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 81 | 3 | 74,7% | -0,145 | [-0,193; -0,098] | không dùng (< 0,667) |
| lane.color | 81 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 10 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| giap | 0 | 228 | — |
| khang | 0 | 254 | — |
| phu | 0 | 246 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## Phân tích bất đồng

> Trích từ XML v0 (`N57_clip_086_{giap,khang,phu}.xml`, bản giap xuất lại 23:40). Nhóm mở CVAT ở đúng frame để xác nhận hình trước khi phân loại A/B/C. Toạ độ x là trung bình các điểm của shape (ảnh rộng 1280 px).

### 1. `lane.style` · clip_086 · f00–f06, f15–f22, f31–f35, f39–f49 · R-LIGHT-1

| Đoạn | giap | khang | phu |
|---|---|---|---|
| f00–f06, vạch phải x ≈ 780–880 | #1 `solid` | #2 `solid` | #2 `dashed` |
| f15–f22, vạch phải x ≈ 790–910 | #5 `solid` | #6 `solid` | #5 `dashed` |
| f31–f35, vạch phải x ≈ 830–895 | #9 `solid` | #10 `solid` | #7 `dashed` |
| f39–f49, vạch giữa x ≈ 485–510 | không có track riêng | #13 `solid` | #8 `dashed` |

Khác biệt: cùng vị trí (lệch TB 1,2–2,0 px) nhưng phu ghi `dashed` trên 4 track = 31 track-frame, hai người kia ghi `solid`. Kappa lane.style = 0,00 ở cặp giap↔phu (69 cặp) và khang↔phu (82 cặp); α = −0,145 [−0,193; −0,098], % thô 74,7%. Không có flicker (0 ở cả 3 bản), nên đây là khác cách đọc vạch chứ không phải nhấp nháy.

### 2. `road_curb` bên phải · clip_086 · f00–f49 · R-TRK-2, R-TRK-3, R-TRK-4

| | giap | khang | phu |
|---|---|---|---|
| Số track | 5 | 5 | 1 |
| Track | #2 f00–08, #4 f11–25, #8 f17–31, #10 f32–48, #11 f38–47 | #3 f00–07, #5 f11–25, #9 f17–31, #11 f32–48, #12 f38–47 | #3 f00–49, `occluded` 38 frame (f11–14, f16–49) |
| road_curb trái | #6 f15–39 | #7 f15–39 | #6 f15–49 (kéo thêm 10 frame) |
| Đoạn ngắn x ≈ 210–260 | #7 f16–18 | #8 f16–18 | không có |

Khác biệt: phu giữ một ID cho mép vỉa phải suốt 50 frame và bật `occluded`, giap/khang mở track mới cho từng đoạn mép vỉa. road_curb ở cặp có phu: F1 0,80 (giap↔phu, FP 14 / FN 23) và 0,81 (khang↔phu, FP 14 / FN 22), trong khi giap↔khang F1 0,99. ID switch: giap↔phu 9 (4,57 / 100 track-frame), khang↔phu 7 (3,03 / 100).

### 3. `drivable` · clip_086 · f00–f12 · hình học chung (`drivable` direct/alternative)

| | giap | khang | phu |
|---|---|---|---|
| Polygon | 1: #0 f00–49, x ≈ 585 → 710 | 2: #0 f00–49 (x ≈ 661 → 709), #1 f00–12 (x ≈ 173 → 313) | 2: #0 f00–49 (x ≈ 659 → 709), #1 f00–12 (x ≈ 173 → 313) |
| `area_type` | `direct` | `direct` cả hai | `direct` cả hai |

Khác biệt: khang và phu vẽ thêm polygon bên trái f00–f12 và đều ghi `direct` (guideline v0 nói làn bên cạnh là `alternative`); giap chỉ vẽ một polygon lệch trái hơn (x ≈ 585 so với 660 ở f00). drivable F1 0,74 ở cả hai cặp có giap (TP 42, FP 21, FN 8), 1,00 ở khang↔phu. `check_tracks` trên bản giap còn báo polygon #0 nhảy tới 154,8 px giữa f04 và f05 (QCV-23 ứng viên).

### Ghi chú thêm (không tính vào 3 ca)

- lane f39–f49 và f44–f46: khang/phu có vạch giữa (x ≈ 505) và vạch phải (x ≈ 961), giap không có; track lane trái #3 của giap trôi từ x ≈ 232 sang x ≈ 498 ở f49 (khang/phu dừng ở x ≈ 316) → nghi gộp hai vạch một ID (ID switch giap↔khang = 3).