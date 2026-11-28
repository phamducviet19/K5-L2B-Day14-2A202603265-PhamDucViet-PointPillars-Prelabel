# Báo cáo Day 14 — Phạm Đức Việt — 2A202603265

- Mã học viên dùng với `--student`: `2A202603265`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Nâng ngưỡng `score_thr` lên khoảng 0.2 - 0.3 (hoặc kết hợp tăng `min_points=5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV và kết quả đối chiếu 3 frame tập A (`s02f17`, `s04f04`, `s05f16`), mô hình ban đầu sinh ra 84 box dự đoán nhưng nhãn thật sau khi sửa chỉ có 49 box. Số box thừa lên tới 41 box (chiếm gần một nửa dự đoán), trong khi số box bị sót chỉ có 6 box. Ở cấu hình mặc định (`score_thr=0.1`, `min_points=0`), model rất nhạy nên bắt nhầm nhiều cụm điểm thưa thớt bên lề đường thành vật thể. Do đó, tăng `score_thr` và/hoặc lọc `min_points=5` sẽ giúp loại bỏ được phần lớn 41 box thừa này mà ít ảnh hưởng đến các vật thể thật, giúp tiết kiệm đáng kể chi phí xóa (hiện đang chiếm tới 12.3 điểm trong tổng chi phí 22.3).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 41 | 6 | 8 | 22.3 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603265/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603265/frames_B.txt --config d14_2A202603265/best_config.json --gt d14_2A202603265/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
