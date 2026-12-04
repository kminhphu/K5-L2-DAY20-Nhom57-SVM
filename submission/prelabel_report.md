# Báo cáo pre-label

- Model: Mask2Former + Grounding DINO
- Pre-label: N57_clip_023_model.xml (9 track)
- Đã sửa: N57_clip_023_review.xml (6 track)
- Đã review: 9/9 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 2 (22%) | 4 (44%) | 3 (33%) | 0 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

Không có.

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 0 | 0 | drivable | hình |
| accept | 1 | 1 | lane | — |
| edit | 2 | 2 | road_curb | hình, occluded |
| edit | 5 | 3 | road_curb | hình |
| edit | 6 | 4 | road_curb | hình |
| accept | 7 | 5 | traffic_sign | — |
| delete | 3 | — | road_curb | — |
| delete | 4 | — | road_curb | — |
| delete | 8 | — | road_curb | — |
