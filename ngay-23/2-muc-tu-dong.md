# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tên repo và danh sách file, soạn danh sách nghi vấn (thiếu file, sai tên) kèm căn cứ và độ tin cậy | TA đối chiếu từng nghi vấn với repo, sửa, rồi mới gửi kết quả cho học viên; học viên tự sửa repo và tự nộp link | Không cần: điểm xuất phát | Dữ liệu: file yêu cầu (việc 1) cho 2 lab đầu. Hạ tầng: đọc repo public qua GitHub API chỉ đọc; nhật ký từng lần kiểm. Tuân thủ: ghi rõ kết quả do AI soạn, TA đã duyệt (slide trang 55). Con người: 1 TA nhận hàng chờ, trả trong 12 giờ | 100% | TA của lớp thử |
| Mức 1 · Hỗ trợ có duyệt | Tự trả kết quả cho học viên ở các mục độ tin cậy Cao; mục không chắc thì hiện thẻ đối chiếu (việc 4) | TA duyệt mọi mục độ tin cậy Thấp và lấy mẫu 10% kết quả còn lại; học viên tự đối chiếu thẻ trước khi chọn Đạt | 0 lần AI báo Đạt cho repo thật ra thiếu file bắt buộc, trên ≥ 300 repo (200 của bộ đề và ≥ 100 lượt kiểm thật ở Mức 0), tức lỗi này dưới khoảng 1%; và TA phải sửa < 10% số kết luận ở Mức 0. Người xác nhận: TA trưởng lớp thử, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 200 repo (việc 2). Hạ tầng: nhãn độ tin cậy, hàng chờ TA, thẻ đối chiếu. Tuân thủ: chỉ đọc tên file, không lưu nội dung file. Con người: cài sẵn 5% ca biết trước là sai vào hàng chờ để đo TA có đọc thật không | 30% | TA của lớp thử |
| Mức 2 · Tự động một phần | Tự kiểm mỗi lần học viên dán link và trả kết quả ngay; tự chuyển cho TA khi độ tin cậy Thấp | TA xử lý ca được chuyển lên trước hạn nộp và kiểm ngẫu nhiên 5%; học viên vẫn tự nộp link | Kết luận đúng ≥ 97% số mục trên ≥ 500 repo của bộ đề mở rộng; 0 lần báo Đạt sai cho repo thiếu file trên ≥ 1.000 lượt kiểm ở Mức 1 (lỗi dưới khoảng 0,3%); học viên bắt được file sai tên cài sẵn ≥ 80% trên ≥ 100 lần cài (buổi thử ngày 19: 2 trên 3 tester bỏ sót). Người xác nhận: trưởng nhóm sản phẩm và TA trưởng cùng ký | Dữ liệu: bộ đề ≥ 500 repo; file yêu cầu cho mọi lab trong kỳ. Hạ tầng: bảng giám sát tỷ lệ đúng theo lab và theo phiên bản mô hình; công tắc lùi về Mức 1. Tuân thủ: phân loại rủi ro xong (việc 5) trước khi lên mức này. Con người: TA trực ca chuyển lên trong ngày hạn nộp | 10% | TA trực ca |
| Mức 3 · Tự động có giám sát | Tự kiểm repo của cả lớp 24 giờ trước hạn và tự nhắc học viên còn thiếu file (việc 6) | TA theo dõi bảng số liệu, xử lý khiếu nại và ngoại lệ; phụ trách đào tạo có quyền dừng cả hệ thống | 0 lần báo Đạt sai trên ≥ 3.000 lượt kiểm ở Mức 2 (lỗi dưới khoảng 0,1%); khiếu nại AI báo sai < 1% trên ≥ 500 bài; bài phải xin nộp lại giảm ≥ 50% so với lớp không dùng. Người xác nhận: phụ trách đào tạo của chương trình | Dữ liệu: lịch hạn nộp lấy từ LMS. Hạ tầng: gửi nhắc tự động, nút dừng toàn hệ thống. Tuân thủ: học viên đồng ý nhận nhắc. Con người: người trực khiếu nại; kế hoạch lùi về Mức 2 | 3% | TA trực ca |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 100 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 100 đ
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 60.000 đ
- Doanh thu hoặc giá trị mỗi việc: 3.000 đ
- Nguồn các số trên: "việc" là một lần kiểm repo. Sản phẩm không có doanh thu nên giá trị là ước lượng theo thời gian học viên khỏi phải tự kiểm: P01 tự kiểm cấu trúc nộp bài mất 2–3 phút mỗi lần (ghi chép phỏng vấn P01 ngày 17, dòng "Khó khăn và workaround"), lấy mức 3 phút nhân 60.000 đ/giờ. Chi phí giờ 60.000 đ lấy từ bản mẫu, slide trang 57, dùng cho cả TA và học viên. 2 phút mỗi lần duyệt là ước lượng của tôi: TA chỉ đối chiếu các mục AI đã chỉ ra nên nhanh hơn tự kiểm. Mô hình 100 đ là ước lượng cho khoảng 2.000 token vào và 400 token ra với một mô hình loại nhỏ; hạ tầng 100 đ là ước lượng chia một máy chủ nhỏ cho vài nghìn lần kiểm mỗi tháng. Giá trị chưa tính phần lớn nhất là tránh bài bị 0 điểm hoặc phải làm đơn nộp lại, nên đây là ước lượng thấp; tự tin 0,5

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 2.200 | 27% |
| Mức 1 | 30% | 800 | 73% |
| Mức 2 | 10% | 400 | 87% |
| Mức 3 | 3% | 260 | 91% |

- Kết luận từ bảng C: tôi đặt mức cần đạt là biên ≥ 60%, tức chi phí một lần kiểm không quá 40% thời gian nó tiết kiệm. Mức 0 chỉ đạt 27% (2.200 đ cho 3.000 đ giá trị) vì TA duyệt mọi kết quả, nên Mức 0 chỉ chạy cho 2 lab đầu của lớp thử, đủ để đo mốc ban đầu và gom ≥ 100 lượt kiểm thật cho cổng Mức 1. Từ Mức 1 biên đã là 73%. Đích là Mức 2 (87%), vì ở đó học viên nhận kết quả ngay, điều ngày 17 cho thấy quan trọng hơn: biết lỗi chỉ có ích khi còn thời gian sửa. Mức 3 chỉ thêm 4 điểm biên (91%) nên không đáng lên sớm; lý do lên là việc nhắc trước hạn, không phải tiết kiệm.
