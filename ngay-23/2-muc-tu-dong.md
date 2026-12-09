# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin Zalo của khách, trích 8 trường, đối chiếu lịch chạy, soạn câu trả lời nháp | Nhân viên trực đọc, sửa và tự bấm gửi mọi câu trả lời; nhân viên nhà xe tự giữ chỗ | Không cần: điểm xuất phát | Dữ liệu: lịch chạy 3 nhà xe dạng bảng, bộ đề 27 ca Day 21. Hạ tầng: kết nối Zalo OA, hàng chờ nháp, nhật ký từng lượt AI. Tuân thủ: tin đầu tiên báo khách đang trò chuyện với AI (Luật Trí tuệ nhân tạo, Điều 11); nhật ký không lưu số điện thoại. Con người: 2 nhân viên trực mỗi ca được hướng dẫn đọc nháp | 100% | Nhân viên trực tin nhắn |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi trả lời cho tin hỏi lịch, tin ngoài phạm vi và câu hỏi lại thông tin còn thiếu; tin đặt vé đủ thông tin và đổi, hủy vẫn để nháp | Duyệt trước mọi tin đặt vé đủ thông tin, đổi, hủy và ca AI đánh dấu không chắc; duyệt sau mẫu 10% tin AI đã tự gửi | Tỷ lệ nhân viên phải sửa nháp < 15% trên ≥ 500 tin thật ở Mức 0 VÀ 0 lỗi nghiêm trọng (nhận chuyến không có, nói đã đặt) trên ≥ 1.000 tin, chứng minh lỗi thật < 0,3%. Mốc xuất phát: v2 Day 21 đạt 21/24 ca (88%), 0 lỗi nghiêm trọng, chưa đủ cỡ mẫu. Người xác nhận: trưởng nhóm sản phẩm, ghi ngày, phiên bản prompt và bộ đề đã dùng | Dữ liệu: bộ đề 200 ca (việc 3), lỗi G3 của Day 21 đã sửa. Hạ tầng: AI trả độ chắc cho mỗi tin, hàng chờ duyệt sau. Tuân thủ: danh sách rủi ro có người chịu trách nhiệm (việc 4). Con người: trưởng ca có nút tắt tự gửi, quay về Mức 0 trong 5 phút | 30% | Nhân viên trực duyệt trước; trưởng ca duyệt mẫu |
| Mức 2 · Tự động một phần | Tự gửi mọi câu trả lời, kể cả tin đặt vé đủ thông tin (nói nhân viên nhà xe sẽ xác nhận) và chuyển phiếu 5 trường sang nhà xe; tự chuyển người khi không chắc | Xử lý ca AI chuyển lên; kiểm tra ngẫu nhiên 5% tin đã gửi; nhân viên nhà xe vẫn tự giữ chỗ | Tỷ lệ ca đạt ≥ 97% trên ≥ 500 tin thật đã gán nhãn ở Mức 1 VÀ 0 lỗi nghiêm trọng trên ≥ 1.000 tin AI tự gửi (lỗi thật < 0,3%) VÀ khiếu nại < 1% trên ≥ 1.000 hội thoại VÀ người duyệt bắt được ≥ 18/20 ca cài sẵn lỗi. Người xác nhận: trưởng nhóm sản phẩm và người phụ trách tuân thủ | Dữ liệu: bộ đề 500 ca; lịch chạy tự cập nhật từ nhà xe. Hạ tầng: bảng giám sát theo giờ (tỷ lệ chuyển người, khiếu nại), nút lùi về Mức 1. Tuân thủ: phân loại rủi ro đã ký (Điều 9), đồng ý xử lý dữ liệu cá nhân. Con người: lịch trực ca chuyển lên, người có quyền dừng hệ thống | 10% | Nhân viên trực ca chuyển lên; trưởng ca kiểm ngẫu nhiên |
| Mức 3 · Tự động có giám sát | Làm trọn: tự giữ chỗ tạm 15 phút qua API sơ đồ ghế cho tin đủ 5 trường và báo khách mã giữ chỗ | Theo dõi bảng số liệu, xử lý ngoại lệ (hết chỗ, khiếu nại, đổi hủy), kiểm ngẫu nhiên 3% | 0 lỗi giữ sai chuyến, ngày hoặc số ghế trên ≥ 3.000 phiếu chạy song song ở Mức 2 (AI đề xuất, người giữ), chứng minh lỗi thật < 0,1% VÀ khiếu nại nhóm dùng không cao hơn nhóm không dùng trên ≥ 1.000 hội thoại mỗi nhóm. Người xác nhận: chủ nhà xe, trưởng nhóm sản phẩm, người phụ trách tuân thủ | Dữ liệu: API sơ đồ ghế thời gian thực. Hạ tầng: lưu vết mọi lần giữ chỗ, tự hủy giữ chỗ quá hạn. Tuân thủ: điều khoản giữ chỗ tự động gửi khách, đánh giá lại rủi ro. Con người: nhân viên nhà xe trực ngoại lệ; chủ nhà xe có quyền tắt | 3% | Nhân viên nhà xe trực ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 180
- Chi phí hạ tầng, công cụ khác mỗi việc: 70
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 40.000
- Doanh thu hoặc giá trị mỗi việc: 1.500
- Nguồn các số trên: chưa có file CS9 (NV0 dòng 1 là Chưa), nên cả 5 số là **ước lượng của nhóm, tự tin 0,5**, sẽ thay bằng số thật ở việc 6 (ngày 60). Một việc = một tin nhắn khách được AI xử lý. Mô hình 180 đ: prompt v2 Day 21 (có lịch chạy) cộng tin khách khoảng 1.500 token vào và 150 token ra; giả định giá 3 USD mỗi 1 triệu token vào, 15 USD mỗi 1 triệu token ra, 26.000 đ/USD, ra khoảng 176 đ, làm tròn 180 đ. Hạ tầng 70 đ: máy chủ, lưu nhật ký và phí kết nối Zalo OA chia cho khoảng 30.000 tin mỗi tháng của 3 nhà xe. Duyệt 2 phút: đọc tin, đối chiếu 8 trường với lịch, sửa câu trả lời. Giờ người duyệt 40.000 đ: lương nhân viên trực khoảng 7 triệu đ/tháng ÷ 176 giờ ≈ 40.000 đ. Doanh thu 1.500 đ: giá dự kiến thu nhà xe mỗi tin, rẻ hơn khoảng 2.000 đ nhà xe tự trả khi trực tay 3 phút ở 40.000 đ/giờ. Người duyệt là nhân viên trực của mình (dịch vụ trực tin nhắn thuê cho nhà xe), nên chi phí duyệt tính vào chi phí của mình

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.583 | -6% |
| Mức 1 | 30% | 650 | 57% |
| Mức 2 | 10% | 383 | 74% |
| Mức 3 | 3% | 290 | 81% |

- Kết luận từ bảng C: nhóm cần biên ≥ 60%, và chỉ đạt **từ Mức 2** (74%). Mức 0 lỗ 6% mỗi tin vì 2 phút duyệt (1.333 đ) gần bằng cả doanh thu, nên Mức 0 phải ngắn (tối đa 6 tuần, từ ngày 14 tới muộn nhất ngày 60, đủ gom ≥ 1.000 tin cho cổng Mức 1) và chỉ chạy với 3 nhà xe thử. Mức 1 đạt 57%, gần ngưỡng nhưng chưa đủ: chấp nhận trong lúc gom bằng chứng cho cổng Mức 2, không mở thêm nhà xe ở Mức 1. Đích là Mức 2; Mức 3 (81%) chỉ thêm 7 điểm biên mà rủi ro giữ sai chỗ cao hơn, nên chỉ làm khi lý do là giữ khách chứ không phải chi phí. Mọi số là ước lượng tự tin 0,5: nếu phút duyệt thật là 3 phút thay vì 2, Mức 1 rơi xuống 43% và Mức 2 còn 70%, vẫn trên 60%
