# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N57_clip_086_giap.xml, N57_clip_086_khang.xml, N57_clip_086_phu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### giap ↔ khang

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

### giap ↔ phu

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

### khang ↔ phu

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

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 81 | 3 | 74,7% | -0,145 | [-0,193; -0,098] | không dùng (< 0,667) |
| lane.color | 81 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 10 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| giap | 0 | 228 | — |
| khang | 0 | 254 | — |
| phu | 0 | 246 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N57_clip_086_giap.xml` · `eb538fc38a6e497738c390586c72ec2114506911b10d0b1882bfe385cf6da04d`
- `N57_clip_086_khang.xml` · `f659519aee46cd0c1b19f68a03df1b7c9013fec2edb9fd4b349abd0394fac012`
- `N57_clip_086_phu.xml` · `6b2bb6f666e09a89deaef41ec95e1a816644f03b7cd06b29daf3e546bf3f56d5`

## IAA v1

- File: N57_clip_086_giap.xml, N57_clip_086_khang.xml, N57_clip_086_phu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### giap ↔ khang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 65 | 5 | 8 | 0,93 | 0,89 | 0,91 | — | — |
| lane | polyline | 68 | 15 | 21 | 0,82 | 0,76 | 0,79 | 2,1 | 0,99 |
| road_curb | polyline | 84 | 1 | 16 | 0,99 | 0,84 | 0,91 | 5,2 | 0,56 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,87**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 68 | 0,80 | tốt (≥ 0,8) |
| lane.color | 68 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **6** trên 227 track-frame đã khớp → **2,64 / 100 track-frame**

### giap ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 69 | 0 | 4 | 1,00 | 0,95 | 0,97 | — | — |
| lane | polyline | 81 | 30 | 8 | 0,73 | 0,91 | 0,81 | 1,9 | 0,95 |
| road_curb | polyline | 74 | 15 | 26 | 0,83 | 0,74 | 0,78 | 5,2 | 0,54 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,85**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 81 | 0,76 | tạm được (0,6–0,8) |
| lane.color | 81 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **13** trên 234 track-frame đã khớp → **5,56 / 100 track-frame**

### khang ↔ phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 66 | 3 | 4 | 0,96 | 0,94 | 0,95 | — | — |
| lane | polyline | 74 | 37 | 9 | 0,67 | 0,89 | 0,76 | 1,5 | 0,97 |
| road_curb | polyline | 70 | 19 | 15 | 0,79 | 0,82 | 0,80 | 3,0 | 0,81 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,83**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 74 | 0,91 | tốt (≥ 0,8) |
| lane.color | 74 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **11** trên 220 track-frame đã khớp → **5,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 91 | 3 | 92,8% | 0,797 | [0,676; 0,900] | chỉ cho kết luận thăm dò (0,667–0,800) |
| lane.color | 91 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 10 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| giap | 0 | 272 | — |
| khang | 0 | 248 | — |
| phu | 0 | 279 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N57_clip_086_giap.xml` · `4f4eeff8514ad6404913dec46cbcd1ed858d41d8226f2d2c517481d9e526340a`
- `N57_clip_086_khang.xml` · `22f639369c4f592b89ee75e857256e308043398fd8e6eb4d98a1b00a51257ba5`
- `N57_clip_086_phu.xml` · `9fe37e0bbe10b50d76da1ab010ee2ae9dba17e1e40633790540bb156c2f7f81b`

## Phân tích bất đồng

### Ca 1 · `lane` vạch phải và vạch xa bên phải: số track khác nhau (R-TRK-4, R-LIGHT-1/CR-01)

F1 `lane` giảm từ 0,91 / 0,91 / 0,99 (v0) xuống 0,79 / 0,81 / 0,76 (v1). Số track `lane`: giap 8, khang 6, phu 11.

| Vùng | giap | khang | phu |
|---|---|---|---|
| f00–f06, x ≈ 887–1020 | #3 f00–f04 `dashed` | không vẽ | #3 f00–f06 `solid` |
| f22–f34, x ≈ 1130–1207 | #17 f22–f28 `dashed` | không vẽ | #11 f23–f32 + #12 f30–f34 `dashed` |
| f39–f49, vạch giữa x ≈ 472–526 | không vẽ | #15 f39–f49 `dashed` | #16 f41–f49 `dashed` |
| f44–f48, x ≈ 963–1026 | không vẽ | #17 f44–f46 `dashed` | #17 f44–f46 `solid` **và** #18 f44–f48 `dashed` (2 track cùng chỗ) |

Nguyên nhân: ngưỡng "đủ lớn để mở track" (polyline ≥ 40 px) được áp khác nhau với vạch xa, mờ ban đêm. phu còn có 2 track trùng một vạch ở f44–f46 (QCV-21) và vẫn ghi `solid` cho 2 đoạn ngắn. giap vẫn thiếu vạch giữa f39–f49 như ở v0.

### Ca 2 · `road_curb`: phu vẫn kéo 1 track qua nhiều đoạn mép vỉa (R-TRK-2/CR-02)

F1 `road_curb` gần như không đổi: 0,91 / 0,78 / 0,80 ở v1, so với 0,99 / 0,80 / 0,81 ở v0. ID switch tăng lên 2,64 / 5,56 / 5,00 trên 100 track-frame, so với 1,37 / 4,57 / 3,03 ở v0.

| Vùng | giap | khang | phu |
|---|---|---|---|
| mép phải giữa ảnh, x ≈ 785–1060 | #5 f00–f08 + #20 f38–f47 | #2 f00–f07 + #14 f38–f47 | #6 f01–f49, 37/48 frame `occluded` |
| mép trái, x ≈ 19–240 | #12 f15–f22 + #15 f19–f39 + #22 f45–f49 | #7 f15–f39 + #18 f45–f49 | #9 f15–f49, 17/33 frame `occluded` |

Nguyên nhân: CR-02 yêu cầu kết thúc track khi mép vỉa bị cắt ≥ 40 px và chỉ bật `occluded` khi còn thấy một phần mép. phu chưa áp dụng quy tắc này ở v1. giap có #12 và #15 chồng nhau ở f19–f22; check_tracks báo nghi đổi ID (QCV-21).

### Ca 3 · vạch lane trái liền và `traffic_sign.group`: team-gold khác bản v1

- **Lane trái liền.** khang và team-gold đặt track tại x ≈ 134–200 (f01–f49). giap và phu đặt tại x ≈ 207–274 (f00–f49). Hai vị trí lệch khoảng 70 px, vượt ngưỡng ghép 20 px nên được tính là 2 vạch khác nhau. Cần xem lại trên CVAT đâu mới là tim vạch.
- **Biển báo f39–f48.** Cả 3 bản v1 ghi `group` = `information`. team-gold ghi `other`, nên kappa `traffic_sign.group` của cả 3 người so với gold bằng 0,00. Theo ví dụ Dương của R-LIGHT-1 (clip_086 f39–f48 `group` = `other`), team-gold đúng; 3 bản v1 đổi nhãn không qua CR. Đã ghi EC-08 trong `edge_cases.csv`.

### Tóm tắt v0 → v1

- **CR-01 có hiệu quả.** Kappa `lane.style` tăng từ 0,00 lên 0,80 / 0,76 / 0,91; α tăng từ −0,145 lên 0,797 [0,676; 0,900]. Mức này mới cho kết luận thăm dò; còn 1 track `solid` của phu trái hướng dẫn (Ca 1).
- **CR-03 có hiệu quả.** F1 `drivable` tăng từ 0,74 lên 0,91 và 0,97 ở 2 cặp có giap; cả 3 bản đều vẽ vùng `alternative` (giap 23, khang 20, phu 19 track-frame).
- **CR-02 chưa đạt.** F1 `road_curb` vẫn khoảng 0,8 và ID switch tăng (Ca 2). Nên bổ sung ví dụ hình cho trường hợp "mép vỉa bị cắt".