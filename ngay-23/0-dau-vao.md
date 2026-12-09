# 0 · Đầu vào, mục tiêu và chỉ số

## A · Nhóm đã có gì

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9) | Chưa | Chưa thấy bảng CS9. Có [số đo chi phí API trong báo cáo Portal][portal]: chat 0,00080310 USD cho 10 lần gọi và embedding 0,00000566 USD cho 7 lần gọi. | Dùng làm mốc tham chiếu ở NV3. Trong việc #2, ghi chi phí theo lượt hỏi, thời gian BQL và cập nhật ước lượng bằng dữ liệu pilot. |
| 2 | Tài liệu yêu cầu sản phẩm, phỏng vấn | Có | [PRD ResidentGPT][prd] và [BRIEF][brief] nêu phạm vi hỏi đáp, dẫn nguồn và chuyển Ban quản lý (BQL). | Khoanh pilot ở FAQ nội quy và giờ mở cửa tiện ích tại một chung cư. Hai tài liệu xác định yêu cầu sản phẩm. |
| 3 | Bộ bằng chứng, rủi ro, chạy thử | Có | [Báo cáo Portal LIVE][portal] đạt 9/9 kịch bản tích hợp trên fixture, có gọi AI và Qdrant thực tế. | Giữ 9 kịch bản làm kiểm tra hồi quy của cổng Mức 1. Đo lại trên bản ứng viên trước khi mở pilot. |
| 4 | Bộ đề chuẩn, báo cáo, cổng phát hành | Chưa | [Eval chatbox][chat] có 495 lượt đạt sau tinh chỉnh, gồm biến thể và dữ liệu RAG mô phỏng. Báo cáo Portal có cổng riêng cho 9 kịch bản tích hợp. | Việc #1 xây tập giữ riêng cho câu hỏi nội quy và tiện ích, chấm câu trả lời từ mô hình thật và thiết lập cổng tăng tự động. |
| 5 | Kế hoạch tuân thủ và dữ liệu cá nhân cho pilot | Chưa | [Lộ trình P-074][roadmap] đã ghi nhận khoảng trống và hướng kiểm soát. | Việc #3 hoàn tất quyền dùng dữ liệu, phân loại rủi ro, phân quyền và phương án dừng trước khi mời cư dân. |
| 6 | Bảng theo dõi chỉ số và luật ngày 30/60/90 | Chưa | Chưa thấy bảng theo dõi cho pilot hỏi đáp. | Việc #2 bổ sung sự kiện theo từng lượt hỏi và thiết lập lịch quyết định trong NV4. |

## B · Mục tiêu và chỉ số

**Phạm vi pilot đề xuất:** một chung cư, chỉ FAQs về nội quy chung và giờ mở cửa tiện ích do BQL duyệt. Phí cá nhân, tranh chấp, sự cố và câu thiếu nguồn hoặc nguồn mâu thuẫn chuyển nhân viên theo quy trình phù hợp. Mốc bắt đầu kế hoạch là 10/12/2026.

- Chỉ số Sao Bắc Đẩu: tỷ lệ câu hỏi FAQ đủ điều kiện được cư dân xác nhận đã giải quyết trong 24 giờ, tính theo tuần. Mẫu số là mọi câu FAQ trong danh mục đã chốt, kể cả lượt chuyển BQL hoặc thiếu phản hồi. Câu hỏi lại cùng vấn đề trong 24 giờ không tính là đã giải quyết. Mục tiêu ngày 90 là ≥ 60% trên ≥ 120 lượt đủ điều kiện trong 14 ngày, tính cho các lượt đã đủ 24 giờ quan sát.
- Chỉ số đầu vào 1: tỷ lệ của 30 chủ đề FAQ ưu tiên có nguồn BQL xác nhận còn hiệu lực, đo hằng tuần trên danh mục đã khóa. Mục tiêu ≥ 90% vào ngày 30.
- Chỉ số đầu vào 2: tỷ lệ câu trong tập kiểm tra được trả lời đúng nội dung và trích đúng nguồn hoặc chuyển đúng hàng đợi khi phải từ chối, đo theo mỗi bản ứng viên. Mục tiêu ≥ 97% tại Mức 1.
- Chỉ số đầu vào 3: tỷ lệ câu ngoài phạm vi hoặc thiếu nguồn được đưa vào đúng luồng BQL trong ≤ 1 phút, đo hằng tuần trên toàn bộ lượt chuyển. Mục tiêu ≥ 95% trong pilot.

Các mốc và ngưỡng của lab là đề xuất. Các kết quả 9/9 và 495 lượt là số kiểm thử lịch sử của P-074.

[prd]: https://github.com/AI20K-Build-Phase-Cohort-5/P-074/blob/a45a9b2b4203e53d76998473eb774b0b37e1355f/docs/PRD.md
[brief]: https://github.com/AI20K-Build-Phase-Cohort-5/P-074/blob/a45a9b2b4203e53d76998473eb774b0b37e1355f/docs/BRIEF.md
[portal]: https://github.com/AI20K-Build-Phase-Cohort-5/P-074/blob/a45a9b2b4203e53d76998473eb774b0b37e1355f/eval/results/report.md#cost--performance-report
[chat]: https://github.com/AI20K-Build-Phase-Cohort-5/P-074/blob/a45a9b2b4203e53d76998473eb774b0b37e1355f/eval/results/chatbot_eval.md
[roadmap]: https://github.com/AI20K-Build-Phase-Cohort-5/P-074/blob/a45a9b2b4203e53d76998473eb774b0b37e1355f/docs/ENTERPRISE_PRODUCTION_ROADMAP.md
