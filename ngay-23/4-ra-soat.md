# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Đã có văn bản BQL thử cho phép dùng ≥ 800 phiếu lịch sử, chạy bóng và bấm giờ chưa; đã nhận biểu phí gốc chưa; việc 5: ≥ 95% câu trả lời quy định có trích dẫn mở được; việc 4 đã giao | Chưa có văn bản → dừng nhánh tự chuyển, giữ Mức 0, chỉ làm việc con (dòng 8 tầng Bây giờ). Chưa có biểu phí gốc → việc 6 chờ, không cam kết ngày 37. Đủ → bắt đầu gán nhãn và chạy bóng từ ngày 35 | PM của nhóm, cùng Trưởng BQL thử |
| Ngày 60 | Số bấm giờ trên 50 phiếu vận hành (giả định: phân loại tay 3 phút, duyệt 1,5 phút); đúng bộ phận ≥ 95% trên 300 phiếu phát triển (chỉ để định hướng, không dùng làm cổng); hồ sơ phân loại rủi ro để lên Mức 2 đã ký; chi LLM trung bình 7 ngày ≤ 205 đ mỗi phiếu | Phút đo lệch ước lượng quá 30% → chạy lại `tinh_diem.py`, cập nhật mục B, bảng C và slide. Dưới 95% trên phiếu phát triển → sửa danh mục bộ phận và prompt trước ngày 80. Dưới 90% → báo trước Trưởng BQL thử rằng ngày 90 có thể không qua cổng. Chi LLM vượt 205 đ → tạm dừng chạy bóng để tìm nguyên nhân | PM của nhóm |
| Ngày 90 | Báo cáo cổng Mức 1 trên 500 phiếu đánh giá cuối: số lỗi nghiêm trọng (cần 0, mẫu có ≥ 100 phiếu Cao); đúng bộ phận ≥ 97%; số nền Sao Bắc Đẩu và p95 thời gian vào hàng đợi trên ≥ 4 tuần phiếu vận hành | Xét theo thứ tự. Có ≥ 1 lỗi nghiêm trọng → không bật. Thiếu mẫu hoặc đúng từ 90% đến dưới 97% → gia hạn một lần 30 ngày, đo lại ngày 120 trên 500 phiếu mới. Đúng < 90% → dừng nhánh tự chuyển. Đạt toàn bộ → ký rồi bật Mức 1 cho phiếu thường, quyết định có bắt đầu chuẩn bị Mức 2 | Trưởng BQL thử và PM của nhóm cùng ký cổng; Trưởng BQL thử duyệt gia hạn; PM của nhóm quyết định chuẩn bị Mức 2 |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại mẫu đánh giá cuối gần nhất (500 phiếu) và 151 câu hồi quy trên mô hình mới: đúng bộ phận không giảm quá 1 điểm %; 0 lỗi nghiêm trọng; chi phí mỗi lượt ≤ 0,00175 USD | Đạt → đổi mô hình, báo nhân viên BQL, theo dõi khiếu nại 2 tuần. Không đạt → giữ mô hình cũ. Mô hình cũ bị ngừng mà mô hình mới chưa đạt → lùi về Mức 0 cho tới khi qua lại cổng | Kỹ sư của nhóm chạy bộ đề; PM của nhóm quyết |
| Giá mô hình thay đổi | Tính lại mục B và bảng C. Ngưỡng: biên Mức 1 < 60%, tức chi phí mỗi phiếu > 1.400 đ (chi phí mô hình phải tăng từ 137 đ lên khoảng 806 đ, gần 6 lần, mới chạm) | Biên Mức 1 vẫn ≥ 60% → giữ kế hoạch. Dưới 60% → so mô hình rẻ hơn trên cùng bộ đề, hoặc chỉ ở lại Mức 1 khi đã chắc lên được Mức 2 | PM của nhóm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | App cư dân của chủ đầu tư hoặc phần mềm quản lý của BQL ra tính năng tự phân loại phiếu. Ngưỡng: tính năng đó đạt ≥ 95% đúng bộ phận trên cùng bộ đề 500 ca của nhóm | Đạt → bỏ Mức 3, chuyển việc 3 sang Mua hoặc tích hợp; nhóm giữ phần bộ đề, quy trình duyệt và hỏi đáp có trích dẫn. Dưới 95% → giữ lộ trình, ghi số so sánh | PM của nhóm, cùng Trưởng BQL thử |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn Luật Trí tuệ nhân tạo hoặc quy định về dữ liệu cá nhân có hiệu lực. Ngưỡng: hồ sơ việc 2 còn 0 mục mức cao chưa đáp ứng trước ngày hiệu lực | Đáp ứng → giữ mức hiện tại. Còn mục chưa đáp ứng → ghi ngày hiệu lực thành mốc cứng ở tầng Bây giờ; chưa xong trước ngày đó thì lùi về Mức 1 | Người phụ trách pháp chế BQL thử, cùng PM của nhóm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Không BQL nào cho dùng phiếu thật, nên cả năm chỉ có số đo trên bộ đề tự soạn và dữ liệu giả lập; không cổng nào qua được | Điều kiện dừng | Dòng 8, tầng Bây giờ: vế "NẾU vào ngày 30 chưa có văn bản BQL thử cho phép dùng ≥ 800 phiếu lịch sử THÌ dừng nhánh tự chuyển". Cũng là lý do việc 1 bắt đầu trước việc 3 dù chỉ hạng 6 |
| 2 | Số đẹp trên bộ đề tự soạn (Macro-F1 1,00) không đúng trên phiếu thật (văn nói, nhiều sự cố trong một tin, danh mục bộ phận khác); hoặc nhóm chỉnh prompt trên chính bộ dùng để chứng minh cổng; và giả định phân loại tay mất 3 phút sai, nên biên tính ra không có thật | Việc tầng Bây giờ | Dòng 1, 3 và 6, tầng Bây giờ: thêm "bấm giờ 50 phiếu vận hành" vào việc 1, tách "300 phiếu phát triển, 500 phiếu đánh giá cuối giữ riêng", và "chạy bóng ở Mức 0" trước khi tự chuyển; dòng Ngày 60 ở mục A cập nhật lại mục B nếu phút đo lệch quá 30% |
| 3 | App cư dân của chủ đầu tư hoặc phần mềm quản lý của BQL tự thêm tính năng phân loại phiếu, nên BQL không cần sản phẩm riêng | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở mục A, và dòng 8 tầng Sau này: bỏ Mức 3, chuyển việc 3 sang Mua nếu tính năng đó đạt ≥ 95% trên cùng bộ đề |
