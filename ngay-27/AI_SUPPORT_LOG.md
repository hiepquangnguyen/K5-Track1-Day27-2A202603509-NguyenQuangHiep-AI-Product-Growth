# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2B và bảng bộ chỉ số (Trạm 1) | Tôi trả lời 3 câu hỏi và chốt B2B; AI phản biện phương án B2B2C | Giữ nguyên B2B và từ chối hướng B2B2C dù chia 20% cho đối tác phân phối, vì ChấmNhanh không tiếp xúc trực tiếp học viên qua app hay thương hiệu riêng. |
| Chọn 8 chỉ số và định nghĩa thẻ đèn (Trạm 2) | Tôi chọn 8 chỉ số từ Slide 37 và Day 24; AI soát định nghĩa lỏng và gợi ý chỉnh chỉ số | Từ chối giữ chỉ số chung "Một khách chiếm bao nhiêu % doanh thu" cho O3, đổi sang "Tỷ trọng trung tâm lớn (≥ 1.500 bài/tháng)" để bám đúng rủi ro NPV âm (-57,7 triệu) ở Day 24; đối chiếu lại Deck Day 27 (Slide 10, 39) để sửa predicts của L2 sang biên lãi gộp tháng và gián tiếp G2, đồng thời bổ sung báo cáo số giờ chấm tiết kiệm gửi chủ trung tâm ở L1. |
| Đặt ngưỡng và suy tính từ Day 24 (Trạm 3) | Tôi suy ngưỡng từ số Day 24; AI kiểm tra chéo số học và soi ngưỡng tròn | Tự tính lại bằng máy tính: sửa ngưỡng đỏ O2 từ 18% xuống 17,7% (vì 18% đội chi phí lên 2.099đ > 2.084đ) và G2 từ 7,1% xuống 7,0% để giữ LTV/CAC kịch bản xấu ≥ 3; không đặt ngưỡng đoán cho L3 mà để TỰ ĐO chưa có mốc. |
| Viết 5 luật xử lý và Guardrail (Trạm 4) | Tôi viết 5 luật và Guardrail cho đội 5 người; AI red-team tìm ca báo giả | Chỉnh cửa sổ và cỡ mẫu (2 tuần trên ≥ 5 trung tâm với L1, 2 tháng trên ≥ 15 trung tâm với O3 và G2) để tránh báo giả; từ chối chuyển Luật 5 sang G1 vì O3 đã chặn sớm nguyên nhân doanh thu. |
| Dựng cổng 90 ngày và tô màu tháng đầu (Trạm 5) | Tôi đặt 3 cổng 30/60/90 và số giả định tháng 1; AI soát màu và điều kiện chạy luật | Tự tính lại G1 = 4.792.000đ và L2 = 1.941đ, đối chiếu bản ngưỡng đã commit (9b6550e); xác nhận Ngày 30 không đặt doanh thu, bổ sung 1 cố vấn ngoài đối chiếu số liệu ở Kill Criteria theo Slide 50, và chạy `kiem_nop_bai.py` đạt 0 lỗi và 0 cảnh báo. |
