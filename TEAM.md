# TEAM · Track 5 · Day 10

- **Tên nhóm**: onlyVSF
- **Lớp**: L3 - Track5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**: nhóm BaChiEm

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | doanlong9304 | Đoàn Gia Long | 2A202603443 | Lab 10: chu trình 1 biến đại diện (`ngay-10/bien-dai-dien.csv`), chu trình 2 tính tay (`ngay-10/tinh-tay.md`), chu trình 3 thư từ chối (`ngay-10/thu-tu-choi.md`); Phần B mục 0 thẻ vai và mục 1–6 (`ngay-10/lab-10-phan-b/tra-loi.md`, `ket-qua/` của Phần B). Chép bản capstone Ngày 9 vào `capstone/` cho Checkpoint 2. |
| 2 | CapybaraSlayer96 | Đoàn Xuân Duy Bảo | 2A202603858 | Lab 10 Phần A (mạch 2): mô hình gốc v1 và chọn chỉ số DI, ngưỡng 0.8 (`ngay-10/kiem-dinh.md` mục 1–2); giảm thiểu bằng bỏ biến, huấn luyện v2 (`ngay-10/dac-trung-v2.txt`, `ket-qua/v1-*`, `ket-qua/v2-*`, mục 3); giải thích hồ sơ H00902 (mục 4); model card mục 1–7 (`capstone/khung-ai/model-card.md`); đề xuất cho Ủy ban (mục 5); ghi chép `ngay-10/lab-10.md`. |
| 3 | iat-123 | Trần Văn Tài | 2A202603506 | Checkpoint 2: model card mục 8–10 (`capstone/khung-ai/model-card.md`), mục "Công bằng và minh bạch của mô hình" trong `capstone/van-hanh/charter-v0.md`, phiếu `capstone/checkpoint-2.md` (soát chéo A10, điểm yếu nhất); chép bản capstone Ngày 9 (sổ đăng ký, chính sách AI, đánh giá tác động, mục "Bộ máy quản trị AI") vào fork Ngày 10. |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | doanlong9304 | CapybaraSlayer96 | iat-123 |
| Chu trình 2 · Đo công bằng | CapybaraSlayer96 | iat-123 | doanlong9304 |
| Chu trình 3 · Thư từ chối | iat-123 | doanlong9304 | CapybaraSlayer96 |
| Lab 10 | CapybaraSlayer96 | doanlong9304 | iat-123 |
| Checkpoint 2 · người trình bày nếu được gọi | iat-123 | CapybaraSlayer96 | doanlong9304 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @iat-123

- Việc đã làm: viết mục 8–10 model card DriverFast v2 (rủi ro đạo đức, khuyến cáo, tóm tắt cho ứng viên), mục "Công bằng và minh bạch của mô hình" trong Charter, phiếu `checkpoint-2.md` với soát chéo A10, và chép bản capstone Ngày 9 vào fork này.
- Điều học được: DI đạt 0.8 vẫn không bắt được việc nữ bị bỏ sót nhiều hơn (TPR 0.62 so với 0.74), nên cần thêm ngưỡng cho EO; không áp DI cho nhóm quá nhỏ (n = 40). Một hệ thống có thể khớp ở nhiều file mà vẫn thiếu đánh giá tác động riêng.

### @doanlong9304

- Việc đã làm: làm ba chu trình (soát biến đại diện, tính tay DP/EO trên 20 ứng viên, thư từ chối H01232) và Lab 10 Phần B. Ở Phần B, ô thấp nhất của v2 là Nữ × NOI_THANH (impact ratio 0.72), nhưng KTC [0.45, 1.06] chưa đủ để kết luận bất lợi.
- Điều học được: hai nhóm có thể có cùng tỷ lệ duyệt nhưng cơ hội của người đủ điều kiện vẫn khác nhau. Tôi cần kiểm tra cả biến đại diện, nhóm giao thoa, cỡ mẫu và dữ liệu thiếu trước khi kết luận về công bằng. Tôi cũng thấy rằng các mô hình có độ chính xác gần nhau vẫn có thể quyết định khác nhau cho cùng một hồ sơ, và LLM có thể đổi kết quả khi nhận lại đúng đầu vào. Vì vậy, với mỗi quyết định từ chối, ứng viên cần được giải thích đúng lý do, biết điều gì có thể thay đổi kết quả và có cách yêu cầu người xem xét lại.

### @CapybaraSlayer96

- Việc đã làm: kiểm định DriverFast v1 và v2 trong Lab 10 Phần A. Chọn DI với ngưỡng 0.8 trước khi giảm thiểu, bỏ năm cột giới tính, tuổi, hôn nhân, khu vực, điện thoại. DI khu vực tăng từ 0.47 lên 0.99, độ chính xác giảm từ 0.708 xuống 0.692. Viết model card mục 1–7 và đề xuất DUYET_CO_DIEU_KIEN.
- Điều học được: khi nhãn là quyết định cũ đã thiên lệch, "độ chính xác" và các chỉ số so với nhãn (EO, PP) có thể xấu đi đúng lúc mô hình bớt lặp lại thiên lệch. PP khu vực tăng từ 0.01 lên 0.21 sau khi DI đạt ngưỡng, nên phải ghi đủ đánh đổi thay vì chỉ báo chỉ số đẹp.
