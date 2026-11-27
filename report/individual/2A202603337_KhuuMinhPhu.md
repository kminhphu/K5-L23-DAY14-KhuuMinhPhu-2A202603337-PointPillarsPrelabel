# Báo cáo Day 14 — Khưu Minh Phú — 2A202603337

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `337`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr (tăng từ 0.1 lên mức vừa phải khoảng 0.2–0.3) kết hợp với min_points (lên 5).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn ảnh BEV tập A, số box thừa cần xóa nhiều hơn số box bị sót (có tới 21 box thừa cần xóa chiếm 6.3/8.3 chi phí, trong khi chỉ có 2 box bị sót cần thêm). Đa số box thừa nằm ở vùng cây cối, lề đường có độ tin cậy (score) thấp và ít điểm LiDAR, nên tăng score_thr và min_points sẽ lọc bỏ được nhiều box thừa, giúp giảm mạnh chi phí xóa mà ít làm mất box thật.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc |21 |2 |0 |8.3 |
| `best_config.json` |16 |2 |0 |6.8 |

- Tham số đã đổi trong `best_config.json`: score_thr: 0.1 -> 0.2 (giữ min_points = 0).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 
    + s01f14: cấu hình chọn {'score_thr': '0.2', 'min_points': '0'} → 4.0 (tốt nhất có thể 3.5)
  
    + s03f00: cấu hình chọn {'score_thr': '0.2', 'min_points': '0'} → 2.2 (tốt nhất có thể 1.9)

    + s04f51: cấu hình chọn {'score_thr': '0.2', 'min_points': '10'} → 2.3 (tốt nhất có thể 0.6)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình {'score_thr': 0.2, 'min_points': 0} được chọn nhất quán ở 2/3 lượt leave-one-out (s01f14 và s03f00 đều rất gần mức tốt nhất oracle 3.5 và 1.9), riêng lượt bỏ s04f51 thì 2 frame kia chọn min_points=10 làm s04f51 bị sót box ở xa (chi phí 2.3 so với oracle 0.6); tôi vẫn chọn best_config.json (score_thr=0.2, min_points=0) vì nó giảm được 5 box thừa trên tập A mà không làm mất thêm vật thể thật nào.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_337/compare/s04f51.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) 18% công sửa trên tập A (từ 8.3 xuống 6.8).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: 
    + Phần đúng: Dự đoán tăng score_thr lên 0.2 là đúng vì đã lọc bỏ được 5 box thừa (số box Xóa giảm từ 21 xuống 16, riêng trên frame s04f51 giảm từ 7 xuống 2 box xóa) trong khi số box Thêm vẫn giữ nguyên là 2 (không làm sót thêm box thật).
    + Phần sai : Dự đoán kết hợp tăng min_points=5 chưa tối ưu trên tập A vì ở score_thr=0.2, khi tăng min_points lên 5 thì chỉ giảm thêm 2 box Xóa (16 -> 14, giảm 0.6 điểm) nhưng lại làm sót thêm 1 box thật cần Thêm (2 -> 3, tăng 1.0 điểm), làm tổng chi phí tăng từ 6.8 lên 7.2.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_337/frames_B.txt --config d14_337/best_config.json --gt d14_337/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
|255 |6 |5 |85.0 |

- Loại box tốn công sửa nhất ở tập B: 
    + Xét về tổng điểm chi phí công thức: box thừa cần Xóa chiếm phần lớn nhất (255 box × 0.3 = 76.5 / 85.0 chi phí, chủ yếu là các box Car và Cyclist dự đoán nhầm vào cây cối, dải phân cách hai bên đường).
    + Xét về thời gian thao tác tay trên mỗi box: 6 box bị sót cần Thêm và 5 box cần Sửa  tốn nhiều thao tác căn chỉnh trên 3 mặt chiếu Top/Side/Front hơn mỗi lần bấm xóa.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
    + Tập A dùng để tune chỉ có 3 frame nên mẫu nhỏ, dễ bị overfit vào đặc điểm cảnh của 3 frame đó; khi áp dụng score_thr=0.2 sang 12 frame tập B thì vẫn còn nhiều box thừa (255 box cần xóa).

    + Mô hình PointPillars pre-trained gốc được huấn luyện trên tập KITTI (chỉ có 3 lớp Car, Cyclist, Pedestrian và góc nhìn phía trước), không được học trực tiếp đặc trưng của Truck/Bus trên LiDAR 360° của VF (chỉ dựa vào luật kích thước hậu xử lý) và dễ nhận nhầm bụi cây/vật cản ven đường thành Car hoặc Cyclist.

    + Chỉ số correction_cost (0.3·xóa + 1.0·thêm + 0.5·sửa) chỉ là công thức ước lượng tuyến tính số thao tác trong bán kính 50 m, không phản ánh chính xác thời gian sửa nhãn thực tế tính bằng giây/giờ của người gán nhãn.
