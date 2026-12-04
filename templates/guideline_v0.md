# Guideline v0 · Nhóm 37 · Road v2.0 · Ngày 04/12/2026

> Tối đa một trang. Xuất PDF khi nộp (`guideline_v0.pdf`). Chỉ gán phần tử đường, tuyệt đối không gán xe, người.

## 1. Lớp cốt lõi (5 lớp) và lý do

Dùng 5 lớp đã chọn dưới đây xuyên suốt cả hai vòng gắn nhãn trên các clip của nhóm (đại diện cho hạ tầng giao thông hỗn hợp đặc trưng tại Việt Nam):

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| `drivable` | Polygon | `surface_type`, `occluded` | Xác định không gian di chuyển cốt lõi trên các tuyến đường Việt Nam thường thiếu vạch kẻ hoặc bị xe máy lấn chiếm. |
| `lane` | Polyline | `line_type`, `color`, `occluded` | Phân chia luồng di chuyển cơ bản, bao gồm cả vạch sơn trắng/vàng kẻ sát mép vỉa hè để giới hạn phần đường xe chạy. |
| `road_curb` | Polyline | `curb_type`, `occluded` | Chỉ dùng làm ranh giới vật lý ngăn cách lòng đường và vỉa hè tại các đoạn **không có** vạch sơn trắng/vàng kẻ sát mép. |
| `traffic_light` | BBox | `color`, `bulb_type`, `occluded` | Yếu tố điều tiết giao thông trọng yếu tại các nút giao trong clip, có trạng thái biến đổi động theo thời gian. |
| `crosswalk` | Polygon | `marking_state`, `occluded` | Điểm giao cắt phổ biến trước các nút giao, dễ bị che khuất bởi dòng phương tiện dừng chờ đèn đỏ. |

## 2. Năm quy tắc quan trọng nhất cho video

1. **ID ổn định:** `[R-TRK-01]` Khi một phần tử đường (`lane`, `road_curb`, `crosswalk`, `traffic_light`) xuất hiện liên tục qua các frame trong cùng một clip, thì `track_id` của đối tượng đó phải giữ nguyên không đổi từ lúc xuất hiện đến khi biến mất hoàn toàn, đạt tỷ lệ giữ ID chính xác 100% (không nhảy ID khi camera rung lắc).

2. **Khi bị che:** `[R-TRK-02]` Khi phương tiện (xe máy, ô tô, xe buýt) hoặc người đi bộ che khuất từ 30% đến 90% diện tích/chiều dài phần tử đường, thì hình học phải được nội suy nối liền phần bị che dựa trên ngữ cảnh mặt đường và bật thuộc tính `occluded = true`, đạt sai số vị trí đường nội suy dưới 5 pixels so với thực tế.

3. **Khi nào kết thúc một track:** `[R-TRK-03]` Khi phần tử đường đi ra khỏi khung hình (out-of-view) hoặc bị che khuất hoàn toàn (>90% diện tích/chiều dài) trong hơn 15 frame liên tiếp mà không thể nội suy chính xác, thì track hiện tại phải được đánh dấu kết thúc (`end_track`) ở frame cuối cùng còn nhìn thấy rõ, đạt độ trễ kết thúc không quá 1 frame.

4. **Khi nào bắt đầu track mới (và ranh giới mép đường):** `[R-LANE-01]` Khi ranh giới giữa lòng đường và vỉa hè có kẻ sẵn vạch sơn trắng/vàng, thì phải gán lớp `lane` theo vạch sơn và **không** vẽ đè `road_curb`; chỉ khởi tạo track `road_curb` mới tại các đoạn đường không có vạch sơn sát mép (hoặc khi phần tử mới đi vào khung hình >20 pixels), đạt độ chính xác phân tách 100% giữa `lane` và `road_curb`.

5. **Thuộc tính đổi theo thời gian:** `[R-LIGHT-01]` Khi đèn giao thông (`traffic_light`) chuyển màu hoặc vạch kẻ đường (`lane`) thay đổi tính chất từ nét đứt sang nét liền dọc theo chiều di chuyển, thì thuộc tính `color` hoặc `line_type` phải được cập nhật ngay tại frame xảy ra sự chuyển đổi trong khi vẫn giữ nguyên `track_id`, đạt độ chính xác chuyển trạng thái đúng ngay tại frame biến đổi (±1 frame).

## 3. Ca chưa rõ (để ngỏ, ghi vào `edge_cases.csv`)

- **Vạch sơn sát mép bị mờ đứt đoạn ngắn:** Khi vạch trắng/vàng sát vỉa hè bị bong tróc hoặc mờ một đoạn ngắn (2–3m) rồi lại tiếp tục, chưa rõ nên nội suy nối liền track `lane` (`occluded/faded`) hay ngắt `lane` để chèn một đoạn `road_curb` ngắn ở giữa.
- **Vùng `drivable` tại hẻm nhỏ / vỉa hè thấp:** Xe máy tại Việt Nam thường xuyên leo lên vỉa hè vát thấp hoặc đi vào ngõ nhỏ không có `road_curb` rõ ràng; cần thống nhất ranh giới polygon `drivable` có bao gồm phần lề đường bằng phẳng hay không.
- **Dải phân cách mềm (cọc tiêu nhựa / rào chắn di động):** Khi rào chắn công trình hoặc cọc tiêu di động đặt giữa đường làm thu hẹp lòng đường tạm thời, chưa rõ nên cắt vùng `drivable` né vật cản hay vẽ trùm qua và gắn cờ `occluded`.