# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (Thời gian tới giá trị đầu tiên TTFV) > 30 ngày
- TRONG: 2 tuần liên tiếp
- VÀ: Có ít nhất 5 trung tâm mới vào triển khai trong 45 ngày gần nhất
- THÌ: Tạm dừng nhận thêm trung tâm chạy thử mới từ đối tác; đội triển khai và kỹ thuật rà điểm nghẽn nhập liệu, thang điểm của 100% trung tâm quá hạn và chuẩn hóa mẫu nhập bài trong 5 ngày làm việc
- KHÔNG THÌ: Không giảm giá gói 3,9 triệu và không tự gia hạn thời gian chạy thử miễn phí cho trung tâm đang kẹt triển khai

## Luật 2 · L2
- NẾU: L2 (Chi phí AI mỗi bài chấm) > 2.084 đ/bài
- TRONG: 2 tuần liên tiếp
- VÀ: Tổng sản lượng đạt ít nhất 2.000 bài chấm thật trong 2 tuần đó
- THÌ: Chuyển toàn bộ chấm bài (trung tâm nhận kết quả trong 24 giờ) sang gửi theo lô Batch API để giảm 50% tiền gọi mô hình, giới hạn prompt đầu vào ≤ 3.000 token và sửa nhóm lỗi chấm lại nhiều nhất ngay sáng thứ Hai
- KHÔNG THÌ: Không bỏ khâu giáo viên kiểm tra 10% bài sát ngưỡng hay hạ sang mô hình rẻ hơn chưa kiểm thử để ép chi phí xuống

## Luật 3 · O1 ⏹
- NẾU: O1 (Tỷ lệ trung tâm chạy thử chuyển sang ký chính thức) < 35%
- TRONG: 2 tháng liên tiếp
- VÀ: Có ít nhất 10 trung tâm đã kết thúc kỳ chạy thử trong 2 tháng đó
- THÌ: Dừng chiến dịch đẩy thêm khách chạy thử qua đối tác; gọi hỏi trực tiếp 100% chủ trung tâm không ký để sửa lại tiêu chí lọc khách và kịch bản chạy thử trước khi mở lại
- KHÔNG THÌ: Không giảm giá gói 3,9 triệu, không chuyển sang gói không giới hạn bài và không tăng chia đối tác quá 20% để ép chốt hợp đồng

## Luật 4 · O3 ⏹
- NẾU: O3 (Tỷ trọng trung tâm lớn ≥ 1.500 bài/tháng) < 16,5%
- TRONG: 2 tháng liên tiếp
- VÀ: Có ít nhất 15 trung tâm đang trả phí
- THÌ: Đóng băng nhận mới trung tâm nhỏ (< 600 bài/tháng) qua kênh đối tác; chuyển toàn bộ lịch demo sang danh sách 30 trung tâm lớn (≥ 1.500 bài/tháng) và rà tính năng quản lý lớp cho nhóm này
- KHÔNG THÌ: Không giảm giá gói cố định để kéo thêm trung tâm nhỏ lấy số lượng và không chia đối tác quá 20%

## Luật 5 · G2
- NẾU: G2 (Tỷ lệ rời bỏ trung tâm hằng tháng) > 7,0%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: Có ít nhất 15 trung tâm đang trả phí tại đầu mỗi tháng
- THÌ: Gọi phỏng vấn trực tiếp 100% trung tâm vừa rời bỏ và 5 trung tâm giảm bài mạnh nhất trong tuần tới; tách rõ lỗi chất lượng chấm hay vướng quy trình giáo viên để giao 1 bản sửa ưu tiên ở sprint sau
- KHÔNG THÌ: Không giảm giá gia hạn đại trà và không tăng tiền tiếp thị chung với đối tác để lấy khách mới bù lượng khách rơi

## Guardrail

- Khi giảm chi phí AI mỗi bài (L2) hoặc rút ngắn thời gian tới giá trị đầu tiên (L1), tỷ lệ bài phải giáo viên chấm lại (O2) không được vượt 12,0% trong 2 tuần liên tiếp (trên ≥ 1.000 bài thật); nếu vượt, phải quay lại cấu hình chấm trước đó.
