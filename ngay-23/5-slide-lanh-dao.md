# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

<!-- BẢN NHÁP DO AI SOẠN. Trước khi nộp, Sơn cần: (1) đọc từng ô và bảng C, diễn đạt lại bằng lời của mình; (2) giữ nguyên các con số, vì chúng phải khớp bảng ba tầng và bảng C của NV3; (3) nếu sửa chữ trong ô thì sửa cả slide-lanh-dao.html rồi xuất lại PDF, PNG; (4) xóa comment này. -->

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đề nghị duyệt chạy thử 90 ngày với một BQL: AI phân loại, chuyển phiếu báo hỏng cho nhân viên tiếp nhận. Ngày 04/04/2027 giao kết quả cổng: ≥ 97% đúng bộ phận trên 500 phiếu đánh giá, 0 phiếu Cao bị hạ mức. Chỉ bật tự chuyển khi đạt cổng và đủ hai chữ ký. |
| 2. Ba việc chính | Bây giờ, giao 04/04/2027: quyền dùng dữ liệu, bộ đề 800 phiếu lịch sử; đánh giá phân loại, chuyển phiếu ở chế độ chạy bóng. Tiếp theo: 04/04/2027 quyết định chuẩn bị Mức 2; 03/07/2027 quyết định cho chạy Mức 2. Sau này: Mức 3 chỉ khi 3.000 phiếu không lỗi nghiêm trọng. |
| 3. Cần gì | BQL cho phép dùng 800 phiếu lịch sử ẩn danh và chạy bóng trước 03/02/2027; 2 người gán nhãn; pháp chế BQL ký hồ sơ rủi ro trước 05/03/2027. Tiền mặt ước lượng: hạ tầng 3.120.000 đồng cho 90 ngày, cộng LLM 137 đồng mỗi phiếu; cần lãnh đạo duyệt trần chi. |
| 4. Rủi ro lớn nhất | Không BQL nào cho dùng phiếu thật; số đẹp chỉ nằm trên bộ đề tự soạn. Kiểm sớm: chưa có văn bản cho phép trước 03/02/2027 thì dừng nhánh tự chuyển, chỉ giữ AI gợi ý. |
| 5. Khi nào xem lại | Ngày 30 (03/02): quyền dữ liệu. Ngày 60 (05/03): số bấm giờ, hồ sơ rủi ro. Ngày 90 (04/04): có lỗi nghiêm trọng thì không bật; thiếu mẫu hoặc từ 90% đến dưới 97% thì gia hạn 30 ngày; dưới 90% thì dừng; đạt cổng thì ký rồi bật. Có mô hình mới: chạy lại bộ đề. |

## B · Slide

- Link hoặc file slide: [Slide](slide-lanh-dao.pdf)
- Bản ảnh để xem nhanh: [slide-lanh-dao.png](slide-lanh-dao.png) · mã nguồn để sửa: [slide-lanh-dao.html](slide-lanh-dao.html)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Ngày 04/04/2027 em giao kết quả đánh giá cổng Mức 1 trên 500 phiếu đánh giá giữ riêng. Đó là ngày giao kết quả, không phải ngày bật: tự chuyển chỉ bật khi đạt cổng và Trưởng BQL thử cùng PM đã ký. Việc con: trích dẫn và lỗi lấy sai căn giao 18/01/2027; kết luận đối chiếu biểu phí giao 10/02/2027 nếu nhận được biểu phí gốc ngày 03/02. Tầng Tiếp theo em chỉ hứa ngày ra quyết định: 04/04/2027 quyết định có bắt đầu chuẩn bị Mức 2, 03/07/2027 quyết định có cho chạy Mức 2. Tầng Sau này chưa có ngày: chỉ làm Mức 3 khi có 3.000 phiếu không lỗi nghiêm trọng và biên vẫn ≥ 60%. |
| Nếu sai thì sao? | Đến 03/02/2027 chưa có văn bản cho phép dùng dữ liệu thì em dừng nhánh tự chuyển, giữ AI ở mức gợi ý. Ngày 04/04/2027 em xét theo thứ tự: có một lỗi nghiêm trọng là không bật, dù tỷ lệ đúng cao; thiếu mẫu hoặc đúng từ 90% đến dưới 97% thì xin gia hạn một lần 30 ngày (Trưởng BQL thử duyệt, thêm khoảng 1.040.000 đồng hạ tầng và 137 đồng mỗi phiếu chạy bóng), đo lại 04/05/2027 trên 500 phiếu mới; đúng dưới 90% thì dừng nhánh tự chuyển. Đang chạy mà khiếu nại chuyển sai vượt 2% thì lùi một mức trong 5 phút. Tiền mặt 90 ngày: hạ tầng ước lượng 3.120.000 đồng nếu phải trả gói trả phí, cộng LLM 137 đồng mỗi phiếu. Chưa có ngân sách duyệt nên em chưa nêu được mức lỗ tối đa; em đề nghị lãnh đạo duyệt một trần chi, chạm trần thì dừng chạy bóng. |
