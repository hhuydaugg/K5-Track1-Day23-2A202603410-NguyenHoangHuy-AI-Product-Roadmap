# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Chuẩn hóa yêu cầu nộp bài của từng lab thành một file máy đọc được (quy tắc tên repo, danh sách file bắt buộc); cho đội học liệu và cho AI kiểm repo | Một nguồn yêu cầu duy nhất, không còn chỗ LMS và README nói khác nhau | Ta tin rằng gom yêu cầu nộp bài của mỗi lab vào một file lấy từ README của repo lớp sẽ bỏ được chỗ lệch giữa LMS và README mà P01 gặp, và cho AI một đáp án chuẩn để đối chiếu | 100% lab của lớp thử có file yêu cầu; 0 chỗ lệch khi so tự động file đó với README repo lớp; kiểm trước ngày 30 |
| 2 | Xây bộ đề 200 repo có đáp án (việc chìm); cho đội sản phẩm | Đo được AI kiểm đúng tới đâu trước khi học viên dùng | Ta tin rằng 200 repo mẫu, gồm repo lab công khai đã xin phép và bản cài sẵn lỗi sai tên, thiếu file, với đáp án do 2 TA lập độc lập, sẽ đủ để chấm tỷ lệ đúng của AI ở Mức 0 và Mức 1 | Đủ 200 repo; đáp án của 2 TA khớp nhau ≥ 95% số mục; xong trước ngày 30 |
| 3 | AI kiểm tên repo và các file theo file yêu cầu, trả danh sách thiếu, sai tên kèm độ tin cậy; cho học viên trước khi dán link lên LMS | Giảm số bài phải xin nộp lại vì sai tên repo hoặc thiếu file | Ta tin rằng một lần kiểm đối chiếu đúng yêu cầu của lab trước khi nộp sẽ giảm bài sai format, vì tự dò bằng mắt hay nhờ AI chung chung dễ sót tên file | AI kết luận đúng ≥ 97% số mục trên bộ đề 200 repo trước ngày 60; số bài sai tên repo hoặc thiếu file ở lớp thử giảm ≥ 50% so với 2 lab đầu, đo ở ngày 90 |
| 4 | Thẻ đối chiếu: ở mục AI không chắc, hiện tên file yêu cầu cạnh tên file trong repo, tô chỗ khác, phải bấm xác nhận mới chọn được Đạt; cho học viên | Học viên tự bắt được chỗ AI sai thay vì tin nhãn Đạt | Ta tin rằng đặt hai tên cạnh nhau ngay trong thẻ sẽ khiến học viên tự phát hiện file sai tên, lỗi mà 2 trên 3 tester đã bỏ sót ở buổi thử ngày 19 | ≥ 80% lần học viên bắt được file sai tên cài sẵn, trên ≥ 100 lần cài, trước ngày 45 |
| 5 | Phân loại rủi ro và chốt quy tắc dữ liệu (việc chìm): chỉ đọc repo, không lưu nội dung file, báo học viên đang dùng AI; cho chương trình học | Đủ điều kiện tuân thủ trước khi AI trả kết quả thẳng cho học viên ở Mức 2 | Ta tin rằng làm phân loại rủi ro và quy tắc dữ liệu ngay từ đầu sẽ cho phép lên Mức 2 đúng hẹn, không phải dừng giữa chừng vì thiếu bằng chứng tuân thủ | Bản phân loại được phụ trách đào tạo ký; 0 quyền ghi vào repo học viên; 100% màn hình kết quả có dòng báo AI; trước ngày 45 |
| 6 | Nhắc tự động học viên còn thiếu file 24 giờ trước hạn nộp; cho học viên | Lỗi được phát hiện khi còn đủ thời gian sửa | Ta tin rằng nhắc trước 24 giờ sẽ biến lỗi phát hiện sát hạn thành lỗi được sửa, vì ngày 17 cho thấy biết lỗi chỉ có ích khi còn thời gian (P02) | ≥ 70% học viên được nhắc sửa xong trước hạn, trên ≥ 200 lần nhắc, đo ở ngày 270 |
| 7 | AI chấm sơ bộ nội dung bài theo rubric (ý tưởng gốc ngày 17); cho học viên | Học viên biết bài đã đủ tốt chưa trước khi nộp | Ta tin rằng nhận xét theo từng tiêu chí rubric trước hạn sẽ làm điểm bài nộp cuối cao hơn | Nhóm dùng có điểm TA chấm cao hơn nhóm không dùng ≥ 0,5 trên thang 10, trên ≥ 200 bài, đo ở ngày 270 |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,7 | 0,3 | 0,1 | 5,70 | 1 | Tự làm | Dữ liệu riêng của chương trình (README các repo lớp đã công khai), rủi ro bị nuốt 0,1; là đầu vào của việc 2, 3, 4. Sẵn sàng đánh giá chỉ 0,3 vì bộ đề chưa có, dù so file với README làm tự động được |
| 2 | 5 | 3 | 0,8 | 2 | 0,6 | 0,2 | 0,1 | 3,99 | 3 | Tự làm | Không có bộ đề thì không có cổng nào đo được (NV0 dòng 4 là Chưa). Repo công khai có sẵn nhưng phải xin phép, nên dữ liệu 0,6 |
| 3 | 5 | 4 | 0,8 | 3 | 0,5 | 0,2 | 0,5 | 2,70 | 5 | Tự làm | Việc lõi, điểm thấp vì chưa có bộ đề (0,2) và rủi ro bị nuốt 0,5: P01, P02 đã tự nhờ AI chung kiểm cấu trúc. Phần không bị nuốt là file yêu cầu chuẩn của việc 1, nên làm cùng tầng với việc 1, 2, 4 |
| 4 | 3 | 4 | 0,5 | 1 | 0,6 | 0,3 | 0,2 | 3,92 | 4 | Tự làm | Công sức 1 vì giao diện đã có từ prototype ngày 19. Tự tin 0,5 vì lỗi tin AI đã thấy ở 2 trên 3 tester nhưng cách sửa chưa được thử. Độ phủ 3 vì chỉ áp cho mục AI không chắc |
| 5 | 5 | 2 | 0,8 | 1 | 0,5 | 0,3 | 0 | 5,60 | 2 | Tự làm | Hạn cứng: theo slide trang 55, phải báo người dùng đang dùng AI từ Mức 0 và phân loại rủi ro trước Mức 2. Công sức 1, không ai làm thay được |
| 6 | 4 | 3 | 0,5 | 2 | 0,3 | 0,2 | 0,3 | 1,59 | 6 | Chờ | Cần lịch hạn nộp từ LMS (dữ liệu 0,3) và việc 3 chạy ổn ở Mức 2 trước. Xem lại ngày 150 |
| 7 | 5 | 4 | 0,5 | 5 | 0,3 | 0,1 | 0,8 | 0,72 | 7 | Không làm | Rủi ro bị nuốt 0,8: mô hình nền đã nhận xét bài viết khá tốt, học viên đã dùng. Công sức 5, chưa có bộ đề chấm nội dung, và Pain A ngày 17 mới có bằng chứng rõ ở 1 trên 3 người |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: việc 1 có điểm cơ bản 8,00 (độ phủ 5, tác động 4, công sức 2) và chỉ bị trừ ít: rủi ro bị nuốt 0,1 vì dựa trên dữ liệu riêng của chương trình, sẵn sàng trung bình 0,5. Việc 5 bám sát (5,60) nhờ công sức 1 nhưng tác động chỉ 2; việc lõi 3 xếp thứ 5 vì bộ đề chưa có (0,2) và rủi ro bị nuốt 0,5, và việc 1, 2, 4 chính là những việc nâng các hệ số đó cho việc 3.
