# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: độ chính xác giảm từ 0.708 (v1) xuống 0.692 (v2), trong khi DI khu vực tăng từ 0.47 lên 0.99. Độ chính xác chỉ đo mức mô hình lặp lại quyết định cũ của nhân viên tuyển dụng, mà nhãn cũ đã duyệt người tỉnh lân cận ít hơn (tỷ lệ nhãn duyệt 0.38 so với 0.57). Đếm từ `ket-qua/v1-du-doan.csv` và `ket-qua/v2-du-doan.csv`: số hồ sơ khớp nhãn giảm 16 (692 → 676), và đúng 16 hồ sơ giảm nằm ở tỉnh lân cận (145 → 129 trên n = 192), tức chỗ mất “độ chính xác” là chỗ v2 thôi lặp lại thiên lệch đó, chứ chưa chắc v2 chọn tài xế kém hơn.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: DI đạt ngưỡng 0.8 ở cả ba thuộc tính, nhưng EO giới tính vẫn 0.12 (TPR nữ 0.62 so với nam 0.74, n = 122), EO nhóm tuổi tăng lên 0.16, PP khu vực tăng từ 0.01 lên 0.21 và PP giới tính lên 0.14. Nhóm đề nghị xác minh số năm kinh nghiệm bằng giấy tờ thay cho ô tự khai (V với giới tính 0.30), thu nhãn mới từ kết quả 3 tháng lái thử thay cho quyết định cũ, và giữ nhân viên tuyển dụng làm người quyết định cuối có kênh khiếu nại.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: với n = 40, tỷ lệ duyệt v2 là 0.53 so với 0.55 ở nhóm dưới 50 (n = 937), DI 0.95, nên có thể nói v2 không còn duyệt nhóm này ít hơn rõ rệt như v1 (DI 0.78). Nhưng EO 0.16 (TPR 0.88 so với 0.72) chỉ dựa trên khoảng 17 người có nhãn duyệt, một vài hồ sơ đổi kết quả là con số đổi hơn 5 điểm, nên không kết luận được mô hình thiên vị hay bất lợi cho nhóm này. Cần gom thêm dữ liệu và kiểm định lại trước khi nói gì chắc chắn.

## Nguồn đã kiểm lại

- Trợ lý AI (Claude) hỗ trợ soạn bài; mọi con số đã đối chiếu với `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`, `ket-qua/v1-mo-hinh.json`, `ket-qua/v2-mo-hinh.json` và được kiểm bằng `scripts/kiem_kiem_dinh.py`.
- Cramér's V của nam_kinh_nghiem, thiet_bi, ten_dem: `du-lieu/dac-trung-de-xuat.csv`. Giải thích H00902: đầu ra `python scripts/giai_thich.py --ten v2 --ho-so H00902`.
- Quy tắc bốn phần năm (1978), Bộ luật Lao động 2019 cấm phân biệt theo giới tính, tuổi, hôn nhân, các chỉ số DP, DI, EO, PP và mâu thuẫn giữa chúng (Kleinberg 2016, Chouldechova 2017, COMPAS): đối chiếu với `du-lieu/tom-tat-cong-bang-giai-thich.md`; không dùng số tiền phạt, số điều luật hay ngày nào do trợ lý AI đưa ra ngoài bản tóm tắt.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
