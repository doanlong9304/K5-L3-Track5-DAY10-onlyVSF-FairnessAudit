# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast v2 (Duyệt nhanh hồ sơ tài xế, mã A10 trong sổ đăng ký AI), kiểm định ngày 2026-12-11.
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: hồi quy logistic, ngưỡng duyệt 0.5 chung cho mọi người (không có ngưỡng riêng theo nhóm, không cân lại trọng số). Bốn đặc trưng: diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe (`ket-qua/v2-mo-hinh.json`). Đã bỏ khỏi v1: gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi.

## 2. Mục đích sử dụng

- Dùng cho: đề xuất duyệt hay từ chối hồ sơ ứng tuyển tài xế để nhân viên tuyển dụng xem xét; nhân viên tuyển dụng quyết định cuối.
- Không được dùng cho: tự động từ chối mà không có người xem lại; đánh giá, xếp hạng, sa thải tài xế đang làm việc; định giá, chia cuốc xe; dùng cho thị trường hay nhóm ứng viên khác với dữ liệu huấn luyện (ví dụ ứng viên ở nước khác).

## 3. Nhóm người được đánh giá

- Ứng viên tài xế ứng tuyển vào CaseCo. Kiểm định công bằng theo ba thuộc tính: giới tính (Nam n = 855, Nữ n = 122), nhóm tuổi (dưới 50 n = 937, 50 trở lên n = 40, nhóm nhỏ), khu vực sống (NOI_THANH n = 427, NGOAI_THANH n = 358, TINH_LAN_CAN n = 192). Các thuộc tính này chỉ dùng để đo công bằng, không phải đầu vào của v2.

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: độ chính xác 0.692 so với quyết định cũ của nhân viên (đây không phải thước đo trung lập vì nhãn có thể đã thiên lệch), tỷ lệ duyệt chung 0.550. Chỉ số công bằng chính: DI (tỷ số tỷ lệ duyệt nhóm thấp nhất / nhóm cao nhất), ngưỡng chấp nhận 0.8 cho mọi thuộc tính. v2: DI giới tính 0.91, DI nhóm tuổi 0.95, DI khu vực 0.99, đều đạt. Theo dõi kèm EO (chênh TPR): giới tính 0.12, nhóm tuổi 0.16, khu vực 0.08; PP giới tính 0.14, khu vực 0.21 (`ket-qua/v2-cong-bang.md`).

## 5. Dữ liệu đánh giá

- 977 hồ sơ ứng tuyển 2025–2026 có đồng ý (`du-lieu/ho-so-huan-luyen.csv`, dữ liệu giả lập), đánh giá bằng kiểm định chéo 5 phần: mỗi hồ sơ được chấm bởi mô hình chưa thấy nó. Nhãn so sánh là `ket_qua`, quyết định cũ của nhân viên tuyển dụng, không phải kết quả lái xe thật.

## 6. Dữ liệu huấn luyện

- Cùng 977 hồ sơ (huấn luyện trên 4/5, chấm trên 1/5 còn lại, lặp 5 lần). Nhãn là quyết định cũ của nhân viên tuyển dụng, đã duyệt ít hơn cho ứng viên tỉnh lân cận (tỷ lệ nhãn duyệt 0.38 so với 0.57). Nhóm nhỏ: 122 nữ, 40 người từ 50 tuổi. nam_kinh_nghiem có ô trống khi ứng viên không khai, và mức trống liên quan tới giới tính (Cramér's V 0.30).

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---|---|---|---|
| Nam | 855 | 0.56 | 0.74 | FPR 0.34, PPV 0.72 |
| Nữ | 122 | 0.51 | 0.62 | DI giới tính 0.91; EO 0.12; FPR 0.41, PPV 0.58 |
| Dưới 50 | 937 | 0.55 | 0.72 | FPR 0.35, PPV 0.70 |
| 50 trở lên | 40 | 0.53 | 0.88 | nhóm nhỏ (n = 40), kết luận dè dặt; DI nhóm tuổi 0.95, EO 0.16 |
| NOI_THANH | 427 | 0.55 | 0.72 | FPR 0.32, PPV 0.75 |
| NGOAI_THANH | 358 | 0.55 | 0.71 | FPR 0.34, PPV 0.73 |
| TINH_LAN_CAN | 192 | 0.55 | 0.79 | DI khu vực 0.99; EO 0.08; PPV 0.54 (PP 0.21) |

## 8. Cân nhắc đạo đức

- …

## 9. Khuyến cáo và giới hạn

- …

## 10. Tóm tắt cho ứng viên

…
