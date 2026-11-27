# Báo cáo Day 14 — Phạm Tiến Dũng — 2A202603061

- Mã học viên dùng với `--student`: `061`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.3–0.4). `min_points` (5–10) là tham số phụ.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ở cấu hình gốc (`score_thr=0.1`, `min_points=0`), mô hình dự đoán 94 box trong khi nhãn tham chiếu chỉ có 32. Số đo tập A: xóa 65, thêm 3, sửa 9, chi phí 27.0. Công sửa chủ yếu là xóa box thừa, box sót rất ít. Trên ảnh BEV trong `png_A/` (ví dụ s03f47 có 40 box, trong đó 12 Cyclist so với 1 Pedestrian) tôi thấy nhiều box thừa có điểm thấp hoặc nằm ở vùng xa, ít điểm LiDAR. Vì vậy tôi dự đoán tăng `score_thr` sẽ loại phần lớn box thừa, còn số box sót tăng thêm sẽ nhỏ vì hiện chỉ thêm 3. `min_points` giúp loại thêm box thưa điểm nhưng tác động nhỏ hơn. Rủi ro: `score_thr` quá cao sẽ mất vật thể thật ở xa và làm tăng số box phải thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 65 | 3 | 9 | 27.0 |
| `best_config.json` | 16 | 4 | 9 | 13.3 |

- Tham số đã đổi trong `best_config.json`: chỉ `score_thr` đổi từ 0.1 lên 0.5. `min_points` giữ 0 (ba giá trị 0, 5, 10 cho cùng chi phí 13.3 ở `score_thr=0.5`). Các tham số còn lại giữ mặc định.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```
  s03f47: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.1 (tốt nhất có thể 4.1)
  s04f29: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.3 (tốt nhất có thể 4.3)
  s05f19: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.9 (tốt nhất có thể 4.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có. Cả 3 lượt leave-one-out đều chọn lại `score_thr=0.5` và chi phí trên frame bỏ ra bằng đúng `oracle` (4.1, 4.3, 4.9), nên không có dấu hiệu cấu hình chỉ hợp với hai frame dùng để chọn. Ở mọi frame, chi phí giảm đều khi tăng `score_thr` (ví dụ s03f47: 12.5 ở 0.1 xuống 4.1 ở 0.5), và số hộp xóa giảm từ 65 xuống 16 trong khi số hộp thêm chỉ tăng từ 3 lên 4. Tôi chọn cấu hình này vì cải thiện nhất quán trên cả 3 frame. Lưu ý `score_thr=0.5` nằm ở mép lưới (giá trị lớn nhất đã thử), nên có thể giá trị cao hơn còn tốt hơn nhưng tôi chưa kiểm tra; ngoài ra chỉ có 3 frame nên kết luận còn hạn chế.

## 3. Trước/sau (bước 8)

![so sánh s03f47](../../d14_061/compare/s03f47.jpg)

- `scripts/pp_compare.py` báo giảm 51% công sửa trên tập A (chi phí 27.0 xuống 13.3). Theo từng frame: s03f47 12.5 → 4.1, s04f29 6.1 → 4.3, s05f19 8.4 → 4.9.
- Dự đoán ở mục 1 đúng hướng nhưng sai mức. Tôi dự đoán `score_thr` là tham số giảm công sửa nhiều nhất và nên tăng lên khoảng 0.3–0.4; kết quả `score_thr` đúng là tham số quyết định (`min_points` gần như không ảnh hưởng), nhưng cấu hình tốt nhất là 0.5, cao hơn dự đoán. Giải thích bằng số box: số box phải xóa giảm từ 65 xuống 16 (bớt 49 box thừa), trong khi số box phải thêm chỉ tăng từ 3 lên 4 và số box phải sửa giữ nguyên 9. Điều này khớp nhận định ban đầu rằng công sửa chủ yếu đến từ box thừa điểm thấp và số box sót tăng thêm rất nhỏ. Tôi đã đánh giá thấp lượng box thừa điểm thấp: ở `score_thr=0.4` vẫn còn 32 box phải xóa, và chỉ khi lên 0.5 mới còn 16. Dự đoán về `min_points` là tham số phụ cũng đúng.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_061/frames_B.txt --config d14_061/best_config.json --gt d14_061/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 60 | 13 | 19 | 40.5 |

- Loại box tốn công sửa nhất ở tập B: Hộp thừa cần xóa (60 trên tổng 92 thao tác xóa, thêm, sửa; tức khoảng 65%). Sau khi tune, mô hình dự đoán 182 box trong khi nhãn tham chiếu có 135 box (khớp 122), nên vẫn còn thừa khoảng 47 box. Frame tốn công nhất là s01f01 (chi phí 9.3, xóa 6, thêm 6, sửa 3), sau đó là s01f24 (6.9). Box bị sót chỉ chiếm 13 thao tác thêm và tập trung ở vài frame (s01f01 thêm 6, s01f24 thêm 2, s02f10 thêm 2, s05f46 thêm 2), cho thấy `score_thr=0.5` loại được nhiều box thừa nhưng bỏ sót một số vật thể thật ở một vài frame. Kết quả đo hiện tại chưa tách theo từng lớp nên tôi không kết luận được lớp nào (Car, Cyclist hay Pedestrian) tốn công sửa nhất.

## 5. Giới hạn

- Chỉ có 3 frame ở tập A để chọn cấu hình, nên cấu hình tốt nhất có thể chỉ hợp với 3 frame này (leave-one-out chỉ kiểm tra được phần nào).
- Mô hình huấn luyện trên KITTI nên không có lớp Truck/Bus, các vật thể này bị gán sai lớp và phải sửa tay.
- Chi phí là công thức tính từ số xóa, thêm, sửa, chưa phải thời gian sửa thật của người gán nhãn.
