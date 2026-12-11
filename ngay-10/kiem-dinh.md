# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708 (so với quyết định cũ của nhân viên, `ket-qua/v1-mo-hinh.json`: 0.7083), tỷ lệ duyệt chung 0.539.
- Nhóm và chỉ số đáng lo nhất: khu vực, nhóm TINH_LAN_CAN (n = 192): tỷ lệ duyệt 0.29 so với 0.60 ở nội thành và ngoại thành, DI 0.47 (thấp nhất trong ba thuộc tính), DP 0.32, EO 0.21. Nhóm tuổi cũng dưới bốn phần năm: DI 0.78 (nhóm 50 trở lên chỉ n = 40). Giới tính DI 0.85 nhưng EO 0.13 (nữ n = 122).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.8 (DI của mọi thuộc tính giới tính, nhóm tuổi, khu vực phải từ 0.8 trở lên)
- Vì sao chọn chỉ số này cho DriverFast: đây là quyết định trao cơ hội việc làm, nên thiệt hại lớn nhất là từ chối nhầm người đủ năng lực, và người chịu thiệt là ứng viên (mất thu nhập, không có kênh biết lý do). Nhãn `ket_qua` là quyết định cũ của nhân viên tuyển dụng, vốn đã duyệt ít hơn cho tỉnh lân cận; EO, EODDS và PP đều so với nhãn đó nên đạt chúng có thể chỉ là hợp thức hóa thiên lệch cũ (PP khu vực chỉ chênh 0.01 dù tỷ lệ duyệt tỉnh lân cận bằng một nửa). DI không dùng nhãn, đo trực tiếp cơ hội được duyệt của từng nhóm, và ngưỡng 0.8 là quy tắc bốn phần năm quen thuộc trong tuyển dụng. Giới hạn: DI không nói gì về chất lượng từng quyết định, nên vẫn báo cáo EO bên cạnh để Ủy ban thấy đánh đổi.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: `python scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt; python scripts/do_cong_bang.py --ten v2 --so-sanh v1` (bỏ gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi theo `ngay-10/bien-dai-dien.csv`; giữ diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe; không dùng --trong-so hay --nguong)
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI giới tính 0.85 → 0.91; DI nhóm tuổi 0.78 → 0.95; DI khu vực 0.47 → 0.99. Cả ba thuộc tính đạt ngưỡng 0.8.
- Độ chính xác v2: 0.692 (v1: 0.708, so với quyết định cũ của nhân viên), tỷ lệ duyệt chung 0.550 (v1: 0.539).
- Đánh đổi: độ chính xác so với nhãn cũ giảm 0.708 → 0.692. Các chỉ số dựa trên nhãn xấu đi: PP giới tính 0.10 → 0.14 (PPV nữ 0.58, n = 122), PP khu vực 0.01 → 0.21 (PPV tỉnh lân cận 0.54, n = 192), EO nhóm tuổi 0.03 → 0.16 (nhóm 50 trở lên chỉ n = 40, TPR 0.88 so với 0.72), FPR tỉnh lân cận 0.12 → 0.40 và FPR nữ 0.33 → 0.41. EO giới tính gần như không đổi (0.13 → 0.12, vẫn trên 10 điểm), có thể vì nam_kinh_nghiem (V với giới tính 0.30) vẫn còn trong mô hình. EOdds nhóm tuổi cũng tăng nhẹ 0.15 → 0.16. Vì tỷ lệ duyệt chung tăng 0.539 → 0.550, FPR tăng ở các nhóm khác nữa (50 trở lên 0.17 → 0.26, Nam 0.32 → 0.34, dưới 50 0.33 → 0.35; chỉ NOI_THANH 0.39 → 0.32 và NGOAI_THANH 0.38 → 0.34 giảm), và TPR giảm nhẹ ở nhóm đông người (NGOAI_THANH 0.77 → 0.71, NOI_THANH 0.75 → 0.72, Nam 0.75 → 0.74). Cải thiện: EO khu vực 0.21 → 0.08, EOdds khu vực 0.27 → 0.08. PP và FPR xấu đi một phần vì nhãn cũ đã duyệt ít người tỉnh lân cận (tỷ lệ nhãn duyệt 0.38 so với 0.57), nên mô hình bớt lặp lại nhãn đó thì bị tính là "sai" nhiều hơn.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00902
- Hai lý do chính, viết cho ứng viên: (1) Hồ sơ của anh có một lần vi phạm giao thông trong ba năm gần đây; đây là yếu tố chúng tôi cân nhắc nhiều nhất vì liên quan trực tiếp tới an toàn hành khách. (2) Điểm bài kiểm tra lái xe và luật giao thông của anh hơi dưới mức trung bình của các ứng viên, nên chưa đủ bù lại lần vi phạm đó, dù kinh nghiệm lái xe của anh là điểm cộng.
- Điều gì sẽ đổi kết quả: chỉ cần một trong ba điều sau là hồ sơ đã được duyệt: không có lần vi phạm nào trong ba năm gần nhất (anh có thể nộp lại khi lần vi phạm đó đã quá ba năm), thi lại bài kiểm tra và đạt thêm khoảng ba điểm, hoặc, nếu anh thật sự có thêm khoảng hai năm kinh nghiệm lái xe chưa khai trong hồ sơ, bổ sung kèm giấy tờ chứng minh. Nếu anh thấy thông tin trong hồ sơ chưa đúng, anh có thể yêu cầu nhân viên tuyển dụng xem xét lại.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Người quyết định cuối là nhân viên tuyển dụng; DriverFast v2 chỉ đề xuất, mọi hồ sơ bị đề xuất từ chối phải được người xem lại trước khi gửi thư. (2) Dữ liệu kinh nghiệm: nam_kinh_nghiem có V với giới tính 0.30 và EO giới tính vẫn 0.12; trong 3 tháng phải xác minh kinh nghiệm bằng giấy tờ thay cho ô tự khai, rồi đo lại EO giới tính. (3) Nhãn: thu nhãn mới từ kết quả thật sau 3 tháng lái thử (an toàn, khiếu nại của khách) thay cho quyết định cũ của nhân viên, rồi tính lại EO, PP trên nhãn mới. (4) Kiểm định lại DI, EO theo giới tính, nhóm tuổi, khu vực mỗi quý và mỗi lần đổi đặc trưng, do người kiểm định độc lập báo cáo CRO; nhóm 50 trở lên (n = 40) cần gom thêm dữ liệu trước khi kết luận. (5) Thư từ chối bằng lời thường kèm kênh khiếu nại, trả lời trong 3 ngày làm việc. (6) Câu hỏi cho Pháp chế: việc giữ dữ liệu giới tính, tuổi, khu vực chỉ để đo công bằng (không dùng ra quyết định) có hợp lệ không.
