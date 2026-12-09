# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Công cụ | Claude Code (Claude Opus 5.5) trong ứng dụng Claude desktop, ngày 09/12/2026, đọc repo lab và repo Day 21 trên máy | Giao việc: đọc đề và hoàn thành bài lab | Mọi số liệu do script `tinh_diem.py` tính; `kiem_nop_bai.py` in `Sẵn sàng nộp` |
| Đầu vào và số thật (NV0) | Đọc `1-task.md`, `4-analysis.md`, `5-decision.md` của Day 21, lấy số thật: v2 đạt 21/24 ca (88%), 0 lỗi nghiêm trọng, `missing` 96%, bộ đề 27 ca | Kiểm repo Day 21 Public, link mở được | Đối chiếu từng số với file gốc Day 21: khớp. Không có CS9 nên ghi dòng 1 là Chưa thay vì bịa số |
| Danh sách việc, giả thuyết (NV1) | Soạn 9 việc theo mẫu 'Ta tin rằng … sẽ …', gồm 3 việc chìm cho 3 đầu vào Chưa (bộ bằng chứng, phân loại rủi ro, CS9) và việc mở rộng bộ đề | Đọc lại từng việc, kiểm mỗi chỉ số có ngưỡng bằng số và ngày | Sửa việc 2 sau khi viết NV3: ban đầu trùng phạm vi với Mức 1 của việc 1, đổi thành Mức 2 để khớp bảng ba tầng |
| Phản biện rủi ro bị nuốt (NV1) | Trả lời câu hỏi 'việc nào bị mô hình miễn phí làm thay trong 12 tháng': tóm tắt hội thoại (việc 8) và chatbot trả lời chung (việc 9) bị nuốt cao; trích thông tin (việc 1) bị nuốt một phần, phần đối chiếu lịch chạy riêng thì khó | Dùng làm một nguồn để chấm cột Rủi ro bị nuốt | Giữ: chấm 0,8 và 0,9, chọn Mua và Không làm; việc 1 chấm 0,4 thay vì thấp hơn vì phần trích thông tin là việc chung |
| Chấm điểm ưu tiên (NV2) | Đề xuất 7 yếu tố cho từng việc, chạy script điền Điểm, Hạng | Kiểm Tự tin 1 chỉ ở việc 3 (có số đo Day 21); Sẵn sàng đánh giá ≤ 0,3 ở việc có đầu vào Chưa | Lý do việc 5 ban đầu ghi 'hạng 5', script ra hạng 4: sửa lại. Kiểm tay điểm việc 3: 7,5 × 0,775 × 0,95 = 5,52, khớp script |
| Mức tự động, chi phí (NV3) | Thiết kế 4 mức, cổng 4 phần, ước lượng 5 số mục B (giá token giả định, lương nhân viên trực) | Ghi rõ mục B là ước lượng, tự tin 0,5, sẽ thay bằng số thật ở việc 6 | Kiểm cỡ mẫu theo quy tắc ba: 1.000 ca → lỗi < 0,3%, 3.000 ca → < 0,1%. Bỏ ngưỡng 'tỷ lệ đúng ≥ 90% trên 200 ca' khỏi cổng Mức 1 vì 200 ca không đủ cho cổng tỷ lệ; tính lại kịch bản 3 phút duyệt (ban đầu ghi sai 37%, đúng là 43%) |
| Lộ trình, rà soát, slide (NV4–5) | Soạn bảng ba tầng, 7 dòng rà soát, 3 lý do khám nghiệm trước, 5 ô slide, dựng slide HTML và in PDF bằng Chrome | Đối chiếu mọi số trên slide với bảng ba tầng (60 triệu, 57%, 74%, 15%, 2/3, các ngày) | Tầng Sau này không ghi ngày (script không cảnh báo); đếm chữ 5 ô, ô dài nhất 60 chữ |


