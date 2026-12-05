# So với team-gold và quyết định

Team-gold: `N57_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N57_clip_086_giap | 0,88 | 15,0 | 6 | 2,56 |
| N57_clip_086_khang | 0,96 | 15,0 | 0 | 0,00 |
| N57_clip_086_phu | 0,83 | 14,0 | 11 | 4,93 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N57_clip_086_giap | drivable | 65 | 8 | 5 | 0,91 |
| N57_clip_086_giap | lane | 68 | 21 | 15 | 0,79 |
| N57_clip_086_giap | road_curb | 91 | 9 | 7 | 0,92 |
| N57_clip_086_giap | traffic_sign | 10 | 0 | 0 | 1,00 |
| N57_clip_086_khang | drivable | 70 | 0 | 0 | 1,00 |
| N57_clip_086_khang | lane | 82 | 1 | 1 | 0,99 |
| N57_clip_086_khang | road_curb | 83 | 2 | 15 | 0,91 |
| N57_clip_086_khang | traffic_sign | 10 | 0 | 0 | 1,00 |
| N57_clip_086_phu | drivable | 66 | 3 | 4 | 0,95 |
| N57_clip_086_phu | lane | 73 | 38 | 10 | 0,75 |
| N57_clip_086_phu | road_curb | 74 | 15 | 24 | 0,79 |
| N57_clip_086_phu | traffic_sign | 10 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N57_clip_086_giap | lane.style | 68 | 0,80 |
| N57_clip_086_giap | lane.color | 68 | 1,00 |
| N57_clip_086_giap | traffic_sign.group | 10 | 0,00 |
| N57_clip_086_khang | lane.style | 82 | 1,00 |
| N57_clip_086_khang | lane.color | 82 | 1,00 |
| N57_clip_086_khang | traffic_sign.group | 10 | 0,00 |
| N57_clip_086_phu | lane.style | 73 | 0,91 |
| N57_clip_086_phu | lane.color | 73 | 1,00 |
| N57_clip_086_phu | traffic_sign.group | 10 | 0,00 |

## Phiếu QC 2

Mẫu kiểm: 79 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 1 (1,3%) · lỗi nhẹ: 0 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 1,3% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 12 | 261 | Đã lấy mẫu |
| clip_023 | 12 | 168 | Đã lấy mẫu |
| clip_052 | 11 | 275 | Đã lấy mẫu |
| clip_083 | 10 | 274 | Đã lấy mẫu |
| clip_092 | 12 | 392 | Đã lấy mẫu |
| clip_126 | 12 | 175 | Đã lấy mẫu |
| clip_226 | 10 | 201 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `N57_clip_023_phu.xml` · `13c036eb4b52fd5ce94ddd022bf99e7c9536812d3e05c619fa509fa6447b687b`
- `N57_clip_052_phu.xml` · `b80bf47ce1e34b9ec883aea4fc5ccf36ed192b46e97c9fae2dd411acc287b996`
- `N57_clip_083_khang.xml` · `32694c4a5f4b5a58838da0a3e7d0cd7f1a5214a6d55eef38764a39485b7e4688`
- `N57_clip_086_giap.xml` · `4f4eeff8514ad6404913dec46cbcd1ed858d41d8226f2d2c517481d9e526340a`
- `N57_clip_086_khang.xml` · `22f639369c4f592b89ee75e857256e308043398fd8e6eb4d98a1b00a51257ba5`
- `N57_clip_086_phu.xml` · `9fe37e0bbe10b50d76da1ab010ee2ae9dba17e1e40633790540bb156c2f7f81b`
- `N57_clip_086_team-gold.xml` · `ff1e9c0ef0a44c10dcd608c1305c01e0b9881edf27f20e74c7065cb98ab822b5`
- `N57_clip_092_khang.xml` · `b777e60a1c1b82d9fbb8f0e6af9ab1c9244cacb3c731e03e0f51d7f57feab05b`
- `N57_clip_126_giap.xml` · `ed5f6c552157a3135199e957befdeb5a720f8bb2e16091549b2e195e3c91245b`
- `N57_clip_226_giap.xml` · `871ab612440993171dff89ada5ac065356d9a0ebb425aefd67e544fa0caf2343`
- `qc2_sheet.csv` · `b3e0f9b3b386d4a7a6e51bcb4aaef52e3ecd58741064f5fcd69b3ad13658e171`
