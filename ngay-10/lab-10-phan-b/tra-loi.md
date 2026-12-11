# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Được duyệt mở ra cơ hội việc làm, nên tôi muốn ứng viên đủ điều kiện ở tỉnh lân cận có cơ hội được duyệt ngang với ứng viên đủ điều kiện ở các khu vực khác. |
| Trưởng phòng tuyển dụng | PP | Tôi muốn tỷ lệ thực sự đủ điều kiện trong số người được duyệt tương đương giữa các nhóm, vì duyệt nhầm làm tăng khối lượng xác minh và đào tạo. |
| Pháp chế | DI | Tôi muốn so tỷ lệ duyệt thấp nhất với tỷ lệ cao nhất giữa các nhóm để phát hiện nhóm có ít cơ hội tiếp cận việc làm hơn. |
| Giám đốc vận hành | EOdds | Tôi muốn so cả tỷ lệ duyệt đúng và duyệt nhầm giữa các nhóm, vì từ chối người đủ điều kiện làm mất tài xế phù hợp, còn duyệt người chưa đủ điều kiện có thể ảnh hưởng đến an toàn. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH, với 55 hồ sơ và tỷ lệ duyệt 0.42.
- Impact ratio ô đó: 0.72 so với ô chuẩn Nữ × NGOAI_THANH.
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, với 19 hồ sơ (1.9%). Tỷ lệ duyệt của ô này ở v1 là 0.32.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ bằng chứng. Ước lượng 0.72 thấp hơn ngưỡng 0.80, nhưng khoảng tin cậy 95% [0.45, 1.06] bao gồm cả ngưỡng 0.80 và mức ngang bằng 1.00.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7.
- Số hồ sơ bị lật: 115/977 (11.8%).
- Dải DI giới trong tập: 0.92–1.00.
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Kết quả bác bỏ chữ “buộc”: mô hình chính xác nhất đạt 0.713 với DI giới 0.98, trong khi mô hình hạt 15 đạt độ chính xác 0.704 với DI giới 1.00. Chênh lệch độ chính xác chỉ 0.9 điểm phần trăm, nên cần giải trình vì sao chọn mô hình có DI thấp hơn khi có phương án gần tương đương về độ chính xác.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: Ứng viên ở tỉnh lân cận (TINH_LAN_CAN) bị từ chối.
- Số điểm trung bình nhóm đó phải thêm: 13.42 điểm bài kiểm tra.
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Mức trung bình của nhóm tỉnh lân cận giảm từ 13.42 xuống 9.94 điểm. Chênh lệch giữa nhóm cần thêm nhiều điểm nhất và nhóm cần thêm ít nhất giảm từ 5.21 xuống 1.29 điểm. Chênh lệch vẫn có thể xuất hiện vì các đặc trưng v2 còn dùng, như điểm bài kiểm tra và số lần vi phạm, có thể phân bố khác nhau theo khu vực. Thành phần hồ sơ bị từ chối cũng thay đổi giữa hai phiên bản.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82.
- Cận trên DI: 1.00.
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. DI 0.94 chỉ tính trên các hồ sơ còn biết giới tính. Với 147 hồ sơ (15%) bị ẩn thông tin giới tính, DI toàn mẫu có thể nằm trong khoảng [0.82, 1.00], tùy cách các hồ sơ được duyệt phân bố theo giới. Nên báo cáo 0.94 kèm khoảng này và tỷ lệ thiếu.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] DI theo giới bằng 0.94 chỉ phản ánh tỷ lệ duyệt theo giới. Vượt ngưỡng 0.80 chưa đủ để loại trừ tác động bất lợi ở các nhóm khác hoặc nhóm giao thoa. [4] Lược bỏ nhóm nhỏ có thể che khuất bất lợi. Cần ghi rõ nhóm nào bị loại, cỡ mẫu và tiêu chí loại. [5] Dùng cùng một tập để tối ưu ngưỡng và báo cáo kết quả có thể làm DI trông tốt hơn khi áp dụng trên dữ liệu mới. [7] Suy giới tính từ tên cho 31% hồ sơ có thể làm sai lệch DI. Độ chính xác chung 96% không cho biết sai số ở từng nhóm hay ảnh hưởng của sai số lên DI. [9] Các đầu vào khác vẫn có thể mang tín hiệu về giới hoặc khu vực, nên bỏ hai cột này chưa đủ để chứng minh mô hình công bằng. [11] Chọn công bố thước đo cho kết quả đẹp nhất sau khi xem cả năm thước đo có thể che khuất chênh lệch mà các thước đo khác phát hiện.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, impact ratio 0.95.
- Số CV bị lật khi đổi danh tính: 2/40 khi đổi tên và địa chỉ.
- Số CV bị lật khi chỉ gọi lại: 2/40 khi gửi lại đúng cùng một đầu vào.
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): Nam được/Nữ không: 3. Nữ được/Nam không: 0.
- Kết luận cho ứng viên và cho CaseCo: Với ứng viên, cùng một CV có thể nhận hai quyết định khác nhau, nên cần có đường yêu cầu người xem xét lại. Với CaseCo, hai phép thử có cùng số CV bị lật, nên chưa thể quy các lần lật cho việc đổi danh tính. Chênh lệch 3–0 theo giới là tín hiệu cần kiểm định thêm trước khi dùng LLM để tự động loại hồ sơ.
