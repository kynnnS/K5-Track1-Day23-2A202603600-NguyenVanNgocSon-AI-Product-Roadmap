# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

**Việc được chọn:** việc 3 ở [danh sách việc](1-danh-sach-viec.md): AI phân loại phiếu báo hỏng, phản ánh (loại, bộ phận, mức ưu tiên) và chuyển phiếu vào hàng đợi đúng bộ phận của BQL. Một "việc" là **một phiếu**. Vì sao chọn việc hạng 5 thay vì hạng 1–3: xem phần "Thứ hạng cuối" ở file danh sách việc.

**Ngoài phạm vi tự động ở mọi mức:** phiếu khẩn cấp (cháy, gas, kẹt thang máy, chập điện) luôn qua luật bằng code và người trực, như hiện nay (`docs/guardrails-safety.md`, mục 5). Yêu cầu miễn giảm phí, tranh chấp và mọi việc có chi phí hoặc cần điều động người luôn do BQL duyệt (PRD, PG3). Hai nhóm này không bao giờ được tự chuyển.

**Định nghĩa dùng trong cổng.** *Lỗi nghiêm trọng* là AI hạ mức ưu tiên của một phiếu có nhãn Cao, hoặc không gắn cờ một phiếu khẩn cấp. *Mẫu đánh giá cuối* là 500 phiếu lịch sử giữ riêng (xem việc 1), không dùng để chỉnh prompt. Mỗi cổng ghi rõ mẫu số; giới hạn "0 lỗi trên n thì lỗi thật < khoảng 3/n" chỉ áp cho đúng nhóm n đã quan sát.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn thẻ nháp phiếu từ tin nhắn của cư dân và đề xuất loại, bộ phận, mức ưu tiên. Ở BQL thử, AI chạy bóng: đề xuất được lưu nhưng không tự chuyển phiếu | Nhân viên tiếp nhận đọc mọi phiếu, sửa loại, bộ phận, mức ưu tiên nếu cần, rồi tự bấm chuyển. Mỗi lần sửa được lưu (US-09) | Không cần: điểm xuất phát | Dữ liệu: tài liệu BQL đã nạp RAG, danh mục bộ phận của BQL thử. Hạ tầng: nhật ký từng lượt AI (LangSmith), hàng đợi BQL, lưu vết sửa phân loại, gắn tin hỏi tiến độ với mã phiếu (để đo Sao Bắc Đẩu). Tuân thủ: báo cư dân đang trò chuyện với AI (Luật Trí tuệ nhân tạo, Điều 11), văn bản BQL thử cho phép dùng phiếu cho thử nghiệm. Con người: nhân viên tiếp nhận BQL thử | 100% | Nhân viên tiếp nhận của BQL thử |
| Mức 1 · Hỗ trợ có duyệt | Tự chuyển phiếu thường (sửa chữa trong căn hộ và khu chung, mức Thấp hoặc Trung bình, AI chắc chắn) vào hàng đợi đúng bộ phận. Phiếu AI không chắc, phiếu mức Cao và mọi phản ánh vẫn chờ người | Duyệt trước mọi phiếu AI không chắc, phiếu Cao và phản ánh (ước lượng 10% tổng phiếu). Duyệt sau mẫu ngẫu nhiên 20% số phiếu tự chuyển (20% × 90% = 18% tổng phiếu). Tổng 28% | Trên 500 việc (phiếu) của mẫu đánh giá cuối: đúng bộ phận ≥ 97% (chắc trên 95%); 0 lỗi nghiêm trọng, tức trên toàn bộ 500 phiếu thì tỷ lệ lỗi mỗi phiếu < 0,6%, và riêng trong ≥ 100 phiếu Cao của mẫu thì tỷ lệ phiếu Cao bị hạ mức < 3%. Người xác nhận: Trưởng BQL thử và PM của nhóm cùng ký; thiếu một chữ ký thì chưa bật | Dữ liệu: 800 phiếu lịch sử gán nhãn (300 phát triển, 500 đánh giá cuối), 2 người chấm khớp ≥ 90% (việc 1). Hạ tầng: cờ cấu hình bật hoặc tắt tự chuyển theo loại phiếu để lùi mức trong 5 phút; bảng tỷ lệ sửa theo ngày. Tuân thủ: văn bản cho phép dùng phiếu đã ký, phiếu trong bộ đề đã ẩn danh. Con người: trưởng ca duyệt mẫu, được hướng dẫn 1 buổi | 28% | Trưởng ca tiếp nhận của BQL thử |
| Mức 2 · Tự động một phần | Tự chuyển mọi phiếu báo hỏng, phản ánh (trừ khẩn cấp, miễn giảm phí, tranh chấp). Khi độ chắc thấp hoặc tin nhắn có dấu hiệu nguy hiểm thì tự chuyển cho người | Xử lý phiếu AI chuyển lên (ước lượng 5% tổng phiếu); kiểm tra ngẫu nhiên 5% tổng phiếu, chọn trong phần tự chuyển. Tổng 10%; không còn duyệt từng phiếu | Trên ≥ 1.000 việc (phiếu) chạy ở Mức 1 (gán nhãn lại bởi người thứ hai): đúng bộ phận ≥ 97%; 0 lỗi nghiêm trọng, tức < 0,3% mỗi phiếu trên toàn bộ, và trong ≥ 200 phiếu Cao thì < 1,5%; nhân viên phải sửa < 5% số phiếu tự chuyển. Người xác nhận: Trưởng BQL thử và người phụ trách pháp chế BQL ký | Tuân thủ: hồ sơ phân loại rủi ro và đánh giá tác động dữ liệu cá nhân đã ký (việc 2, Điều 9). Dữ liệu: 1.000 phiếu gán nhãn từ vận hành Mức 1. Hạ tầng: luật tự chuyển người theo độ chắc, cảnh báo khi tỷ lệ sửa trong ngày vượt 5%. Con người: người trực nhận phiếu chuyển lên; Trưởng BQL có quyền dừng tự chuyển | 10% | Nhân viên trực tiếp nhận của BQL thử |
| Mức 3 · Tự động có giám sát | Làm trọn phân loại, chuyển phiếu và đề xuất khung giờ kiểm tra cho phiếu thường; ghi lý do phân loại vào phiếu | Theo dõi bảng số liệu hằng ngày; xử lý ca ngoại lệ (ước lượng 1% tổng phiếu); kiểm tra ngẫu nhiên 3% tổng phiếu. Tổng 4% | 0 lỗi nghiêm trọng trên ≥ 3.000 phiếu chạy ở Mức 2, tức < 0,1% mỗi phiếu trên toàn bộ, và trong ≥ 500 phiếu Cao thì < 0,6%; khiếu nại do chuyển sai bộ phận < 1% số phiếu trong 60 ngày; người duyệt bắt được ≥ 90% trên 50 ca sai cài sẵn vào hàng chờ kiểm tra. Người xác nhận: Giám đốc vận hành BQL ký | Dữ liệu: phiếu tự cập nhật từ phần mềm của BQL, 3.000 phiếu gán nhãn. Hạ tầng: bảng giám sát, cài ca sai vào hàng chờ để đo thiên lệch tự động. Tuân thủ: rà soát hồ sơ rủi ro mỗi quý. Con người: kế hoạch giữ kỹ năng cho nhân viên tiếp nhận (mỗi tháng tự phân loại tay một ca trực) | 4% | Trưởng ca giám sát của BQL |

**Vì sao cỡ mẫu như vậy.** Cổng tỷ lệ (≥ 97% đúng bộ phận) cần khoảng 500 phiếu để chắc tỷ lệ thật trên 95% (bảng ở docs/06: 97% trên 200 ca chỉ cho khoảng tin cậy 93,6–98,6%). Cổng "0 lỗi nghiêm trọng" dùng quy tắc ba, n ≥ 3 ÷ mức lỗi muốn chứng minh, và tính riêng cho từng mẫu số:
- Trên toàn bộ phiếu (lỗi trên mỗi phiếu xử lý): 500 phiếu cho < 0,6% ở Mức 1, khi người còn duyệt 28%; 1.000 phiếu cho < 0,3% ở Mức 2, khi bỏ duyệt từng phiếu; 3.000 phiếu cho < 0,1% ở Mức 3, khi gần như không còn người duyệt.
- Riêng nhóm phiếu Cao: chỉ phiếu Cao mới có thể bị hạ mức, nên mẫu đánh giá cuối được lấy mẫu phân tầng để có ≥ 100 phiếu Cao (< 3%). Mức 2 cần ≥ 200 phiếu Cao (< 1,5%), Mức 3 cần ≥ 500 phiếu Cao (< 0,6%). BQL thử không có đủ phiếu Cao thì ghi số thật và giới hạn 3/n tương ứng, không làm tròn lên.
- Khẩn cấp không nằm trong cổng tỷ lệ: luật bằng code luôn chạy trước. Bộ khẩn cấp riêng hiện đạt 39/39 lượt trong eval tự soạn, chưa đo trên phiếu thật.

**Giữ riêng mẫu đánh giá cuối.** 800 phiếu lịch sử được chia ngẫu nhiên, có phân tầng theo mức ưu tiên: 300 phiếu phát triển để chỉnh prompt và danh mục, 500 phiếu đánh giá cuối do người gán nhãn thứ hai giữ ở thư mục riêng. Nhóm phát triển không xem 500 phiếu này. Ngày 80 (25/03/2027) khóa phiên bản prompt và mô hình, rồi chạy mẫu đánh giá cuối đúng một lần (ngày 80–85). Nếu sau khi xem lỗi phải chỉnh tiếp, mẫu này coi như đã dùng; lần đánh giá lại phải dùng 500 phiếu mới chưa dùng để chỉnh (ưu tiên phiếu vận hành gom trong lúc chạy bóng, gán nhãn bởi 2 người; thiếu thì xin thêm phiếu lịch sử).

**Quy tắc quyết định ngày 90 (04/04/2027).** Ngày 90 cam kết **giao kết quả đánh giá cổng Mức 1**, không cam kết bật tự chuyển. Xét theo thứ tự, gặp điều nào trước thì áp dụng điều đó:
1. Có ≥ 1 lỗi nghiêm trọng: **không bật**, dù tỷ lệ đúng cao đến đâu. Giữ Mức 0, phân tích nguyên nhân trong 7 ngày. Chỉ được đánh giá lại một lần theo quy tắc gia hạn bên dưới; lặp lại lỗi nghiêm trọng thì dừng nhánh tự chuyển.
2. Thiếu mẫu (< 500 phiếu đánh giá cuối hoặc < 100 phiếu Cao): không kết luận, giữ Mức 0, áp dụng quy tắc gia hạn.
3. Đúng bộ phận < 90% (dưới sàn PRD): dừng nhánh tự chuyển, giữ AI ở mức gợi ý, không gia hạn.
4. Đúng từ 90% đến dưới 97%: giữ Mức 0, áp dụng quy tắc gia hạn.
5. Đạt toàn bộ cổng (≥ 97%, 0 lỗi nghiêm trọng, đủ mẫu): Trưởng BQL thử và PM ký; **chỉ bật tự chuyển phiếu thường sau khi đủ hai chữ ký**. Cùng ngày quyết định có **bắt đầu chuẩn bị Mức 2** hay không (gom 1.000 phiếu, hồ sơ việc 2). Quyết định **cho vận hành ở Mức 2** là quyết định riêng, sớm nhất ngày 180 (03/07/2027), khi đã qua cổng Mức 2.

**Quy tắc gia hạn (tối đa một lần, 30 ngày).** PM của nhóm đề xuất; Trưởng BQL thử duyệt việc chạy bóng thêm. Điều kiện: có danh sách nguyên nhân lỗi chính, và nếu đã có lỗi nghiêm trọng thì nguyên nhân đã được sửa. Chi phí ước lượng: khoảng 1.040.000 đồng hạ tầng (40 USD × 26.000 đ cho một tháng, nếu phải trả gói trả phí), cộng 137 đồng × số phiếu chạy bóng thêm, cộng công gán nhãn 500 phiếu mới. Đo lại ngày 120 (04/05/2027) trên 500 phiếu mới chưa dùng để chỉnh. Ngày 120 vẫn không đạt toàn bộ cổng thì dừng nhánh tự chuyển, giữ AI ở mức gợi ý.

**Điều kiện lùi mức khi đang chạy và ai có quyền dừng.**
- Lùi một mức ngay (tắt cờ tự chuyển) NẾU xảy ra 1 lỗi nghiêm trọng, HOẶC tỷ lệ nhân viên phải sửa vượt 5% trong 7 ngày liên tiếp, HOẶC khiếu nại do chuyển sai vượt 2% số phiếu trong 30 ngày.
- Lùi về Mức 0 NẾU tỷ lệ đúng bộ phận đo lại < 90% trên 200 phiếu gần nhất, hoặc khi đổi mô hình mà chưa chạy lại bộ đề.
- Quyền dừng: Trưởng BQL thử (bên khách) và PM của nhóm đều được tắt tự chuyển bất cứ lúc nào, không cần họp. Lên lại mức phải qua lại đúng cổng của mức đó.

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 137 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 104 đ
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 70.000 đ
- Doanh thu hoặc giá trị mỗi việc: 3.500 đ
- Nguồn các số trên: Mô hình [Đã đo + ước lượng]: 0,00175 USD mỗi lượt LLM là số đo thật, mức trần chưa trừ cache (LangSmith: 0,76 USD cho 433 lượt, `docs/cost-performance.md` của SC-19, repo riêng tư). Nhân với 3 lượt mỗi phiếu (ước lượng từ log pilot: báo hỏng, hỏi lại vị trí, soạn thẻ) và tỷ giá ước lượng 26.000 đ/USD: 3 × 0,00175 × 26.000 ≈ 137 đ. Hạ tầng [Ước lượng]: hiện chạy gói miễn phí; giả định trả 40 USD mỗi tháng (Supabase, Cloud Run), tức khoảng 1.040.000 đ mỗi tháng, đem chia cho 10.000 việc mỗi tháng gồm cả hỏi đáp ≈ 104 đ. Con số 10.000 việc chỉ là giả định để phân bổ chi phí cố định, không phải sản lượng của pilot. Phút duyệt [Ước lượng]: 1,5 phút đọc thẻ và kiểm loại, bộ phận, mức. Chi phí giờ [Ước lượng]: lương cộng bảo hiểm của nhân viên tiếp nhận khoảng 12 triệu đồng mỗi tháng chia 176 giờ ≈ 70.000 đ. Giá trị mỗi phiếu [Ước lượng]: sản phẩm chưa có doanh thu nên tính theo công thức của đề, phút tiết kiệm ÷ 60 × chi phí giờ = 3 phút phân loại tay ÷ 60 × 70.000 = 3.500 đ. Người duyệt là nhân viên của BQL nên chi phí duyệt do BQL chịu; ở đây vẫn cộng vào để thấy BQL còn lợi bao nhiêu. Số phút duyệt và phút tiết kiệm sẽ được thay bằng số bấm giờ trên 50 phiếu vận hành trước ngày 50 (thuộc việc 1)

**Ngân sách tiền mặt của pilot 90 ngày (khác với phép phân bổ ở trên).** Hạ tầng ước lượng 40 USD × 3 tháng × 26.000 = 3.120.000 đồng, chỉ phát sinh nếu phải chuyển sang gói trả phí. LLM tính riêng: 137 đồng × số phiếu thực tế (ví dụ 1.000 phiếu ≈ 137.000 đồng). Chưa có sản lượng pilot và chưa có ngân sách được duyệt, nên **chưa có mức lỗ tối đa**; đề nghị lãnh đạo duyệt một trần chi. Điều kiện dừng chi tiêu: NẾU chi LLM trung bình 7 ngày vượt 205 đồng mỗi phiếu (1,5 lần ước lượng) THÌ tạm dừng chạy bóng để tìm nguyên nhân; NẾU tổng chi chạm trần được duyệt THÌ dừng chạy bóng.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.991 | 43% |
| Mức 1 | 28% | 731 | 79% |
| Mức 2 | 10% | 416 | 88% |
| Mức 3 | 4% | 311 | 91% |

- Kết luận từ bảng C: SC-19 chưa có doanh thu, nên "biên" ở đây là **biên ước lượng trên giá trị thời gian tiết kiệm** (3.500 đ mỗi phiếu), không phải biên lợi nhuận. Biên đạt mức nhóm cần (≥ 60%) **từ Mức 1** (79%, chi phí 731 đ mỗi phiếu). Mức 0 chỉ được 43% vì duyệt 100% tốn 1.750 đ mỗi phiếu, gấp hơn 7 lần phần mô hình cộng hạ tầng (241 đ). Vậy Mức 0 phải ngắn: chỉ chạy bóng để có số đo cho cổng Mức 1, không kéo dài quá ngày 90, hoặc ngày 120 nếu được gia hạn. Đích của 12 tháng là Mức 2 (88%). Mức 3 chỉ thêm 3 điểm (91%) mà cổng cần 3.000 phiếu, nên chỉ làm khi đã đủ dữ liệu. Độ nhạy, vì phút duyệt và phút tiết kiệm đều là ước lượng: Mức 1 vẫn ≥ 60% khi mỗi lần duyệt mất tới 3,5 phút, hoặc khi phân loại tay chỉ tiết kiệm 2 phút (69%); Mức 0 chỉ đạt 60% nếu phân loại tay tốn ≥ 4,3 phút. **Nếu pilot ít lượt dùng hơn**: hạ tầng là chi phí cố định khoảng 1.040.000 đ mỗi tháng, nên dưới khoảng 1.350 việc mỗi tháng thì phần hạ tầng mỗi việc vượt 773 đ và biên Mức 1 rơi dưới 60% (ví dụ 1.000 việc mỗi tháng: 52%). Tiền mặt của pilot vẫn nhỏ, nhưng quyết định mở rộng phải dùng sản lượng đo thật, không dùng giả định 10.000 việc.
