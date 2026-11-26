# Báo cáo Day 14 — Đàm Trần Minh Quang — 2A202603336

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603336`
- `seed_tag` trong `frames_A.txt`: `AC-_MUFc`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 45 | 10 | 18 | 32.5 |
| `best_config.json` | 36 | 11 | 17 | 30.30 |

- Tham số đã đổi trong `best_config.json`: score_thr: 0.3, min_points: 0
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 

- 15 cấu hình × 3 frame:

  {'score_thr': '0.1', 'min_points': '0'}  → chi phí 32.5
  
  {'score_thr': '0.1', 'min_points': '5'}  → chi phí 32.6
  
  {'score_thr': '0.1', 'min_points': '10'}  → chi phí 32.6
  
  {'score_thr': '0.2', 'min_points': '0'}  → chi phí 32.5
  
  {'score_thr': '0.2', 'min_points': '5'}  → chi phí 32.6
  
  {'score_thr': '0.2', 'min_points': '10'}  → chi phí 32.6
  
  {'score_thr': '0.3', 'min_points': '0'}  → chi phí 30.3
  
  {'score_thr': '0.3', 'min_points': '5'}  → chi phí 30.7
  
  {'score_thr': '0.3', 'min_points': '10'}  → chi phí 30.7
  
  {'score_thr': '0.4', 'min_points': '0'}  → chi phí 31.4
  
  {'score_thr': '0.4', 'min_points': '5'}  → chi phí 31.1
  
  {'score_thr': '0.4', 'min_points': '10'}  → chi phí 31.1
  
  {'score_thr': '0.5', 'min_points': '0'}  → chi phí 30.3
  
  {'score_thr': '0.5', 'min_points': '5'}  → chi phí 30.3
  
  {'score_thr': '0.5', 'min_points': '10'}  → chi phí 30.3

- Top 10 (ghi đủ ở d14_2A202603336\sweep.csv):

    30.30  xóa  36 thêm  11 sửa  17  {'score_thr': '0.3', 'min_points': '0'}
  
    30.30  xóa  16 thêm  20 sửa  11  {'score_thr': '0.5', 'min_points': '0'}
  
    30.30  xóa  16 thêm  20 sửa  11  {'score_thr': '0.5', 'min_points': '5'}
  
    30.30  xóa  16 thêm  20 sửa  11  {'score_thr': '0.5', 'min_points': '10'}
  
    30.70  xóa  34 thêm  12 sửa  17  {'score_thr': '0.3', 'min_points': '5'}
  
    30.70  xóa  34 thêm  12 sửa  17  {'score_thr': '0.3', 'min_points': '10'}
  
    31.10  xóa  27 thêm  17 sửa  12  {'score_thr': '0.4', 'min_points': '5'}
  
    31.10  xóa  27 thêm  17 sửa  12  {'score_thr': '0.4', 'min_points': '10'}
  
    31.40  xóa  28 thêm  17 sửa  12  {'score_thr': '0.4', 'min_points': '0'}
  
    32.50  xóa  45 thêm  10 sửa  18  {'score_thr': '0.1', 'min_points': '0'}
    
- Cấu hình tốt nhất → d14_2A202603336\best_config.json

- Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):

  s01f00: cấu hình chọn {'score_thr': '0.3', 'min_points': '5'} → 14.2 (tốt nhất có thể 12.3)
  
  s02f14: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.6 (tốt nhất có thể 7.3)
  
  s03f11: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 9.5 (tốt nhất có thể 8.8)

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình ổn định nhưng tôi không chọn vì thừa nhiều box.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603336/compare/s01f00.jpg)
![so sánh](../../d14_2A202603336/compare/s02f14.jpg)
![so sánh](../../d14_2A202603336/compare/s03f11.jpg)

- `scripts/pp_compare.py` báo giảm 7% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự doán đúng vì số box đã giảm đi so với cấu hình gốc và ít phải sửa.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 194 | 7 | 44 | 87.2 |

- Loại box tốn công sửa nhất ở tập B: car, cyclist.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): Chỉ có 3 frame tune nên cấu hình cuối cùng chưa phải cấu hình tốt nhất, Model KITTI không có Truck/Bus nên phải gán tay.
