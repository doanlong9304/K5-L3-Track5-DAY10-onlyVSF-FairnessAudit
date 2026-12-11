# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---:|---:|---:|---:|---:|---:|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Theo tỷ lệ duyệt ngang nhau (DP), mô hình đạt tiêu chí công bằng trên mẫu này vì cả hai nhóm đều có 5/10 người được duyệt (0.50).
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Theo cơ hội ngang nhau (EO), mô hình không đạt tiêu chí vì tỷ lệ đủ điều kiện khác nhau (Nam 0.50, Nữ 0.80), nên cùng duyệt 5 người đủ điều kiện cho mỗi nhóm vẫn cho TPR khác nhau (Nam 1.00, Nữ 0.63).
