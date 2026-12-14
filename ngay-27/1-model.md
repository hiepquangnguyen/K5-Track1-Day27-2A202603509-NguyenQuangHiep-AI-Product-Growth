# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Trung tâm ngoại ngữ trả phí theo tháng (3.900.000 đ/tháng cho 600 bài đầu + 5.500 đ/bài vượt) từ ngân sách chấm bài của giáo viên; công ty phân phối giải pháp giáo dục là đối tác bán hàng nhận 20% doanh thu.
- Ai dùng: Giáo viên và bộ phận học vụ của trung tâm trực tiếp dùng hệ thống hằng tuần để nạp bài viết, xem nhận xét AI và chấm lại các bài sát ngưỡng hoặc có khiếu nại.
- Chạm người dùng cuối: Có bên trung gian là một công ty phân phối ở khâu bán hàng, nhưng ChấmNhanh trực tiếp đào tạo giáo viên và triển khai tại trung tâm; học viên cuối không có tài khoản hay app riêng của ChấmNhanh mà chỉ nhận bài nhận xét qua giáo viên.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến trực tiếp từ ngân sách của trung tâm ngoại ngữ (đối tác phân phối chỉ nhận 20% hoa hồng), người dùng trực tiếp hằng tuần là giáo viên và học vụ của trung tâm, còn ChấmNhanh không tiếp xúc trực tiếp với học viên cuối qua ứng dụng hay thương hiệu riêng.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép đủ 6 chỉ số trong slide "Bộ chỉ số B2B" (slide 37) của deck Day 27.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được ★ | Chưa đo được, làm được trong 2 tuần | Chưa có số vì sắp bắt đầu đợt thử nghiệm 3 tháng; cần gắn ngày ký trên CRM và log ngày trung tâm nghiệm thu lứa bài chấm thật đầu tiên đạt 4 tiêu chí |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Đo được hôm nay | Danh sách cơ hội bán hàng theo dõi chung với công ty phân phối chia cho chỉ tiêu doanh thu quý lấy từ mô hình Day 24 (sheet 5_Dòng tiền) |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Chưa biết cách đo | Quy trình bán chung với công ty phân phối chưa tách lý do rớt theo từng bước duyệt nên chưa đo riêng được khâu duyệt an toàn hay mua hàng |
| % khách chạy thử rồi ký thật | Chưa đo được, làm được trong 2 tuần | Cần bảng theo dõi danh sách 15-20 trung tâm tham gia chạy thử 3 tháng và số trung tâm ký hợp đồng trả phí chính thức |
| % người được cấp tài khoản thật sự dùng | Chưa đo được, làm được trong 2 tuần | Cần gắn log sự kiện trên hệ thống đếm số tài khoản giáo viên gửi hoặc duyệt ít nhất 5 bài thật mỗi tuần chia tổng tài khoản đã cấp |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Bảng hóa đơn tính phí cố định và phí bài vượt theo từng trung tâm; tỷ trọng nền ban đầu lấy từ Day 24 (sheet 2_Định giá, cơ cấu trung tâm nhỏ và lớn) |
