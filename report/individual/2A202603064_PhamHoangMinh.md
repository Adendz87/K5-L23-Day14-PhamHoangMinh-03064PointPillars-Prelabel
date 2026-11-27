# Báo cáo Day 14 — Pham Hoang Minh — 2A202603064

- Mã học viên dùng với `--student`: `064`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr và min_points.
- Vì sao: Quan sát BEV tập A cho thấy có nhiều box dự đoán nằm ở vị trí không có vật thể. Kết quả đối chiếu cũng ghi nhận 56 box cần xóa, trong khi chỉ có 4 box cần thêm. Vì vậy, tôi dự đoán tăng ngưỡng score_thr và min_points có thể giúp loại bớt các box dự đoán thừa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 56 | 4 | 1 | 21.3 |
| `best_config.json` | 11 | 7 | 0 | 10.3 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ 0.1 lên 0.5; `min_points` giữ nguyên 0.
- Kết quả leave-one-out:
  - `s01f18`: chọn `score_thr=0.5`, `min_points=0`, chi phí 3.8 (tốt nhất có thể 3.1).
  - `s03f31`: chọn `score_thr=0.4`, `min_points=0`, chi phí 5.3 (tốt nhất có thể 4.2).
  - `s04f45`: chọn `score_thr=0.5`, `min_points=0`, chi phí 2.3 (tốt nhất có thể 2.3).
- Cấu hình không hoàn toàn ổn định trên từng frame vì leave-one-out chọn ngưỡng `score_thr` khác nhau. Tôi vẫn chọn `score_thr=0.5`, `min_points=0` vì đây là cấu hình có tổng chi phí thấp nhất trên toàn bộ tập A. Ba mức `min_points` đều cho cùng chi phí 10.3 khi `score_thr=0.5`.

## 3. Trước/sau (bước 8)

![So sánh s01f18](../../d14_064/compare/s01f18.jpg)

![So sánh s03f31](../../d14_064/compare/s03f31.jpg)

![So sánh s04f45](../../d14_064/compare/s04f45.jpg)

- `scripts/pp_compare.py` báo chi phí sửa giảm từ 21.3 xuống 10.3, tương đương giảm khoảng 52% trên tập A.
- Dự đoán ở mục 1 đúng một phần. Việc tăng `score_thr` từ 0.1 lên 0.5 giúp giảm số box cần xóa từ 56 xuống 11. Tuy nhiên, số box cần thêm tăng từ 4 lên 7, còn số box cần sửa giảm từ 1 xuống 0. `min_points` không tạo ra khác biệt về chi phí ở cấu hình tốt nhất. Vì vậy, yếu tố có tác động rõ rệt nhất trong kết quả sweep là `score_thr`.

## 4. Tập B

Kết quả đánh giá trên 12 frame bằng cấu hình đã tune:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 52 | 18 | 3 | 35.1 |

- Loại box tốn công sửa nhất ở tập B: Chưa xác định được theo từng lớp vì kết quả đánh giá hiện tại chỉ cung cấp thống kê tổng hợp.

## 5. Giới hạn

- Tập A chỉ có 3 frame dùng để tune tham số nên cấu hình tốt nhất có thể chưa tối ưu cho mọi tình huống trong tập dữ liệu.
- Mô hình PointPillars sử dụng các lớp KITTI gồm Car, Pedestrian và Cyclist, nên không nhận diện riêng được các loại phương tiện ngoài phạm vi lớp đã huấn luyện như Truck hoặc Bus.
- Chi phí sửa là điểm số tính theo công thức của bài lab, không phản ánh trực tiếp thời gian thao tác thực tế của người gán nhãn.
