# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Trung tâm ngoại ngữ (tổ chức) trả phí thuê bao hằng tháng (3.900.000 đ/tháng cho 600 bài đầu + 5.500 đ/bài vượt) từ ngân sách giờ chấm bài của giáo viên; công ty phân phối giải pháp giáo dục là đối tác kênh bán hàng nhận chia 20% doanh thu.
- Ai dùng: Giáo viên và bộ phận học vụ tại trung tâm ngoại ngữ trực tiếp dùng hệ thống hằng tuần để tải bài viết, nhận bản chấm/nhận xét AI và rà soát lại các bài sát ngưỡng điểm hoặc bị khiếu nại (không phải cùng cá nhân ký hợp đồng như B2C).
- Chạm người dùng cuối: Có bên trung gian là một công ty phân phối giải pháp giáo dục ở khâu giới thiệu bán hàng, nhưng ChấmNhanh trực tiếp đào tạo giáo viên và triển khai tại trung tâm; còn học viên cuối không có tài khoản hay tương tác trực tiếp trên bề mặt mang thương hiệu ChấmNhanh mà chỉ nhận kết quả nhận xét thông qua giáo viên.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến trực tiếp từ ngân sách của trung tâm ngoại ngữ (đối tác phân phối chỉ nhận 20% hoa hồng bán hàng), người dùng trực tiếp hằng tuần là giáo viên và bộ phận học vụ của trung tâm, và chúng tôi không chạm trực tiếp học viên cuối qua ứng dụng hay thương hiệu riêng.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2B" (slide 37) của deck Day 27.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được ★ | Chưa đo được, làm được trong 2 tuần | Chưa có số thực tế vì đang chuẩn bị chạy thử nghiệm 3 tháng; cần gắn ngày ký trên CRM và log ngày trung tâm hoàn tất nghiệm thu lứa bài chấm thật đầu tiên đạt chuẩn 4 tiêu chí |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Đo được hôm nay | Danh sách cơ hội bán hàng (pipeline) phối hợp cùng công ty phân phối giải pháp giáo dục chia cho chỉ tiêu doanh thu quý từ mô hình Day 24 (sheet 5_Dòng tiền) |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Chưa biết cách đo | Chưa có trường ghi nhận lý do rớt theo từng bước duyệt trong quy trình bán chung với công ty phân phối nên chưa tách được tỷ lệ rớt riêng ở khâu duyệt an toàn hay mua hàng |
| % khách chạy thử rồi ký thật | Chưa đo được, làm được trong 2 tuần | Cần lập bảng theo dõi danh sách 15–20 trung tâm vào chương trình thử nghiệm 3 tháng và ghi nhận số trung tâm chuyển sang hợp đồng trả phí chính thức |
| % người được cấp tài khoản thật sự dùng | Chưa đo được, làm được trong 2 tuần | Cần gắn log sự kiện trên hệ thống ChấmNhanh đếm số tài khoản giáo viên có gửi hoặc duyệt ít nhất 5 bài thật trong tuần chia tổng số tài khoản giáo viên đã cấp |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Hệ thống hóa đơn tính phí cố định và phí bài vượt theo từng trung tâm; ước lượng nền ban đầu lấy từ Day 24 (sheet 2_Định giá, cơ cấu trung tâm nhỏ và trung tâm lớn) |
