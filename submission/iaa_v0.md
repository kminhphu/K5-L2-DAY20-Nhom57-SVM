# Báo cáo đồng thuận (IAA)

- File: clip_086_Giap.xml, clip_086_Khang.xml, clip_086_Phu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## Giap ↔ Khang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 44 | 19 | 6 | 0,70 | 0,88 | 0,78 | — | — |
| lane | polyline | 83 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,0 | 1,00 |
| road_curb | polyline | 98 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,1 | 0,99 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,95**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 83 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 83 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 235 track-frame đã khớp → **0,00 / 100 track-frame**

## Giap ↔ Phu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 44 | 19 | 6 | 0,70 | 0,88 | 0,78 | — | — |
| lane | polyline | 82 | 1 | 1 | 0,99 | 0,99 | 0,99 | 1,2 | 0,98 |
| road_curb | polyline | 76 | 14 | 22 | 0,84 | 0,78 | 0,81 | 2,3 | 0,89 |
| traffic_sign | rectangle | 10 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,87**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 82 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 82 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 10 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **7** trên 212 track-frame đã khớp → **3,30 / 100 track-frame**

## Khang ↔ Phu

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
| lane.style | 83 | 3 | 75,7% | -0,133 | [-0,176; -0,089] | không dùng (< 0,667) |
| lane.color | 83 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 10 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| Giap | 0 | 241 | — |
| Khang | 0 | 254 | — |
| Phu | 0 | 246 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
