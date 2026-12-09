# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | File yêu cầu có cho 100% lab đã mở của lớp thử; bộ đề đủ 200 repo, đáp án 2 TA khớp ≥ 95%; ở Mức 0, tỷ lệ kết luận TA phải sửa (mục tiêu < 10%) | Đủ thì tiếp tục gom lần kiểm thật cho cổng Mức 1; thiếu thì dời cổng Mức 1 và dồn người làm bộ đề | Trưởng nhóm sản phẩm, cùng TA trưởng lớp thử |
| Ngày 60 | Cổng Mức 1: 0 lần báo Đạt sai trên ≥ 300 repo, TA sửa < 10%. Điều kiện dừng: đúng ≥ 90% trên bộ đề và ≥ 30% bài có chạy kiểm trước hạn | Lên Mức 1; hoặc ở lại Mức 0 thêm 2 lab; hoặc dừng phần AI theo điều kiện dừng | TA trưởng ký cổng; trưởng nhóm sản phẩm quyết dừng hay tiếp |
| Ngày 90 | Đúng ≥ 97% trên bộ đề 200 repo; ≥ 60% bài có kiểm trước hạn; bài sai tên repo hoặc thiếu file giảm ≥ 50% so với 2 lab đầu | Đi tiếp: chuẩn bị Mức 2 cho cả khóa. Sửa: thêm repo vào bộ đề, sửa thẻ đối chiếu. Đổi hướng: chỉ giữ file yêu cầu. Dừng | Phụ trách đào tạo của chương trình, theo đề xuất của trưởng nhóm sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề trên mô hình mới: chỉ đổi khi đúng ≥ 97% và 0 lần báo Đạt sai; tính lại chi phí mỗi lần kiểm | Đổi mô hình; giữ mô hình cũ; hoặc lùi một mức trong lúc chạy lại | Kỹ sư chạy bộ đề; trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Chi phí mỗi lần kiểm ở mức đang chạy: biên dưới 60%, hoặc chi phí mô hình tăng > 50% | Đổi sang mô hình rẻ hơn sau khi chạy lại bộ đề; nếu giá giảm thì cân nhắc thêm việc vào tầng Tiếp theo | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Chạy tính năng có sẵn (LMS, GitHub Classroom, trợ lý AI chung) trên bộ đề: đúng ≥ 90% số mục | Chuyển việc 3 sang Mua hoặc dùng sẵn; giữ việc 1 vì file yêu cầu là dữ liệu riêng của chương trình | Trưởng nhóm sản phẩm và phụ trách đào tạo |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn Luật Trí tuệ nhân tạo hoặc quy định dữ liệu học viên của trường: 100% lần kiểm phải có nhật ký và dòng báo AI | Ghi hạn tuân thủ thành mốc cứng ở tầng Bây giờ; thiếu bằng chứng thì lùi về Mức 1 cho tới khi đủ | Phụ trách đào tạo, cùng bộ phận pháp chế của trường |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Học viên tin nhãn Đạt của AI mà không đối chiếu; AI sai ở mục không chắc nên bài vẫn nộp sai tên và bị 0 điểm. Buổi thử ngày 19 đã thấy điều này: 2 trên 3 tester bỏ sót file sai tên | Việc tầng Bây giờ | Việc 4 (thẻ đối chiếu) ở dòng 1 tầng Bây giờ; chỉ số bắt lỗi cài sẵn ≥ 80% ở dòng 5 tầng Tiếp theo |
| 2 | Học viên không dùng, vì đã quen nhờ AI chung kiểm cấu trúc (P01, P02 ngày 17) hoặc quên kiểm trước khi nộp | Điều kiện dừng | Dòng 8 tầng Bây giờ: dưới 30% bài có chạy kiểm vào ngày 60 thì dừng phần AI |
| 3 | Chương trình đổi cách nộp bài, hoặc LMS, GitHub Classroom có sẵn tính năng kiểm cấu trúc, làm sản phẩm thừa | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn" ở mục A của file này; dòng 8 tầng Sau này |
