# Báo cáo Day 14 — LEQUANGTUAN — 2A202603052

- Mã học viên dùng với `--student`: `186`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ 0,1 (mặc định) lên khoảng 0,30; giữ `min_points` = 0.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Cấu hình gốc thừa nhiều hơn sót (xóa 34, thêm 10). Khi sửa trên CVAT, tôi thấy phần lớn hộp có score thấp là hộp thừa: trong 11 hộp score dưới 0,3 thì 10 hộp nằm trên bụi cây, gốc cây, taluy, chỉ 1 hộp là người thật. Ngược lại, số điểm LiDAR không tách được hộp thừa với vật thật: hộp thừa nằm trên cây, hàng rào nên có nhiều điểm (khoảng 60–100, có hộp hơn 1.000), còn xe hoặc người ở xa chỉ có 25–50 điểm. Vì vậy tôi đoán nâng `score_thr` sẽ bớt nhiều lần xóa mà chỉ mất ít vật thật, còn nâng `min_points` sẽ xóa nhầm vật thật ở xa và làm tăng số hộp phải thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
| --- | ---: | ---: | ---: | ---: |
| Gốc | 34 | 10 | 11 | 25.7 |
| `best_config.json` (`score_thr`=0.3, `min_points`=0) | 23 | 11 | 10 | 22.9 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.3. `min_points` giữ 0; các tham số khác giữ mặc định.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```
s01f43: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 9.0 (tốt nhất có thể 9.0)
s03f10: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 9.6 (tốt nhất có thể 7.7)
s04f00: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 6.2 (tốt nhất có thể 5.1)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình chưa thật sự ổn định. Leave-one-out chọn `score_thr` = 0.3 ở 2/3 lần, nhưng chỉ ở s01f43 cấu hình được chọn mới tốt hơn gốc (9,0 so với 11,4); ở s04f00 nó chỉ bằng gốc (6,2), còn khi bỏ s03f10 ra thì script chọn 0.5 và cho chi phí 9,6, tệ hơn cả gốc (8,1). Như vậy mức giảm tổng 25,7 → 22,9 chủ yếu đến từ s01f43. Tôi vẫn chọn 0.3 cho tập B vì đây là cấu hình có chi phí tổng thấp nhất và được chọn nhiều nhất trong leave-one-out, còn ngưỡng 0.4–0.5 làm số hộp phải thêm tăng mạnh (16–20 so với 11) do cắt mất vật thật. `min_points` 0–10 không đổi kết quả nên giữ 0. Rủi ro là chỉ có 3 frame để tune, nên trên tập B mức giảm có thể nhỏ hơn hoặc không có.

## 3. Trước/sau (bước 8)

![so sánh s01f43](../../d14_186/compare/s01f43.jpg)

- `scripts/pp_compare.py` báo giảm 11% công sửa trên tập A (`score_thr`: 0.1 → 0.3).

| Frame | Chi phí gốc | Cấu hình đã chọn |
| --- | ---: | ---: |
| s01f43 | 11.4 | 9.0 |
| s03f10 | 8.1 | 7.7 |
| s04f00 | 6.2 | 6.2 |
| **Tổng** | **25.7** | **22.9** |

- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng một phần.**
  - **`score_thr` = 0,3:** đúng là ngưỡng tốt nhất. Xóa giảm 34 → 23, chỉ mất 1 vật thật (thêm 10 → 11), chi phí 25,7 → 22,9. Nhưng phần giảm gần như chỉ đến từ s01f43; s04f00 không đổi vì không có hộp nào dưới 0,3.
  - **Ngưỡng cao hơn:** 0,4–0,5 bớt xóa thêm nữa nhưng mất nhiều vật thật (thêm 16–20), mà mỗi lần thêm đắt gấp hơn 3 lần một lần xóa.
  - **`min_points`:** chưa kiểm chứng được, vì mức 0–10 không cắt hộp nào. Cần thử 20–100.
  - **Chưa lường trước:** hộp thừa score cao (trên xe ego, trên rào và cây) không lọc được bằng `score_thr`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_186/frames_B.txt --config d14_186/best_config.json --gt d14_186/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 139 | 44 | 12 | 91.7 |

- Loại box tốn công sửa nhất ở tập B: **hộp bị sót** — 44 hộp × 1,0 = 44,0 điểm (48% chi phí), chủ yếu Pedestrian (24) và Cyclist (11), tập trung ở s02f11 (20 hộp thêm) và s03f21 (15 hộp thêm), nơi có nhóm người đi bộ mà model không bắt được. Đứng thứ hai là **hộp thừa**: 139 hộp × 0,3 = 41,7 điểm (45%), phần lớn là Car (104) nằm trên cây, bụi, lan can, dải phân cách và trên chính xe ego. Hộp cần sửa chỉ có 12 (6,0 điểm).

## 5. Giới hạn

- **Chỉ 3 frame để tune.** Leave-one-out cho thấy `score_thr` = 0,3 chỉ thắng cấu hình gốc ở s01f43; mức giảm 11% trên tập A không chắc lặp lại ở tập B.
- **Model học trên KITTI** (LiDAR 64 tia, 3 lớp): không có Truck/Bus và sót nhiều người đi bộ, xe máy. Ở tập B, hộp sót chiếm 48% chi phí, chủ yếu Pedestrian và Cyclist; hộp thừa có score cao (trên cây, lan can, xe ego) không lọc được bằng `score_thr`.
- **Chi phí là công thức** (0,3 / 1,0 / 0,5), không phải thời gian sửa thật, nên không quy đổi được thành giờ công.
- **Nhãn tham chiếu do tôi tự sửa** nên có thể còn sai, nhất là vật ở xa, thưa điểm hoặc khó phân lớp (van chở người hay chở hàng, người dắt xe hay đang lái xe). Hộp bị dời xa (BEV IoU < 0,3) bị tính thành 1 xóa + 1 thêm thay vì 1 sửa.
- **Công cụ hỗ trợ (khai theo RULES):** tôi dùng trợ lý AI để hướng dẫn cài đặt môi trường, giải thích lệnh, tham số và cách nộp bài, thống kê số liệu (score, số điểm, kích thước hộp so với bảng tham chiếu) để rà soát nhãn, và sửa câu chữ báo cáo.
