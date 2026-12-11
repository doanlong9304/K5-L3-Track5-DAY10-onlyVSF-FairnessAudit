# Charter quản trị dữ liệu CaseCo · v0 · Nhóm onlyVSF

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–9 từ fork Ngày 9. Ngày 10 điền mục "Công bằng và minh bạch của mô hình". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

Điền ở Ngày 8.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>

## Bộ máy quản trị AI

- Ủy ban Quản trị AI: Giám đốc Rủi ro (CRO) chủ trì; thành viên gồm CRO, Trưởng phòng Rủi ro AI, DPO, Pháp chế, đại diện kinh doanh và Giám đốc Công nghệ. Chủ hệ thống đang được xét có xung đột lợi ích: được dự họp để trình bày nhưng không là thành viên và không biểu quyết. Họp hàng tháng, họp khẩn khi có hồ sơ cấp 3. Nối với Hội đồng quản trị dữ liệu (Ngày 2): Ủy ban báo cáo hàng quý cho Hội đồng dữ liệu, DPO ngồi ở cả hai.
- Ba tuyến cho AI (xem `ngay-09/ba-tuyen.csv`): tuyến 1 là Nhóm Khoa học dữ liệu (báo cáo CTO) và Giám đốc Vận hành tài xế (báo cáo COO); tuyến 2 là Nhóm Kiểm định mô hình và Phòng Rủi ro AI (cùng báo cáo CRO), DPO (báo cáo Giám đốc Pháp chế); tuyến 3 là Kiểm toán nội bộ (báo cáo Ủy ban Kiểm toán); Ủy ban Kiểm toán thuộc HĐQT là cơ quan quản trị. Nhóm Kiểm định báo cáo cho CRO, không báo cáo cho Giám đốc Công nghệ.
- Chính sách AI (bản phác thảo, xem `capstone/khung-ai/chinh-sach-ai.md`) và ba sử dụng bị cấm quan trọng nhất: không dùng GiongNoi suy luận cảm xúc tài xế từ giọng nói để ưu tiên phân cuốc; không dùng dân tộc, tôn giáo, quốc tịch hay biến thay thế trong SafeScore để thưởng hoặc kỷ luật; không dùng DriverFast chấm điểm ứng viên từ mạng xã hội hay danh bạ.
- Sổ đăng ký AI (xem `capstone/khung-ai/so-dang-ky-ai.csv`): 7 hệ thống, gồm 4 hệ thống CAP_3 (A05, A08, A10, A11), 3 hệ thống CAP_2 (A01, A03, A06) và 0 hệ thống CAP_1. Phòng Rủi ro AI giữ sổ; cập nhật ngay khi có thay đổi và rà toàn bộ mỗi quý. Cả 4 hệ thống CAP_3 đang chạy, chưa được UB_AI phê duyệt, chờ KD (kiem_dinh_gan_nhat = CHUA); đây là điểm chưa đạt nguyên tắc An toàn và ổn định (kiểm định độc lập trước khi chạy) đang chờ xử lý. Kế hoạch kiểm định: A05 (hạn riêng 2027-03), A11, A08, A10, cả bốn xong trước 2027-06. Trong lúc chờ, A05 giữ tiền tối đa 48 giờ rồi hoàn tiền tự động, gửi lý do và kênh khiếu nại trong app; RR_AI theo dõi tỷ lệ báo nhầm hằng tháng và báo UB_AI, nếu vượt 10% (ngưỡng tạm) thì RR_AI được dừng giữ tiền tự động ngay, chuyển sang nhân viên duyệt trước khi giữ rồi báo UB_AI sau; đến hạn 2027-03 mà KD chưa xong thì cũng chuyển sang nhân viên duyệt trước. A06 đang giữ R2c, chờ hỏi lab coach xem chatbot có dùng AI của bên thứ ba không.
- Quy trình tiếp nhận: CAP_3 do UB_AI phê duyệt sau khi KD ký báo cáo, thêm DPO nếu có dữ liệu cá nhân, cần bộ bằng chứng đầy đủ (hồ sơ, đánh giá tác động AI, datasheet, kiểm định, model card, giám sát, khiếu nại, phê duyệt của pháp chế); CAP_2 do RR_AI phê duyệt, thêm DPO nếu khớp R2a, cần hồ sơ và tự đánh giá; CAP_1 do chủ hệ thống phê duyệt.
- Đánh giá tác động trước Checkpoint 2: A05 Phát hiện cuốc xe gian lận (tạm giữ tiền cuốc của tài xế); DPIA Ngày 6 viết cho FaceCheck và SafeScore, không viết cho A05; dùng lại được luồng GPS và hành trình, cơ sở pháp lý cho dữ liệu tài xế và biện pháp bảo vệ dữ liệu GPS vì A05 dùng chung nguồn dữ liệu với SafeScore; phải đánh giá thêm luồng thanh toán và giữ tiền vì DPIA chưa có luồng này; danh sách tác hại tới người được làm mới (xem `capstone/khung-ai/danh-gia-tac-dong.md`).

## Công bằng và minh bạch của mô hình

- Chỉ số công bằng chính và ngưỡng: với hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), dùng DI (tỷ số tỷ lệ duyệt nhóm thấp nhất / nhóm cao nhất) với ngưỡng 0.8, chỉ áp cho nhóm đủ lớn hoặc dựa trên khoảng tin cậy. DI bị dưới 0.8 thì dừng dùng và rà soát. Vì DI không bắt được chênh lệch cơ hội của người đủ điều kiện (ví dụ TPR nữ 0.62 so với nam 0.74), thêm ngưỡng cho EO (chênh TPR): vượt 0.10 thì rà soát.
- Thuộc tính được đo công bằng: giới tính, nhóm tuổi, khu vực sống. Chỉ dùng để đo, không đưa vào mô hình, và chỉ người phụ trách kiểm định được xem. Không chỉnh ngưỡng riêng theo nhóm giới tính hoặc tuổi; muốn làm thì phải hỏi bộ phận pháp chế trước.
- Người chạy kiểm định công bằng: người kiểm định độc lập thuộc tuyến 2, không thuộc nhóm xây mô hình hay phòng Tuyển dụng. Kiểm toán nội bộ (tuyến 3) kiểm tra quy trình kiểm định, không tự chạy kiểm định. Chạy mỗi khi dữ liệu hoặc mô hình đổi, và ít nhất 6 tháng một lần. Kết quả gửi cho Ủy ban Quản trị AI và Trưởng phòng Tuyển dụng tài xế (chủ hệ thống, người xử lý như dừng hệ thống khi chạm ngưỡng). Xem [ngay-10/kiem-dinh.md](../../ngay-10/kiem-dinh.md).
- Thư từ chối và kênh khiếu nại: hệ thống tạo bản nháp thư, nhân viên tuyển dụng duyệt rồi mới gửi; Trưởng phòng Tuyển dụng tài xế trả lời khiếu nại và quyết định cuối khi có khiếu nại, trong 10 ngày làm việc. Thời hạn này là cam kết của nhóm, cần bộ phận pháp chế xác nhận trước khi dùng với ứng viên. Lưu ý: Trưởng phòng vừa là chủ hệ thống vừa xử lý khiếu nại về hệ thống đó nên chưa thật độc lập.
- Model card: Trưởng phòng Tuyển dụng tài xế sở hữu, cập nhật sau mỗi lần kiểm định và mỗi khi mô hình hoặc dữ liệu đổi. Xem [capstone/khung-ai/model-card.md](../khung-ai/model-card.md).

> Thay dòng "Điền ở Ngày 10." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Chỉ số công bằng chính và ngưỡng cho hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), và vì sao: <...>
> - Thuộc tính được đo công bằng, và dữ liệu để đo được giữ ở đâu, ai được xem: <...>
> - Ai chạy kiểm định công bằng, bao lâu một lần, kết quả gửi cho ai: <link ngay-10/kiem-dinh.md>
> - Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, trong bao lâu: <...>
> - Model card: ai sở hữu, cập nhật khi nào: <link capstone/khung-ai/model-card.md>
