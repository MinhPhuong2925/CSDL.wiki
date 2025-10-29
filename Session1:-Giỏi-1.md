# 1.	Xác định các thực thể và thuộc tính chính
- Thực thể: Khách sạn (Thuộc tính: mã khách sạn, tên, địa chỉ, số sao, mô tả, người quản lý; Khóa chính: Mã khách )
- Thực thể: Phòng (Thuộc tính: mã phòng, loại phòng (Deluxe, Standard...), giá mỗi đêm, tình trạng (trống, đã đặt), sức chứa; Khóa chính: Mã Khách sạn)
- Thực thể: Khách hàng (Thuộc tính: mã khách hàng, họ tên, email, số điện thoại, quốc tịch; Khóa chính: mã khách hàng)
- Thực thể: Đặt phòng (Thuộc tính: mã đặt phòng, ngày đặt, ngày nhận, ngày trả, tổng tiền, trạng thái (chờ, xác nhận, hủy); Khóa chính: mã đặt phòng)
- Thực thể: Thanh toán (Thuộc tính: mã thanh toán, phương thức (thẻ, chuyển khoản), ngày thanh toán, số tiền, trạng thái; Khóa chính: mã thanh toán)
- Thực thể: Đánh giá (Thuộc tính: mã đánh giá, điểm số, bình luận, ngày đăng)
# 2.	Xác định mối quan hệ giữa các thực thể
a. Một khách sạn có rất nhiều phòng
- Mối quan hệ: 1- N . 1 Khách sạn có Nhiều Phòng

b. Một khách hàng có thể đặt nhiều phòng (qua nhiều booking)
- Mối quan hệ: 1 - N . 1 Khách hàng có Nhiều Booking.

c. Một booking có thể gồm nhiều phòng
- Mối quan hệ: N – N . 1 Đặt phòng có nhiều phòng, và 1 Phòng có thể xuất hiện trong nhiều Đặt phòng (theo thời gian khác nhau). Tuy nhiên, tại một thời điểm, 1 Phòng chỉ thuộc về một Booking
- Bảng trung gian: Chi tiết đặt phòng

d. Một booking có đúng một thanh toán (nếu thành công)
- Mối quan hệ: 1 – 1 . 1 Đặt phòng cho 1 Thanh toán (nếu thành công), nhưng 1 Thanh toán chỉ dành cho 1 Đặt phòng.

e. Một khách hàng có thể viết nhiều đánh giá cho các khách sạn đã từng ở
- Mối quan hệ: N – N . 1 Khách hàng có thể viết Nhiều Đánh giá, và 1 Khách sạn nhận được Nhiều Đánh giá.

# 3. Xác định thực thể trung gian
- Thực thể Trung gian: Chi tiết đặt phòng (Thuộc tính: mã đặt phòng, mã phòng, ngày nhận thực tế, ngày trả thực tế, giá phòng lúc đặt, khóa:mã đặt phòng, mã phòng)

# 4. Vẽ bảng ERD


<img width="770" height="843" alt="khó1 drawio" src="https://github.com/user-attachments/assets/3867c750-085b-485e-8e78-a4d73b795676" />

