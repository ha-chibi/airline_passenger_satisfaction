# Phân tích mức độ hài lòng của hành khách hàng không

Dự án tìm hiểu xem hành khách nào hài lòng với chuyến bay, và điều gì đi cùng với sự hài lòng đó.

## Giới thiệu

Hãng bay muốn khách hài lòng hơn thì trước hết phải biết khách đang chưa hài lòng ở đâu. Nhóm mình dùng tệp `test.csv` (25.976 phiếu khảo sát, 25 cột) để trả lời câu hỏi này bằng phân tích mô tả.

Các bước cơ bản:

1. Đọc và xem qua dữ liệu.
2. Làm sạch: bỏ cột số thứ tự, loại 83 dòng thiếu giờ trễ đến (còn 25.893 dòng).
3. So sánh tỷ lệ hài lòng giữa các nhóm khách.
4. Vẽ biểu đồ và rút ra nhận xét.

Vài điều nhóm thấy được:

- Chỉ khoảng **43,9%** hành khách hài lòng.
- Hạng Business hài lòng 69,5%, trong khi hạng Eco chỉ 19,4%.
- Khách đi công tác hài lòng hơn hẳn khách đi việc riêng (58,8% so với 10%).
- Làm thủ tục trực tuyến, giải trí và wifi là những điểm khác biệt rõ nhất giữa hai nhóm.

Lưu ý: đây là những mối liên hệ, chưa phải nguyên nhân. Điểm dịch vụ bằng 0 chưa rõ ý nghĩa nên không được tính vào điểm trung bình.


## Đóng góp

- Nguyễn Hà Chi_A52529 (Trưởng nhóm): phân chia nhiệm vụ, đọc dữ và khám phá dữ liệu( phần 1), làm sạch dữ liệu( phần 2)
- Phùng Thị Kiều Trang_A55091: biến đổi dữ liệu( phần 3) và phân tích dữ liệu, trả lời câu hỏi( phần 4), làm readme 
- Lương Ngọc Khánh_A55118: biểu đồ và trực quan hoá( phần 5), làm bài thuyêt trình
