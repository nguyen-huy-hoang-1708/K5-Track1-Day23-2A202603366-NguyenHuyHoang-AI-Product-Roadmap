# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Ngày 30 (13/01/2027): tỷ lệ nhân viên phải sửa nháp (ngưỡng < 15%, báo động ≥ 25%) trên các tin đã chạy; bộ đề đủ 200 ca và 2 người chấm khớp ≥ 90%; 100% hội thoại có câu báo AI | Đi tiếp Mức 0; nếu sửa ≥ 25% thì sửa prompt trước khi gom tiếp mẫu cho cổng; bộ đề chưa đủ 200 ca thì dồn người làm bộ đề, chưa xét cổng | Trưởng nhóm sản phẩm |
| Ngày 60 | Ngày 60 (12/02/2027): cổng Mức 1 (sửa < 15% trên ≥ 500 tin, 0 lỗi nghiêm trọng trên ≥ 1.000 tin); số nhà xe đồng ý trả ≥ 1.500 đ/tin (ngưỡng ≥ 2/3); chi phí mô hình + hạ tầng thật ≤ 300 đ/tin | Qua cổng: bật Mức 1. Không qua: giữ Mức 0, nhưng nếu sửa ≥ 25% hoặc dưới 2/3 nhà xe chịu giá thì áp điều kiện dừng: dừng mở rộng, đổi prompt hoặc gói giá | Trưởng nhóm sản phẩm xác nhận cổng; chủ dịch vụ quyết giá |
| Ngày 90 | Ngày 90 (14/03/2027): Mức 1 đã chạy chưa; lỗi nghiêm trọng tới khách = 0; biên thật ở Mức 1 (dự kiến 57%, ngưỡng ≥ 50%); thời gian xử lý trung vị ≤ 1 phút/tin | Đi tiếp: chuẩn bị Mức 2 (tầng Tiếp theo). Sửa: ở lại Mức 1 thêm 30 ngày nếu chỉ trượt biên. Đổi hướng: biên < 30% thì đổi gói giá. Dừng: còn ở Mức 0 hoặc có lỗi nghiêm trọng lặp lại | Chủ dịch vụ, sau khi nghe trưởng nhóm sản phẩm và trưởng ca |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 200 ca và 1.000 tin giữ kín trên mô hình mới: tỷ lệ ca đạt không thấp hơn bản đang chạy, 0 lỗi nghiêm trọng; tính lại chi phí mỗi tin (ngưỡng ≤ 250 đ trước duyệt) | Đổi mô hình nếu qua cả hai ngưỡng; không qua thì giữ mô hình cũ và ghi ngày ngừng làm mốc cứng; báo nhân viên trực khi hành vi đổi, theo dõi khiếu nại 2 tuần | Kỹ sư chạy bộ đề; trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Tính lại chi phí và biên theo 4 mức bằng scripts/tinh_diem.py; ngưỡng: Mức 2 vẫn ≥ 60%, Mức 1 vẫn ≥ 50% | Giá giảm: cân nhắc hạ giá thu nhà xe hoặc lên Mức 2 sớm hơn nếu đã qua cổng. Giá tăng làm Mức 2 < 60%: chuyển mô hình rẻ hơn sau khi chạy lại bộ đề, hoặc tăng giá | Trưởng nhóm sản phẩm đề xuất; chủ dịch vụ quyết |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Zalo OA hoặc nền tảng bán vé ra trả lời tự động hay giữ chỗ miễn phí: so tỷ lệ ca đạt của họ trên bộ đề 200 ca với của mình (ngưỡng: mình cao hơn ≥ 5 điểm %); số nhà xe thử định rời đi (ngưỡng ≥ 1/3) | Mình không hơn ≥ 5 điểm %: bỏ việc bị nuốt hoặc chuyển sang Mua, giữ phần riêng (lịch chạy, quy trình nhà xe); ≥ 1/3 nhà xe định rời: rà lại giá | Chủ dịch vụ |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn Luật Trí tuệ nhân tạo hoặc quy định dữ liệu cá nhân mới: số yêu cầu mới chưa có biện pháp kiểm soát (ngưỡng 0 trước hạn hiệu lực); 100% hội thoại vẫn có câu báo AI | Thêm biện pháp và bằng chứng; ghi hạn hiệu lực thành mốc cứng ở tầng Bây giờ; chưa kịp đáp ứng thì lùi một mức tới khi đủ | Người phụ trách tuân thủ; chủ dịch vụ ký |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Nhân viên trực bấm gửi nháp mà không đọc (thiên lệch tự động), lỗi nhận chuyến không có lọt tới khách, khách ra bến sai giờ và nhà xe bỏ dịch vụ | Điều kiện dừng | Dòng 8, tầng Bây giờ (1 lỗi nghiêm trọng tới khách ở Mức 1 → lùi Mức 0 trong ngày) và cổng Mức 2 ở dòng 5 tầng Tiếp theo (người duyệt bắt ≥ 18/20 ca cài sẵn lỗi) |
| 2 | Bộ đề chỉ có tin tự tạo nên AI đạt trên bộ đề nhưng trượt với tin thật (viết tắt, không dấu, tin nhắn thoại chuyển chữ), cổng được ký trên số không đại diện | Việc tầng Bây giờ | Dòng 1 và 6, tầng Bây giờ: việc 3 làm bộ đề 200 ca lấy từ tin thật đã che thông tin cá nhân, mỗi nhóm tình huống ≥ 25 ca, xong ngày 30 |
| 3 | Zalo hoặc nền tảng bán vé lớn ra trả lời đặt vé tự động miễn phí cho nhà xe, khách nhà xe không còn lý do trả 1.500 đ/tin | Rủi ro theo dõi | Dòng 'Đối thủ hoặc nền tảng lớn ra tính năng tương tự' ở lịch rà soát mục A, và điều kiện dừng dòng 8 tầng Sau này |
