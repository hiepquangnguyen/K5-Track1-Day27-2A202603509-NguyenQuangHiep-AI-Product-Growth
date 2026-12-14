# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Đã commit `3-thresholds.md` (commit `9b6550e`) trước khi tô màu. Do làm Bài D (ChấmNhanh), cột Hiện bên dưới là số giả định cho tháng đầu (10 trung tâm trả phí gồm 2 trung tâm lớn 2.500 bài và 8 trung tâm nhỏ 500 bài = 9.000 bài thật; thêm 6 trung tâm mới vào triển khai chạy thử), tô màu theo đúng ngưỡng đã commit.

- Sản phẩm: ChấmNhanh (Trợ lý AI chấm bài viết tiếng Anh cho trung tâm ngoại ngữ)
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Thời gian tới giá trị đầu tiên (TTFV) · hiện 34 ngày (Giả định tháng 1) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian tới giá trị đầu tiên (TTFV) | Giả định: 34 ngày (tuần 3: 32, tuần 4: 34; 6 trung tâm mới) | Xanh ≤ 15 ngày · Vàng 16-30 ngày · Đỏ > 30 ngày | TỰ TÍNH | O1 · 4-8 tuần | ĐỎ |
| BÁO SỚM | L2 | Chi phí AI mỗi bài chấm | Giả định: 1.941 đ/bài (791 gọi AI + 900 kiểm tra + 250 hạ tầng) | Xanh ≤ 1.760 đ/bài · Vàng 1.761-2.084 đ/bài · Đỏ > 2.084 đ/bài | TỰ TÍNH | Biên lãi gộp và G2 · 2-4 tuần | VÀNG |
| BÁO SỚM | L3 | Tỷ lệ giáo viên được cấp tài khoản dùng thật | Chưa có số (đo 15/12-29/12/2026) | chưa có mốc | TỰ ĐO | G2 · 4-8 tuần | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ trung tâm chạy thử chuyển sang ký chính thức | Chưa có số (6 trung tâm pilot chưa hết 90 ngày) | Xanh > 50% · Vàng 35%-50% · Đỏ < 35% | NGÀNH | G1 · 4-12 tuần | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ bài phải giáo viên chấm lại | Giả định: 15,0% (1.350 / 9.000 bài thật) | Xanh ≤ 12,0% · Vàng 12,1%-17,7% · Đỏ > 17,7% | TỰ TÍNH | L2 · 1-2 tuần | VÀNG |
| VẬN HÀNH | O3 | Tỷ trọng trung tâm lớn trong tập khách trả phí | Giả định: 20,0% (2 / 10 trung tâm trả phí) | Xanh ≥ 25,0% · Vàng 16,5%-24,9% · Đỏ < 16,5% | TỰ TÍNH | G1 · 4-8 tuần | VÀNG |
| KẾT QUẢ | G1 | Doanh thu ròng bình quân mỗi trung tâm mỗi tháng | Giả định: 4.792.000 đ ((2×11,48tr + 8×3,12tr) / 10) | Xanh ≥ 4.500.000 đ · Vàng 3.950.400-4.499.999 đ · Đỏ < 3.950.400 đ | TỰ TÍNH | - | XANH |
| KẾT QUẢ | G2 | Tỷ lệ rời bỏ trung tâm hằng tháng | Giả định: 10,0% (1 / 10 trung tâm không gia hạn) | Xanh ≤ 5,0%/tháng · Vàng 5,1%-7,0%/tháng · Đỏ > 7,0%/tháng | TỰ TÍNH | - | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 30 ngày TRONG 2 tuần liên tiếp VÀ ≥ 5 trung tâm mới trong 45 ngày gần nhất THÌ tạm dừng nhận thêm trung tâm chạy thử mới từ đối tác, rà điểm nghẽn nhập liệu, thang điểm của 100% trung tâm quá hạn và chuẩn hóa mẫu nhập bài trong 5 ngày; KHÔNG THÌ không giảm giá gói 3,9 triệu và không tự gia hạn chạy thử miễn phí.
2. NẾU L2 > 2.084 đ/bài TRONG 2 tuần liên tiếp VÀ ≥ 2.000 bài chấm thật THÌ chuyển chấm bài 24 giờ sang Batch API giảm 50% tiền gọi mô hình, giới hạn prompt ≤ 3.000 token và sửa nhóm lỗi chấm lại nhiều nhất ngay sáng thứ Hai; KHÔNG THÌ không bỏ khâu giáo viên kiểm tra 10% bài sát ngưỡng hay hạ sang mô hình chưa kiểm thử.
3. ⏹ NẾU O1 < 35% TRONG 2 tháng liên tiếp VÀ ≥ 10 trung tâm kết thúc chạy thử THÌ dừng đẩy thêm khách chạy thử qua đối tác, gọi hỏi 100% chủ trung tâm không ký để sửa tiêu chí lọc khách và kịch bản chạy thử; KHÔNG THÌ không giảm giá gói 3,9 triệu, không chuyển gói không giới hạn và không tăng chia đối tác quá 20%.
4. ⏹ NẾU O3 < 16,5% TRONG 2 tháng liên tiếp VÀ ≥ 15 trung tâm đang trả phí THÌ đóng băng nhận mới trung tâm nhỏ (< 600 bài/tháng), dồn lịch demo sang 30 trung tâm lớn (≥ 1.500 bài/tháng); KHÔNG THÌ không giảm giá gói cố định kéo trung tâm nhỏ và không chia đối tác quá 20%.
5. NẾU G2 > 7,0%/tháng TRONG 2 tháng liên tiếp VÀ ≥ 15 trung tâm trả phí đầu tháng THÌ gọi phỏng vấn 100% trung tâm vừa rời bỏ và 5 trung tâm giảm bài mạnh nhất để giao 1 bản sửa ưu tiên ở sprint sau; KHÔNG THÌ không giảm giá gia hạn đại trà và không tăng tiền tiếp thị lấy khách mới bù lượng khách rơi.

- GUARDRAIL: Khi giảm chi phí AI mỗi bài (L2) hoặc rút ngắn thời gian tới giá trị đầu tiên (L1), tỷ lệ bài phải giáo viên chấm lại (O2) không được vượt 12,0% trong 2 tuần liên tiếp (trên ≥ 1.000 bài thật); nếu vượt, phải quay lại cấu hình chấm trước đó.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 (⏹), vì ở số giả định tháng 1, L1 đạt 34 ngày (> 30 ngày) trong 2 tuần liên tiếp (tuần 3: 32 ngày, tuần 4: 34 ngày) trên 6 trung tâm mới (≥ 5 trung tâm); còn G2 tuy 10,0% (> 7,0%) nhưng mới 1 tháng trên 10 trung tâm nên Luật 5 chưa đủ điều kiện chạy.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Thời gian tới giá trị đầu tiên (TTFV) | ≤ 20 ngày | File log CRM và biên bản xác nhận nghiệm thu lứa bài đầu (≥ 50 bài) của tối thiểu 10 trung tâm chạy thử | FIX: tạm dừng nhận khách mới qua đối tác, chuẩn hóa mẫu nhập thang điểm và đào tạo lại giáo viên trong 14 ngày |
| Ngày 60 | L2 · Chi phí AI mỗi bài chấm | ≤ 1.760 đ/bài | Hóa đơn API nhà cung cấp mô hình và bảng chấm công giáo viên kiểm tra tháng 2 (trên ≥ 10.000 bài thật) | FIX: chuyển toàn bộ chấm bài 24 giờ sang Batch API giảm 50% tiền gọi mô hình và giới hạn prompt ≤ 3.000 token |
| Ngày 90 | O1 · Tỷ lệ trung tâm chạy thử chuyển sang ký chính thức | ≥ 50% | Hợp đồng trả phí đã ký và sao kê thanh toán kỳ đầu của lô 15-20 trung tâm kết thúc kỳ chạy thử | PIVOT nếu đạt 35%-49% (dừng kênh đối tác, chuyển sang bán trực tiếp nhóm trung tâm lớn ≥ 1.500 bài/tháng); KILL nếu < 35% |

- KILL CRITERIA: Đến ngày 14/03/2027 (hết 90 ngày chạy thử), tại buổi họp cổng có 1 cố vấn ngoài đối chiếu số liệu, nếu tỷ lệ trung tâm chạy thử chuyển sang ký chính thức (O1) dưới 35% trên tối thiểu 15 trung tâm hoặc doanh thu ròng bình quân (G1) dưới 3.950.400 đ/trung tâm/tháng, thì dừng dự án ChấmNhanh để giữ phần lớn trong 3 tỷ đồng tiền mặt sẵn có.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · Tỷ lệ giáo viên được cấp tài khoản dùng thật | Gắn event log đếm tài khoản giáo viên gửi/duyệt ≥ 5 bài thật/tuần và đo đủ 2 tuần liên tiếp để lấy mốc chuẩn | 29/12/2026 |
| O1 · Tỷ lệ trung tâm chạy thử chuyển sang ký chính thức | Chờ lô 15-20 trung tâm đầu tiên hết kỳ chạy thử 90 ngày và đối chiếu danh sách hợp đồng đã thanh toán kỳ đầu | 14/03/2027 |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng (bộ B2B Trạm 1) | Thống nhất trường ghi lý do rớt theo từng bước duyệt trên bảng CRM dùng chung với đối tác phân phối | 31/01/2027 |
