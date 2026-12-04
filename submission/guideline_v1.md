# Guideline v1 · Nhóm N57 · Road v2.0 · Ngày 05/12/2026

> Áp dụng CR-01, CR-02, CR-03 (đã duyệt, xem `changelog.md`). Chỉ gán phần tử đường, tuyệt đối không gán xe, người.

## 1. Lớp cốt lõi (5 lớp) và lý do

Dùng 5 lớp này cho cả hai vòng trên 7 clip phải nộp: overlap `clip_086` (đêm, mặt đường bóng, không mưa); riêng `023`, `052`, `083`, `092`, `126`, `226`.

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| `lane` | polyline | `position`, `style`, `color`, `kind` | Lớp chính của overlap clip_086; đo kappa/α trên lane.style, lane.color |
| `road_curb` | polyline | — | Có ở cả 7 clip, kể cả clip_086; lớp chính của clip_126, 226 |
| `drivable` | polygon | `area_type` | Mặt đường thấy ở 50/50 frame clip_086; cho F1 trên overlap |
| `traffic_light` | rectangle | `color`, `type` | Lớp chính của clip_023, 052, 092; kiểm flicker màu đèn (QC trên clip riêng, clip_086 không có đèn) |
| `traffic_sign` | rectangle | `group` | Lớp chính của clip_083, 092; đo kappa trên traffic_sign.group |

**Không gán:** `crosswalk`, `stop_line`, `road_arrow`, `road_text` (không có thuộc tính đo kappa, không phải lớp chính của clip nào được phân); xe, người; chữ, logo in trên hình.

**Hình học chung:** Hộp ôm sát phần nhìn thấy (IoU ≥ 0,5 so với team-gold). Polyline đặt ở tim vạch, ≥ 2 điểm, lệch ≤ 5 px. `drivable`: một polygon cho mặt đường làn xe đang chạy (`direct`), làn bên cạnh theo `[R-AREA-1]`; vẽ cả phần bị xe che và phần có vạch qua đường, **không khoét lỗ** quanh xe; vẽ keyframe mỗi 5 frame rồi nội suy, sửa frame lệch > 10 px. Không gán vật có cạnh ngắn < 10 px (hộp) hoặc polyline dài < 40 px.

## 2. Quy tắc quan trọng nhất cho video

Khuôn: `[R-<NHÓM>-<số>] Khi <kịch bản>, thì <lớp | thuộc tính | hình học> phải <hành vi>, đạt <tiêu chí đo được>.`

1. **ID ổn định.** `[R-TRK-1]` Khi một phần tử còn nhìn thấy trong khung hình, thì track của nó phải giữ một ID từ frame đầu đến frame cuối; nét đứt của cùng một vạch làn là **một** polyline nối qua khoảng trống, đạt 0 ID switch mỗi track (QCV-21). *Dương:* clip_086 f01–f49, lane trái (x ≈ 210–320) giữ một ID suốt 49 frame · *Âm:* clip_086 f39–f49, track lane trái trôi sang vạch giữa (x ≈ 500) thay vì mở track mới · *Nguồn:* Road v2.0 (`taxonomy.py`), QCV-21 · v1.
2. **Khi bị che.** `[R-TRK-2]` Khi phần tử bị xe hoặc người che một phần, thì vẫn vẽ phần nhìn thấy (`lane`, `road_curb` nối qua chỗ che nếu hai đầu cùng một đường) và bật `occluded`; khi bị che hoàn toàn ≤ 5 frame (1 s), thì đặt `outside` các frame đó và giữ ID cũ khi hiện lại, đạt 0 track mới cho lần che ≤ 5 frame. **(CR-02)** Khi mép vỉa bị cắt bởi lối rẽ, hẻm hoặc khoảng hở ≥ 40 px, thì kết thúc track và mở track mới cho đoạn sau; `occluded` chỉ bật khi còn thấy ≥ 1 phần đoạn mép đó, đạt lệch ≤ 1 frame về điểm đầu/cuối giữa các annotator. *Dương:* clip_086 f22–f25, road_curb trái (x ≈ 35–99) bị che 4 frame, bật `occluded`, giữ một ID · *Âm:* clip_086 f16–f49, road_curb phải (x ≈ 1000–1250) kéo một track qua 34 frame `occluded` dù mép vỉa đổi đoạn · *Nguồn:* Road v2.0 (`taxonomy.py`), QCV-21 · v1.
3. **Kết thúc track.** `[R-TRK-3]` Khi phần tử ra khỏi khung hình, nhỏ dưới ngưỡng ở mục 1, hoặc bị che hoàn toàn > 5 frame, thì track phải kết thúc (`outside`) tại frame đầu tiên thoả điều kiện, đạt lệch ≤ 1 frame giữa các annotator (QCV-24). *Dương:* clip_086 f48, traffic_sign (x ≈ 1217) kết thúc khi ra mép phải · *Âm:* clip_086 f39–f49, road_curb trái (x ≈ 35–62) kết thúc ở f39 hay f49 (lệch 10 frame) · *Nguồn:* Road v2.0 (`taxonomy.py`), QCV-24 · v1.
4. **Bắt đầu track mới.** `[R-TRK-4]` Khi một phần tử mới lần đầu đạt ngưỡng kích thước ở mục 1, hoặc phần tử cũ quay lại sau > 5 frame bị che, thì phải mở track mới tại frame đầu tiên đạt ngưỡng; nhiều biển trên một cột là mỗi biển một track, đạt lệch ≤ 1 frame giữa các annotator. *Dương:* clip_086 f39, traffic_sign (x ≈ 969) mở track ngay frame đầu thấy rõ · *Âm:* clip_086 f39 và f44, vạch lane giữa (x ≈ 505) và lane phải (x ≈ 961) xuất hiện nhưng không mở track · *Nguồn:* Road v2.0 (`taxonomy.py`), QCV-24 · v1.
5. **Thuộc tính đổi theo thời gian.** `[R-LIGHT-1]` Khi đèn đổi màu thật, thì `traffic_light.color` phải đổi đúng frame đầu tiên thấy màu mới và giữ màu đó ≥ 3 frame; đèn lóa, bị che hoặc không đọc được màu ghi `unknown`; thuộc tính tĩnh (`lane.style`, `lane.color`, `traffic_sign.group`, `drivable.area_type`) giữ nguyên suốt track trừ khi vạch đổi kiểu thật. **(CR-01)** `lane.style` = `dashed` nếu trong đoạn vạch nhìn thấy có ≥ 1 khoảng không sơn dài ≥ 1/2 đoạn sơn liền kề, ngược lại `solid`; vạch mờ không xác định được thì lấy theo đoạn gần camera nhất và giữ cả track. Đạt 0 flicker (QCV-22) và kappa ≥ 0,8. *Dương:* clip_086 f39–f48, traffic_sign giữ `group` = `other` suốt 10 frame, 0 flicker · *Âm:* clip_086 f00–f06, vạch phải (x ≈ 780–880) cùng một vạch nhưng ghi `style` khác nhau giữa người gán · *Nguồn:* Road v2.0 (`taxonomy.py`), QCV-22 · v1.

6. **Làn bên cạnh (mới, CR-03).** `[R-AREA-1]` Khi có làn cùng chiều bên cạnh được ngăn bằng vạch làn hoặc dải phân cách, thì vẽ `drivable` riêng ghi `area_type` = `alternative` từ frame đầu thấy rộng ≥ 40 px, đạt IoU ≥ 0,5 so với team-gold. *Dương:* clip_086 f00–f12, vùng bên trái (x ≈ 173–313) · *Âm:* cùng vùng ghi `direct` hoặc bỏ trống · *Nguồn:* Road v2.0 (`taxonomy.py`) · v1.
## 3. Ca chưa rõ (để ngỏ, đã ghi vào `edge_cases.csv`)

- **EC-01** · `clip_086` · f00–f49: ban đêm, mặt đường bóng, ánh đèn phản chiếu trông giống vạch → có gán `lane` ở đoạn không chắc là vạch sơn không?
- **EC-02** · `clip_092` · f33: hai biển chung một cột (biển tròn đỏ trên, biển xanh dưới) → biển dưới là `mandatory` hay `supplementary`?
- **EC-03** · `clip_086` · f00–f49: vạch nét đứt mờ bị xe máy che liên tục → nối thành một polyline hay cắt thành từng đoạn?
- **EC-04** · `clip_086` · f00–f49: lề đường có xe máy đỗ kín → mép `drivable` theo mép vỉa hè hay theo hàng xe đỗ?
