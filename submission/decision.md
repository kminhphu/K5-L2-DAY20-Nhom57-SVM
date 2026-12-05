# Memo quyết định (5 dòng)

Nhóm: N57 · Guideline: v1 · Ngày: 05/12/2026
Mẫu kiểm: 79 nhãn (≥ 60) trên 7 clip · lỗi nặng: 0 · lỗi chính: 1 (1,3%, QC-015 clip_023 f2 `road_curb` QCV-24, R-TRK-4) · lỗi nhẹ: 0 (21 ứng viên QCV-23 đã xem CVAT, đều là chuyển động thật)
Đồng thuận (overlap clip_086, 3 cặp giap↔khang / giap↔phu / khang↔phu): F1 0,91 / 0,83 / 0,92 → 0,87 / 0,85 / 0,83, kappa `lane.style` 0,00 → 0,80 / 0,76 / 0,91, α `lane.style` −0,145 → 0,797 (CI [0,676; 0,900]), ID switch/100 track-frame 1,37 / 4,57 / 3,03 → 2,64 / 5,56 / 5,00; so với team-gold F1 giap 0,88 · khang 0,96 · phu 0,83
Quyết định: ✓ Release — lý do: 0 lỗi nặng, lỗi chính 1,3% ≤ 5%, 79 ≥ 60 nhãn, 0 ca mơ hồ chờ duyệt (CR-01/02/03 đã duyệt)
Rủi ro còn lại: chỉ 1/7 clip ban đêm (clip_086) và 1/7 chạng vạng (clip_126), 0/7 clip mưa, 7/7 đường đô thị; α `lane.style` 0,797 mới ở mức thăm dò; CR-02 chưa hiệu quả (F1 `road_curb` so gold 0,79–0,92, ID switch tăng); `traffic_sign.group` kappa so gold 0,00 (10 cặp): cả 3 bản v1 đổi `other` → `information` không qua CR, gold giữ `other` theo R-LIGHT-1 (EC-08)
