# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

## Khối 1 · Kinh tế đơn vị ChấmNhanh (nguồn Day 24)

Số liệu suy ngưỡng dưới đây lấy từ bài Day 24 ([K5-Track1-Day24-2A202603509-NguyenQuangHiep-AI-Product-Economics](https://github.com/hiepquangnguyen/K5-Track1-Day24-2A202603509-NguyenQuangHiep-AI-Product-Economics), file `ngay-24/CS9_Workshop.xlsx` và `ngay-24/slide-trinh-bay.md`):

- **Giá gói kết hợp:** phí cố định `3.900.000 đ/tháng` (gồm 600 bài) + phí vượt `5.500 đ/bài`; chia đối tác phân phối `20%` doanh thu.
- **Cơ cấu khách cơ sở:** `75%` trung tâm nhỏ (`500 bài/tháng`, doanh thu trước chia `3.900.000 đ`, sau chia `3.120.000 đ`) và `25%` trung tâm lớn (`2.500 bài/tháng`, doanh thu trước chia `14.350.000 đ`, sau chia `11.480.000 đ`). Bình quân `1.000 bài/trung tâm/tháng`, doanh thu trước chia `6.512.500 đ`, **doanh thu ròng sau chia `5.210.000 đ/trung tâm/tháng`**.
- **Chi phí biến đổi mỗi bài (cơ sở):** `1.619 đ/bài` (`769 đ` gọi AI Claude Sonnet 5.5 + `600 đ` giáo viên kiểm tra 10% bài × 3 phút × 120.000 đ/giờ + `250 đ` hạ tầng/đánh giá/khác). Biên lợi nhuận gộp ròng cơ sở `68,9%` (mục tiêu Day 24: `≥ 60%`; hòa vốn NPV = 0: `44,7%`).
- **CAC, rời bỏ, định phí và tiền mặt:** CAC cơ sở `7.000.000 đ` (kịch bản xấu `10.500.000 đ`); rời bỏ cơ sở `4,5%/tháng` (kịch bản xấu `7,2%/tháng`, lãi gộp `2.224.722 đ/tháng`, LTV/CAC `2,9` và hết tiền tháng 17); định phí `160 triệu/tháng`; vốn xây dựng ban đầu `600 triệu`; tiền mặt sẵn có `3 tỷ đồng`.
- **Kế hoạch thử nghiệm nhỏ & điều kiện mở rộng (Day 24 Slide 1 & 3):** chạy thử 3 tháng (90 ngày) với 15–20 trung tâm (≥ 25% trung tâm lớn); điều kiện mở rộng: doanh thu ròng bình quân `≥ 4.500.000 đ/trung tâm`, rời bỏ `≤ 5,0%/tháng`; ngưỡng hòa vốn NPV = 0 doanh thu ròng là `3.950.400 đ/trung tâm`.

## Bảng ngưỡng

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Thời gian tới giá trị đầu tiên (TTFV) | ≤ 15 ngày | 16–30 ngày | > 30 ngày | TỰ TÍNH: xem phép tính L1 | Pilot chỉ kéo dài 90 ngày nên nếu quá 30 ngày trung tâm mới nghiệm thu lứa bài đầu thì không còn đủ 2 chu kỳ tháng (60 ngày) để kiểm chứng hiệu quả trước lúc chốt ký. |
| L2 | Chi phí AI mỗi bài chấm | ≤ 1.760 đ/bài | 1.761–2.084 đ/bài | > 2.084 đ/bài | TỰ TÍNH: xem phép tính L2 | Dưới 1.760 đ giữ biên gộp ròng ≥ 60% ngay trên từng bài vượt hạn mức (4.400 đ ròng), còn vượt 2.084 đ kéo biên gộp tổng tụt dưới mục tiêu 60% của Day 24. |
| L3 | Tỷ lệ giáo viên được cấp tài khoản dùng thật | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Chưa có chuẩn ngành công bố cho tần suất chấm bài viết AI và chưa có dữ liệu lịch sử trước pilot nên đo 2 chu kỳ tuần để lấy mốc thực tế. |
| O1 | Tỷ lệ trung tâm chạy thử chuyển sang ký chính thức | > 50% | 35%–50% | < 35% | NGÀNH: ICONIQ 2026 (chạy thử → ký thật ~50%, Slide 37 Deck Day 27) · kiểm tra 14/12/2026 | Chuẩn ngành B2B AI ICONIQ 2026 ghi nhận trung vị chạy thử sang ký thật khoảng 50% (tăng từ 36% năm 2025), nên dưới 35% là thấp hơn đáy 2025 và làm CAC 7 triệu khó bù đắp. |
| O2 | Tỷ lệ bài phải giáo viên chấm lại | ≤ 12,0% | 12,1%–17,7% | > 17,7% | TỰ TÍNH: xem phép tính O2 | Với công kiểm tra 6.000 đ/bài, vượt 12,0% làm chi phí mỗi bài vượt trần Xanh 1.760 đ và vượt 17,7% đẩy chi phí vượt 2.084 đ khiến biên gộp tổng tụt dưới 60%. |
| O3 | Tỷ trọng trung tâm lớn trong tập khách trả phí | ≥ 25,0% | 16,5%–24,9% | < 16,5% | TỰ TÍNH: xem phép tính O3 | Đạt ≥ 25,0% trung tâm lớn mới giữ doanh thu ròng cơ sở 5,21 triệu/trung tâm, còn dưới 16,5% làm doanh thu ròng tụt dưới ngưỡng mở rộng 4,5 triệu và trượt về điểm hòa vốn NPV = 0 (9,9%). |
| G1 | Doanh thu ròng bình quân mỗi trung tâm mỗi tháng | ≥ 4.500.000 đ | 3.950.400–4.499.999 đ | < 3.950.400 đ | TỰ TÍNH: xem phép tính G1 | Mốc 4.500.000 đ là điều kiện mở rộng sau 3 tháng từ Day 24, còn dưới 3.950.400 đ là vượt điểm hòa vốn NPV = 0 ở bảng độ nhạy khiến dự án chuyển lỗ. |
| G2 | Tỷ lệ rời bỏ trung tâm hằng tháng | ≤ 5,0%/tháng | 5,1%–7,0%/tháng | > 7,0%/tháng | TỰ TÍNH: xem phép tính G2 | Giữ ≤ 5,0%/tháng đạt điều kiện mở rộng Day 24, còn vượt 7,0%/tháng khiến LTV ÷ CAC trong kịch bản xấu tụt dưới 3 lần và dự án hết tiền vào tháng 17. |

## Phép tính TỰ TÍNH

### L1

- Thời gian thử nghiệm nhỏ (Day 24 Slide 1) = 3 × 30 = 90 ngày
- Thời gian tối thiểu cần để trung tâm chạy ổn định 2 chu kỳ tháng trước khi chốt hợp đồng = 2 × 30 = 60 ngày
- Ngưỡng Đỏ (quá hạn không kịp kiểm chứng 2 chu kỳ): 90 − 60 = 30 ngày → Đỏ khi > 30 ngày
- Ngưỡng Xanh (hoàn tất nghiệm thu trong nửa tháng đầu để còn 2,5 chu kỳ chạy thật): 30 ÷ 2 = 15 ngày → Xanh khi ≤ 15 ngày

### L2

- Doanh thu ròng mỗi bài vượt hạn mức sau chia 20% đối tác = 5.500 × (1 − 0,20) = 4.400 đ/bài
- Trần chi phí Xanh để ngay cả bài vượt hạn mức vẫn giữ biên gộp ròng ≥ 60% (mục tiêu Day 24 Sheet 7) = 4.400 × (1 − 0,60) = 1.760 đ/bài
- Sản lượng bài bình quân mỗi trung tâm (cơ sở Day 24) = 0,75 × 500 + 0,25 × 2.500 = 375 + 625 = 1.000 bài/tháng
- Doanh thu ròng bình quân mỗi bài = 5.210.000 ÷ 1.000 = 5.210 đ/bài
- Trần chi phí Đỏ để giữ biên gộp tổng bình quân ≥ 60% = 5.210 × (1 − 0,60) = 2.084 đ/bài (cơ sở hiện tại là 1.619 đ/bài, nằm trong vùng Xanh)

### O2

- Chi phí biến đổi cố định theo bài ngoài khâu chấm lại (Day 24 Sheet 1) = 769 + 80 + 150 + 20 = 1.019 đ/bài
- Công giáo viên kiểm tra cho 1 bài chấm lại (3 phút ở mức 120.000 đ/giờ) = (3 ÷ 60) × 120.000 = 6.000 đ/bài
- Tỷ lệ chấm lại tối đa để giữ L2 trong vùng Xanh (≤ 1.760 đ/bài) = (1.760 − 1.019) ÷ 6.000 = 741 ÷ 6.000 ≈ 12,35% → làm tròn an toàn xuống 12,0%
- Tỷ lệ chấm lại tối đa để giữ L2 không chạm vùng Đỏ (≤ 2.084 đ/bài) = (2.084 − 1.019) ÷ 6.000 = 1.065 ÷ 6.000 = 17,75% → làm tròn an toàn xuống 17,7% (tại 17,7%, tổng chi phí = 1.019 + 0,177 × 6.000 = 2.081 đ ≤ 2.084 đ)

### O3

- Doanh thu ròng tháng của 1 trung tâm nhỏ (500 bài, sau chia 20% đối tác) = 3.900.000 × 0,80 = 3.120.000 đ
- Doanh thu ròng tháng của 1 trung tâm lớn (2.500 bài, sau chia 20% đối tác) = (3.900.000 + 1.900 × 5.500) × 0,80 = 14.350.000 × 0,80 = 11.480.000 đ
- Chênh lệch doanh thu ròng mỗi trung tâm lớn so với nhỏ = 11.480.000 − 3.120.000 = 8.360.000 đ
- Tỷ trọng trung tâm lớn đạt mức cơ sở Day 24 (5.210.000 đ) = (5.210.000 − 3.120.000) ÷ 8.360.000 = 2.090.000 ÷ 8.360.000 = 25,0% → Xanh ≥ 25,0%
- Tỷ trọng trung tâm lớn đạt điều kiện mở rộng (4.500.000 đ) = (4.500.000 − 3.120.000) ÷ 8.360.000 = 1.380.000 ÷ 8.360.000 ≈ 16,51% → Đỏ < 16,5% (mức hòa vốn NPV = 0 tại 3.950.400 đ ứng với 830.400 ÷ 8.360.000 ≈ 9,93%)

### G1

- Doanh thu trước chia bình quân cơ sở (Day 24 Sheet 2) = 0,75 × 3.900.000 + 0,25 × 14.350.000 = 6.512.500 đ/trung tâm/tháng
- Doanh thu ròng bình quân cơ sở sau chia 20% đối tác = 6.512.500 × (1 − 0,20) = 5.210.000 đ/trung tâm/tháng
- Ngưỡng Đỏ theo bảng độ nhạy hòa vốn NPV = 0 (Day 24 Sheet 5 dòng 72): 3.950.400 đ/trung tâm/tháng (giảm từ cơ sở = (5.210.000 − 3.950.400) ÷ 5.210.000 ≈ 24,2%)
- Ngưỡng Xanh theo điều kiện mở rộng sau pilot 3 tháng (Day 24 Slide 1): 4.500.000 đ/trung tâm/tháng (biên an toàn trên điểm hòa vốn = 4.500.000 − 3.950.400 = 549.600 đ/trung tâm)

### G2

- Kịch bản xấu Day 24 (Sheet 4 cột D): lợi nhuận gộp ròng mỗi khách/tháng = 2.224.722 đ (đã trừ 20% chia đối tác và chi phí AI), CAC = 10.500.000 đ
- Để giữ LTV ÷ CAC ≥ 3 ngay trong kịch bản xấu: LTV tối thiểu = 3 × 10.500.000 = 31.500.000 đ
- Tỷ lệ rời bỏ tối đa mỗi tháng để giữ LTV ÷ CAC ≥ 3 = 2.224.722 ÷ 31.500.000 ≈ 7,06% → lấy ngưỡng Đỏ > 7,0%/tháng (tại 7,0%, LTV = 2.224.722 ÷ 0,07 ≈ 31.781.743 đ và LTV ÷ CAC ≈ 3,03; ở 7,2% của Day 24 thì LTV ÷ CAC tụt còn 2,9 và hết tiền tháng 17)
- Ngưỡng Xanh theo điều kiện mở rộng sau 3 tháng (Day 24 Slide 1): ≤ 5,0%/tháng (ở cơ sở lãi gộp 3.590.602 đ, LTV tại 5,0% = 3.590.602 ÷ 0,05 = 71.812.040 đ, LTV ÷ CAC = 71.812.040 ÷ 7.000.000 ≈ 10,3 lần)
