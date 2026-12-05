# Exit ticket và retro · Day 20 · Nhóm N57

Mỗi thành viên tự điền phần tự chấm dưới tên tài khoản GitHub của mình. Nhóm trả lời retro một lần. Số liệu lấy từ `iaa_report.md`, `gold_report.md`, `qc2_sheet.csv` và `decision.md`.

## Tự chấm (7 điểm)

Câu hỏi:
1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### `kminhphu` (phu)
1. Kappa `lane.style` ở hai cặp có tôi tăng rõ nhất: giap↔phu từ 0,00 lên 0,76 và khang↔phu từ 0,00 lên 0,91. Ở v0 tôi ghi `dashed` 31 track-frame trong khi hai bạn ghi `solid`; sau CR-01 chỉ còn 2 đoạn ngắn tôi ghi khác.
2. R-TRK-2 / CR-02 khó nhất với tôi. Ở clip_086, mép vỉa phải (x ≈ 785–1060) tôi vẫn kéo 1 track #6 từ f01 đến f49 với 37/48 frame `occluded`, trong khi giap và khang tách thành 2 track. F1 `road_curb` của tôi so gold chỉ 0,79 (FN 24).
3. ✓ Release. Phiếu QC 2 kiểm 79 nhãn (≥ 60) trên 7 clip: 0 lỗi nặng, 1 lỗi chính (1,3% ≤ 5%) và 0 ca mơ hồ chờ duyệt. Lỗi chính duy nhất nằm ở clip của tôi: QC-015, clip_023 f2, `road_curb` #3 chỉ có 2 frame (QCV-24).

### `bayvai20kg` (khang)
1. α `lane.style` gộp 3 người tăng từ −0,145 [−0,193; −0,098] lên 0,797 [0,676; 0,900]. Kappa giữa tôi và phu đạt 0,91. So với team-gold, F1 của tôi là 0,96 với 0 ID switch.
2. R-TRK-4 (bắt đầu track mới) với vạch xa, mờ ban đêm ở clip_086. Ví dụ f00–f06 (x ≈ 887–1020): giap và phu đều vẽ vạch, còn tôi không vẽ. Tổng số track `lane` của 3 người là 8 / 6 / 11, nên F1 `lane` giảm từ 0,91–0,99 xuống 0,76–0,81.
3. ✓ Release. Mẫu 79 nhãn, lỗi chính 1/79 = 1,3% (ngưỡng 5%), 0 lỗi nặng. Điểm F1 trung bình so gold là 14,7/15.

### `giappd-ai` (giap)
1. F1 `drivable` ở hai cặp có tôi tăng từ 0,74 lên 0,91 (với khang) và 0,97 (với phu). Lý do: theo CR-03, tôi đã vẽ vùng `alternative` bên trái mà v0 tôi bỏ sót (23 track-frame ở v1).
2. R-TRK-4 ở clip_086 f39–f49: vạch lane giữa (x ≈ 472–526) tôi không vẽ ở cả v0 lẫn v1, trong khi khang và phu đều có. F1 `lane` của tôi so gold chỉ 0,79 (FN 15). Ngoài ra ở `road_curb` trái, hai track #12 và #15 của tôi chồng nhau ở f19–f22 (QCV-21).
3. ✓ Release. Kiểm 79 nhãn, 0 lỗi nặng, 1 lỗi chính (1,3%). Clip_226 của tôi có 4 nhãn mẫu bị check_tracks báo ứng viên QCV-23 (tâm polygon dịch 10,1–33,4 px giữa 2 frame); Reviewer xem trên CVAT thấy đều là chuyển động thật nên không ghi lỗi.

### `kieubac2006-sudo` (Reviewer / QA)
1. Kappa `lane.style` tăng từ 0,00 lên 0,80 / 0,76 / 0,91. Tuy nhiên α 0,797 vẫn dưới ngưỡng 0,800, nên chỉ đủ cho kết luận thăm dò. ID switch lại tăng từ 1,37 / 4,57 / 3,03 lên 2,64 / 5,56 / 5,00 trên 100 track-frame.
2. Phân xử `traffic_sign.group` ở clip_086 f39–f48 (EC-08, R-LIGHT-1). Cả 3 bản v1 ghi `information`, nhưng ví dụ Dương của guideline ghi `other`, nên team-gold giữ `other`. Hệ quả là kappa so gold bằng 0,00 trên 10 cặp.
3. ✓ Release. Phiếu QC 2 có 79 nhãn, lấy ở 4 frame (f2, f17, f32, f46) của mỗi clip, 10–12 nhãn mỗi clip. check_tracks báo 22 ứng viên QCV-23; xem CVAT thì cả 22 đều là chuyển động thật. Kết quả: 0 lỗi nặng, 1 lỗi chính (1,3%), 0 lỗi nhẹ.

### `Russia-phanng` (Guideline owner)
1. Kappa `lane.style` tăng mạnh nhất, từ 0,00 lên 0,76–0,91. CR-01 thêm ngưỡng đo được: vạch là `dashed` khi khoảng không sơn ≥ 1/2 đoạn sơn liền kề.
2. CR-02 (R-TRK-2) chưa hiệu quả dù đã có ngưỡng khoảng hở 40 px. Ở clip_086 f00–f49 `road_curb` phải, F1 cặp có phu vẫn 0,78 / 0,80 (v0: 0,80 / 0,81), và ID switch giap↔phu tăng từ 4,57 lên 5,56 trên 100 track-frame.
3. ✓ Release. Mẫu 79 nhãn trên 7 clip, 0 lỗi nặng, lỗi chính 1,3% ≤ 5%. Cả 3 CR đã duyệt nên không còn ca mơ hồ chờ duyệt (`ambiguous_pending` = no ở 79/79 dòng).

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
   - Giữ hai bước. Thứ nhất là gán v0 độc lập rồi mới đo IAA: nhờ vậy nhóm phát hiện kappa `lane.style` bằng 0,00 và α −0,145, từ đó viết CR-01 và đưa kappa lên 0,76–0,91. Thứ hai là chạy `check_tracks` rồi mới mở CVAT xác nhận: 22 ứng viên QCV-23 hóa ra đều là chuyển động thật, nhờ vậy phiếu không bị ghi 22 lỗi nhẹ sai.
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
   - Bước tạo team-gold clip_086. Bản xuất đầu tiên giống hệt bản v1 của khang, vì nạp bản khang làm khởi đầu nhưng chưa phân xử. Nếu nộp bản đó, F1 của khang so gold sẽ là 1,00, không phản ánh đúng. Nhóm phải phân xử lại và xuất lại cả 10 file v1. Sau đó còn phát hiện cả 3 bản v1 đổi `traffic_sign.group` sang `information` mà không qua CR (EC-08).
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
   - Thêm ảnh minh họa "mép vỉa bị cắt" vào R-TRK-2 ngay từ v0 (Russia-phanng phụ trách). Trước khi xuất v1, so thuộc tính v0 và v1 của từng người; mọi thay đổi không thuộc CR đã duyệt phải sửa lại (kieubac2006-sudo phụ trách).
