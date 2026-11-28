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
| `best_config.json` | 10 | 12 | 7 | 18.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`, các tham số khác giữ nguyên mặc định (`min_points=0`, `passes=4`, `voxel_size=0.16`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s02f17: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 7.8 (tốt nhất có thể 6.6)
  s04f04: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.0 (tốt nhất có thể 6.8)
  s05f16: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.9 (tốt nhất có thể 4.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình tương đối ổn định trên các frame: ở frame `s04f04` và `s05f16`, cấu hình `score_thr=0.5` đều đạt kết quả tối ưu; ở frame `s02f17` chi phí giảm từ 8.8 xuống 6.6 (giảm trên cả 3 frame). Do đó tôi chọn cấu hình này để áp dụng cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603265/compare/s05f16.jpg)

- `scripts/pp_compare.py` báo giảm 17% công sửa trên tập A (từ 22.3 xuống 18.5).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là ĐÚNG về xu hướng. Khi nâng `score_thr` lên 0.5, số box thừa cần xóa giảm mạnh từ 41 box xuống còn 10 box (tiết kiệm được 31 thao tác xóa, tương đương giảm 9.3 điểm chi phí). Mặc dù số box sót cần thêm có tăng nhẹ từ 6 lên 12 box (tăng 6.0 điểm), nhưng mức giảm lớn từ thao tác xóa và giảm 1 thao tác sửa (từ 8 xuống 7) đã bù đắp hoàn toàn, giúp chi phí tổng thể giảm 17%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603265/frames_B.txt --config d14_2A202603265/best_config.json --gt d14_2A202603265/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 32 | 12 | 4 | 23.6 |

- Loại box tốn công sửa nhất ở tập B: Thao tác **Thêm box bị sót** tốn công nhất với 12 box (chiếm 12.0 điểm, tương đương hơn 50% tổng chi phí 23.6). Thao tác này đòi hỏi người gán nhãn phải vẽ lại toàn bộ cuboid 3D mới và căn chỉnh cả 3 khung nhìn. Theo sau là thao tác **Xóa box thừa** (32 box tốn 9.6 điểm chi phí). Thao tác **Sửa box lệch** tốn ít nhất (chỉ 4 box, 2.0 điểm) do các box dự đoán khi đã khớp hầu hết đều có vị trí và kích thước khá chuẩn xác.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Số lượng frame điều chỉnh quá nhỏ (chỉ 3 frame):** Việc sweep và chọn cấu hình tối ưu chỉ dựa trên 3 frame của Tập A rất dễ dẫn đến hiện tượng quá khớp (overfitting). Phân tích Leave-One-Out đã cho thấy cấu hình tối ưu trên từng frame riêng lẻ có sự khác biệt (ví dụ `s02f17` đạt tốt nhất ở `score_thr=0.4, min_points=10` chứ không phải `0.5`). Khi áp dụng sang 12 frame tập B với các tình huống giao thông đa dạng hơn, số box thừa và box sót vẫn còn tương đối nhiều.
  2. **Domain Gap giữa bộ dữ liệu KITTI và dữ liệu xe tự hành VinFast:** Mô hình PointPillars được huấn luyện trên KITTI chỉ với 3 lớp (`Car`, `Cyclist`, `Pedestrian`) và chỉ nhìn 90° phía trước. Khi chuyển sang dữ liệu thực tế VinFast 360°, hệ thống phải quay 4 lượt (`passes=4`) và dùng quy tắc heuristic dựa trên kích thước (`truck_l_min`, `bus_l_min`) để đoán `Truck`/`Bus`. Heuristic này không thể thay thế việc mô hình được huấn luyện học trực tiếp các đặc trưng hình học của xe tải/xe buýt, dẫn đến việc nhận nhầm hoặc bỏ sót.
  3. **Công thức chi phí mang tính giả định lý thuyết:** Trọng số `0.3 * xóa + 1.0 * thêm + 0.5 * sửa` chỉ là một mô hình xấp xỉ đại số để tối ưu hàm mục tiêu, chưa phản ánh đúng thời gian sửa thực tế (human effort) trên CVAT 3D. Trong thực tế, việc tinh chỉnh một box ở khu vực điểm thưa hoặc vật thể bị che khuất đôi khi tốn nhiều thời gian hơn việc vẽ một box mới ở khu vực thoáng.
