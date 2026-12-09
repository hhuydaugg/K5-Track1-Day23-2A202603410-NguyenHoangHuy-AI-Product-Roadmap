# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc 1 chuẩn hóa yêu cầu nộp bài; việc 2 bộ đề 200 repo; việc 3 AI kiểm repo cho một lớp thử, kèm thẻ đối chiếu (việc 4); việc 5 phân loại rủi ro | Việc 3 lên Mức 2 cho mọi lab của khóa: AI trả kết quả ngay khi học viên dán link, tự chuyển TA khi không chắc | Việc 6 nhắc tự động học viên còn thiếu file trước hạn nộp; mở sản phẩm cho các track khác |
| 2. Giả thuyết | Ta tin rằng học viên nộp sai format vì yêu cầu lệch giữa LMS và README và vì tự dò bằng mắt dễ sót tên file; một nguồn yêu cầu duy nhất cộng một lần AI kiểm trước khi nộp sẽ giảm số bài phải xin nộp lại | Ta tin rằng khi kết quả đến ngay lúc dán link, không phải chờ TA, học viên sẽ kiểm sớm hơn và sửa kịp trước hạn nhiều hơn | Ta tin rằng nhắc sớm sẽ biến lỗi phát hiện sát hạn thành lỗi được sửa |
| 3. Chỉ số và ngưỡng | AI kết luận đúng ≥ 97% số mục trên bộ đề 200 repo; ≥ 60% bài của lớp thử có ít nhất một lần kiểm trước hạn; bài sai tên repo hoặc thiếu file giảm ≥ 50% so với 2 lab đầu | ≥ 70% bài của khóa có ít nhất một lần kiểm trước hạn; bài phải xin nộp lại giảm ≥ 50% so với lớp không dùng; khiếu nại AI báo sai < 2% | ≥ 70% học viên được nhắc sửa xong trước hạn |
| 4. Mức tự động | Mức 0 cho 2 lab đầu, rồi lên Mức 1 | Mức 1 lên Mức 2 | Mức 2 lên Mức 3 |
| 5. Cổng đánh giá | 0 lần báo Đạt sai cho repo thiếu file trên ≥ 300 repo (lỗi dưới khoảng 1%); TA phải sửa < 10% số kết luận ở Mức 0; TA trưởng lớp thử xác nhận | Đúng ≥ 97% trên ≥ 500 repo; 0 lần báo Đạt sai trên ≥ 1.000 lượt kiểm; học viên bắt được file sai tên cài sẵn ≥ 80% trên ≥ 100 lần cài (buổi thử ngày 19: 2 trên 3 tester bỏ sót); trưởng nhóm sản phẩm và TA trưởng ký | 0 lần báo Đạt sai trên ≥ 3.000 lượt kiểm ở Mức 2; khiếu nại < 1% trên ≥ 500 bài; phụ trách đào tạo ký |
| 6. Điều kiện cần | Dữ liệu: file yêu cầu cho mọi lab trong 3 tháng, bộ đề 200 repo có đáp án của 2 TA. Hạ tầng: GitHub API chỉ đọc, nhật ký từng lần kiểm. Tuân thủ: dòng báo kết quả do AI soạn. Con người: 1 TA nhận hàng chờ, trả trong 12 giờ | Phân loại rủi ro xong (việc 5); bộ đề ≥ 500 repo; bảng giám sát theo lab và phiên bản mô hình; công tắc lùi về Mức 1; TA trực ngày hạn nộp | Lịch hạn nộp lấy từ LMS; học viên đồng ý nhận nhắc; nút dừng toàn hệ thống |
| 7. Căn cứ kinh tế | Giá trị ước lượng 3.000 đ mỗi lần kiểm (3 phút tự kiểm của P01 ngày 17, nhân 60.000 đ/giờ). Mức 0 tốn 2.200 đ, biên 27%, nên chỉ chạy 2 lab; Mức 1 tốn 800 đ, biên 73% | Mức 2 tốn 400 đ mỗi lần kiểm, biên 87%: đây là mức đích | Mức 3 biên 91%, chỉ hơn Mức 2 bốn điểm; chỉ làm nếu nhắc trước hạn tăng được số bài sửa kịp |
| 8. Điều kiện dừng | NẾU vào ngày 60 AI kết luận đúng dưới 90% số mục trên bộ đề 200 repo, hoặc dưới 30% bài của lớp thử có chạy kiểm trước hạn, THÌ dừng phần AI, giữ lớp thử ở Mức 0 và chỉ làm tiếp việc 1: phát file yêu cầu chuẩn để học viên tự đối chiếu | NẾU khiếu nại AI báo sai vượt 2% trên 500 bài, hoặc có một bài bị 0 điểm vì AI báo Đạt sai, THÌ lùi về Mức 1 ngay trong ngày | Bỏ việc này nếu LMS hoặc GitHub Classroom ra tính năng kiểm cấu trúc nộp bài đạt ≥ 90% trên bộ đề; khi đó chuyển sang dùng sẵn và chỉ giữ file yêu cầu |

- Ngày giao của tầng Bây giờ: ngày 60 (file yêu cầu cho các lab của lớp thử, bộ đề 200 repo, AI kiểm chạy ở lớp thử và kết quả cổng Mức 1)
- Ngày ra quyết định của tầng Tiếp theo: ngày 90 (lên Mức 2 cho cả khóa hay không); ngày 180 quyết định giữ Mức 2 hay lùi về Mức 1
