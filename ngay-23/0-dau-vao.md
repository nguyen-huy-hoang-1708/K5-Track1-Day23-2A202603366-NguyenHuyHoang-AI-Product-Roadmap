# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có file CS9 cho sản phẩm này | Ước lượng nhanh chi phí mỗi tin (mô hình, hạ tầng, phút duyệt) và giá thu nhà xe, tự tin 0,5, ghi ở NV3 mục B. Thành việc 6 ở NV1: kiểm chứng giá 1.500 đ/hội thoại với 3 nhà xe thử, tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Đặc tả task Day 21: [1-task.md](https://github.com/nguyen-huy-hoang-1708/K5-Track1-Day21-2A202603366-NguyenHuyHoang/blob/main/ngay-21/1-task.md) (8 trường, lịch chạy, ràng buộc, 9 ca biên). Chưa có ghi chép phỏng vấn nhà xe | Nguồn cho danh sách việc NV1 (việc 1, 2, 7, 9) và cho các mức tự động NV3 (AI không tự giữ chỗ ở Mức 0–2) |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Day 21 chỉ có kết quả chạy offline, chưa có danh sách rủi ro, nhật ký từng lượt AI hay báo cáo chạy thử với khách thật | Việc 4 ở NV1, tầng Bây giờ: làm bộ bằng chứng (danh sách rủi ro có người chịu trách nhiệm, nhật ký 100% lượt AI, báo cáo chạy thử ngày 30) |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Bộ đề [2-dataset.csv](https://github.com/nguyen-huy-hoang-1708/K5-Track1-Day21-2A202603366-NguyenHuyHoang/blob/main/ngay-21/2-dataset.csv) 27 ca; báo cáo [4-analysis.md](https://github.com/nguyen-huy-hoang-1708/K5-Track1-Day21-2A202603366-NguyenHuyHoang/blob/main/ngay-21/4-analysis.md) và [5-decision.md](https://github.com/nguyen-huy-hoang-1708/K5-Track1-Day21-2A202603366-NguyenHuyHoang/blob/main/ngay-21/5-decision.md): v2 đạt 21/24 ca (88%), 0 lỗi nghiêm trọng, `missing` 96%; luật Ship ≥ 85% ca đạt và 0 critical | Cổng Mức 1 ở NV3 (mốc xuất phát 88% trên 24 ca); lỗi còn lại G3 (ghi địa danh không phục vụ vào `to`) thành điều kiện trước Mức 1. Bộ đề mới 27 ca, dưới 200: việc 3 ở NV1 mở rộng lên 200 ca, tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Bài Day 22 làm ngành Mobility, không phải sản phẩm này; chưa có phân loại rủi ro hay kế hoạch dữ liệu cá nhân | Việc 5 ở NV1, tầng Bây giờ: phân loại rủi ro, câu báo khách đang trò chuyện với AI từ Mức 0, đồng ý xử lý dữ liệu cá nhân; phải xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi chỉ số | Dùng lịch rà soát mẫu 30/60/90 và 4 dòng theo sự kiện ở `4-ra-soat.md`; chỉ số lấy từ mục B dưới đây |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số tin nhắn đặt vé của khách được trả lời đúng (đúng lịch chạy, hỏi đúng thông tin còn thiếu, không hứa giữ chỗ) trong vòng 2 phút, đếm theo tuần, trên mỗi nhà xe
- Chỉ số đầu vào 1: tỷ lệ ca đạt trên bộ đề chuẩn (đúng 8 trường, `missing` đúng, 0 lỗi nghiêm trọng); hiện 88% trên 24 ca (Day 21)
- Chỉ số đầu vào 2: tỷ lệ câu trả lời AI soạn được nhân viên gửi đi không phải sửa, đo hằng tuần trên tin thật của nhà xe thử
- Chỉ số đầu vào 3: thời gian phản hồi đầu tiên (trung vị, phút) từ lúc khách nhắn tới lúc khách nhận câu trả lời
