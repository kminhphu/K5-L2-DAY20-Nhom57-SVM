# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được Coach hoặc người được chỉ định duyệt. CR chờ duyệt hoặc bị từ chối ghi trong `cr_form.csv`; nhóm tiếp tục dùng quy tắc hiện hành.

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-LIGHT-1 | sửa: thêm định nghĩa `lane.style` solid/dashed và cách xử lý vạch mờ | CR-01 | kappa lane.style 0,00 (giap↔phu 69 cặp, khang↔phu 82 cặp); α −0,145 [−0,193; −0,098] trên clip_086 v0; phu ghi `dashed` 31 track-frame, 2 người kia `solid` |
| R-TRK-2 | sửa: thêm điều kiện tách track `road_curb` (lối rẽ, hẻm, khoảng hở ≥ 40 px) và phạm vi `occluded` | CR-02 | road_curb F1 0,80 (giap↔phu) và 0,81 (khang↔phu) so với 0,99 (giap↔khang); phu 1 track/38 frame `occluded`, 2 người kia 5 track; ID switch 9 và 7 |
| R-AREA-1 | thêm: quy tắc `drivable` `alternative` cho làn cùng chiều bên cạnh | CR-03 | drivable F1 0,74 ở hai cặp có giap (TP 42, FP 21, FN 8), 1,00 ở khang↔phu; vùng trái f00–f12 vẽ `direct` bởi 2/3 người, 1/3 không vẽ |
