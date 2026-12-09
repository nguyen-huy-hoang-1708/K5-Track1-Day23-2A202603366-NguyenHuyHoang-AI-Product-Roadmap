# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đề nghị duyệt chạy thử trợ lý đặt vé AI với 3 nhà xe từ 28/12/2026, mục tiêu nhân viên sửa dưới 15% bản nháp trên 500 tin thật và ≥ 2/3 nhà xe chịu trả 1.500 đ/tin; ngày 12/02/2027 quyết định lên Mức 1 hay dừng. |
| 2. Ba việc chính | Bây giờ (giao 14/03/2027): AI soạn nháp, nhân viên duyệt, qua cổng thì lên Mức 1; bộ đề 200 ca; báo khách đang trò chuyện với AI. · Tiếp theo (quyết định 12/06/2027): AI tự gửi mọi câu trả lời, Mức 2, biên 74%. · Sau này (khi nhà xe có API sơ đồ ghế): AI tự giữ chỗ tạm. |
| 3. Cần gì | Người: 2 nhân viên trực mỗi ca, 1 kỹ sư, 1 người phụ trách tuân thủ. Tiền: tối đa 60 triệu đ cho 3 tháng. Dữ liệu: lịch chạy và tin thật đã che số điện thoại của 3 nhà xe. Chuyên gia: khoảng 20 giờ của trưởng ca để chấm 200 ca (ước lượng). |
| 4. Rủi ro lớn nhất | Nhân viên bấm gửi nháp mà không đọc, để lỗi nhận chuyến không có lọt tới khách. Kiểm sớm: nhật ký 100% lượt AI từ ngày đầu; 1 lỗi tới khách ở Mức 1 là lùi Mức 0 trong ngày; trước Mức 2 người duyệt phải bắt ≥ 18/20 ca cài sẵn lỗi. |
| 5. Khi nào xem lại | Ngày 30 (13/01/2027): tỷ lệ sửa nháp, bộ đề 200 ca. Ngày 60 (12/02/2027): cổng Mức 1 và giá. Ngày 90 (14/03/2027): đi tiếp, sửa, đổi hướng hay dừng. Khi có mô hình mới: chạy lại bộ đề và tính lại chi phí mỗi tin trước khi đổi. |

## B · Slide

- Link hoặc file slide: [ngay-23/slide-lanh-dao.pdf](slide-lanh-dao.pdf) (trang 1: năm ô; trang 2: bảng lộ trình ba tầng). Bản nguồn HTML: [slide-lanh-dao.html](slide-lanh-dao.html)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Mức 0 chạy với 3 nhà xe ngày 28/12/2026; bộ đề 200 ca ngày 13/01/2027; Mức 1 chạy muộn nhất 14/03/2027 nếu qua cổng (sửa < 15% trên 500 tin, 0 lỗi nghiêm trọng trên 1.000 tin). Tầng Tiếp theo em chưa hứa ngày giao: ngày 12/06/2027 em xin quyết định có lên Mức 2 không. AI tự giữ chỗ chỉ làm khi nhà xe có API sơ đồ ghế và Mức 2 giữ biên ≥ 60%, chưa có ngày. |
| Nếu sai thì sao? | Ngày 60 nếu nhân viên còn phải sửa ≥ 25% bản nháp, hoặc dưới 2/3 nhà xe chịu giá 1.500 đ/tin, em dừng mở rộng, giữ Mức 0 và đổi prompt hoặc gói giá; có dấu hiệu trượt thì em báo trước ở buổi rà soát ngày 30. Một lỗi nhận chuyến không có tới khách ở Mức 1 là lùi về Mức 0 ngay trong ngày. Mức lỗ tối đa cả 3 tháng là 60 triệu đ. |
