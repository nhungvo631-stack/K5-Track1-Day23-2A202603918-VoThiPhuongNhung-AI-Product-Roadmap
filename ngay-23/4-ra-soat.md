# 4 · Lịch rà soát và khám nghiệm trước

## A · Lịch rà soát

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 · 09/01/2027 | ≥ 90% của 30 chủ đề có nguồn được BQL duyệt. Đối chiếu danh mục nguồn sắp hết hiệu lực và tần suất hỏi theo từng chủ đề. | Nếu thiếu nguồn thì bổ sung hoặc gỡ chủ đề khỏi phạm vi gửi tự động, giữ danh mục đo gốc để thấy khoảng trống. | Trưởng BQL và trưởng sản phẩm. |
| Ngày 60 · 08/02/2027 | ≥ 97% đúng trên ≥ 500 ca giữ riêng, 0 lỗi nghiêm trọng trên ≥ 500 ca an toàn, ≥ 80% chấm 4–5/5 trên ≥ 50 phản hồi và 9/9 hồi quy. Kiểm 4/4 mục #3 và 2/2 diễn tập ≤ 15 phút. | Ký mở Mức 1 nếu đạt toàn bộ. Thiếu mẫu hoặc một mục chưa đạt thì giữ Mức 0 và báo rủi ro mốc pilot. | Trưởng sản phẩm và trưởng BQL. |
| Ngày 90 · 10/03/2027 | ≥ 60% xác nhận giải quyết trong 24 giờ trên ≥ 120 lượt đủ điều kiện trong 14 ngày. Kiểm thêm ≥ 95% lượt cần chuyển đến đúng luồng trong ≤ 1 phút, biên mục tiêu ≥ 60% và 0 lỗi nghiêm trọng. | Tiếp tục ở Mức 1 nếu đạt và an toàn. Nếu thiếu mẫu hoặc trượt Sao Bắc Đẩu, dừng mở rộng và lùi Mức 0. Nếu chỉ trượt chuyển luồng hoặc biên, giữ phạm vi hiện tại để sửa rồi đo lại. | Trưởng sản phẩm và trưởng BQL. |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại cổng của mức hiện tại và 9/9 hồi quy trên cùng fixture. So chi phí/lượt với bản hiện hành, ngưỡng tăng tối đa 10% và biên tối thiểu 60%. | Chạy song song ngoại tuyến, giữ bản hiện tại nếu còn được hỗ trợ. Chỉ chuyển khi đạt cổng, có người trực và phục hồi được. Nếu bản cũ ngừng trước khi có ứng viên đạt, khóa gửi tự động và dùng hàng chờ BQL. | Trưởng kỹ thuật đề xuất, trưởng sản phẩm và trưởng BQL ký. |
| Giá mô hình thay đổi | Khi giá tăng ≥ 20%, tính lại chi phí theo log sử dụng và biên từng mức. Ngưỡng biên ≥ 60%. | Giảm ngữ cảnh thừa hoặc đánh giá nhà cung cấp khác nếu biên giảm dưới ngưỡng. Mọi thay đổi mô hình vẫn qua cổng. | Trưởng sản phẩm và phụ trách ngân sách. |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So trên ≥ 100 câu FAQ giữ riêng. Xét mua tính năng chung khi đúng nghĩa/nguồn ≥ 95% và chi phí thấp hơn dự toán tự làm ≥ 20%, đồng thời đáp ứng quyền dùng dữ liệu. | Thử mua thành phần chung như dịch nếu qua bài so sánh. Giữ luồng phê duyệt nguồn theo chung cư do BQL kiểm soát. | Trưởng sản phẩm, trưởng kỹ thuật và phụ trách dữ liệu. |
| Quy định mới hoặc hạn tuân thủ | Rà soát 100% luồng chịu tác động. Nếu còn ≥ 1 kiểm soát chưa hoàn tất ở mốc 30 ngày trước hạn, đánh dấu mốc bắt buộc. | Bổ sung kiểm soát và bằng chứng. Nếu còn mục bắt buộc chưa hoàn tất tại hạn, tắt tính năng liên quan trước khi quy định áp dụng. | Phụ trách tuân thủ và trưởng BQL. |

## B · Khám nghiệm trước

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Cư dân vẫn phải hỏi BQL lại vì câu trả lời chưa giải quyết được vấn đề trong 24 giờ. | Điều kiện dừng | NV4 dòng 8 tầng Bây giờ, dừng và lùi Mức 0 nếu Sao Bắc Đẩu < 60% hoặc thiếu mẫu ở ngày 90. |
| 2 | BQL thay nội quy nhưng câu trả lời vẫn dựa vào phiên bản cũ. | Việc tầng Bây giờ | NV4 dòng 1 và 6 tầng Bây giờ, chuẩn hóa nguồn theo phiên bản và hiệu lực trong #1, có BQL ký. |
| 3 | Nhà cung cấp thông báo ngừng mô hình trong lúc chưa có bản thay thế đủ chất lượng. | Rủi ro theo dõi | NV4 mục A, dòng mô hình mới hoặc bị ngừng, đóng gửi tự động và giữ hàng chờ khi chưa có ứng viên đạt cổng. |
