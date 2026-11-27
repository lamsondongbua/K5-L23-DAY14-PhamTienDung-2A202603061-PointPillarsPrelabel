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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Chỉ có 3 frame ở tập A để chọn cấu hình, nên cấu hình tốt nhất có thể chỉ hợp với 3 frame này (leave-one-out chỉ kiểm tra được phần nào).
- Mô hình huấn luyện trên KITTI nên không có lớp Truck/Bus, các vật thể này bị gán sai lớp và phải sửa tay.
- Chi phí là công thức tính từ số xóa, thêm, sửa, chưa phải thời gian sửa thật của người gán nhãn.
