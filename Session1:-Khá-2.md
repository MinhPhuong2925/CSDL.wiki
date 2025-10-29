# 1.	Xác định các thực thể và thuộc tính chính
- Thực thể: Khách hàng (Thuộc tính: mã khách hàng, họ tên, email, số điện thoại, địa chỉ)
- Thực thể: Sản phẩm (Thuộc tính: mã sản phẩm, tên sản phẩm, giá, mô tả, loại hàng)
- Thực thể: Đơn hàng (Thuộc tính: mã đơn, ngày đặt hàng, tổng tiền, trạng thái
- Thực thể: Nhân viên (Thuộc tính: mã nhân viên, họ tên, vị trí, ngày vào làm
# 2.	Xác định mối quan hệ giữa các thực thể
a. Khách hàng đặt Đơn hàng
- Mối quan hệ: 1- N . Một Khách hàng có thể đặt nhiều Đơn hàng, nhưng mỗi Đơn hàng chỉ thuộc về một Khách hàng cụ thể

b. Đơn hàng chứa Sản phẩm
- Mối quan hệ: N - N . Một Đơn hàng có thể chứa nhiều Sản phẩm, và một Sản phẩm có thể nằm trong nhiều Đơn hàng khác nhau. Bảng trung gian: Chi tiết đơn hàng được tạo ra để tách mối quan hệ N - N.

c. Nhân viên xử lý Đơn hàng
- Mối quan hệ: 1 – N . Một Nhân viên có thể xử lý nhiều Đơn hàng, nhưng mỗi Đơn hàng thường chỉ do một Nhân viên chính phụ trách xử lý


# 3. Vẽ bảng ERD

<img width="1637" height="808" alt="SS1 khá 2 drawio" src="https://github.com/user-attachments/assets/cfca7eb4-8a3c-4a94-afb2-84b1bef10840" />


# 4. Chỉ rõ khóa chính, khóa ngoại, và thuộc tính đa trị

- Thực thể: Khách hàng (Khóa chính: Mã khách hàng)
- Thực thể: Sản phẩm (Khóa chính: Mã sản phẩm)
- Thực thể: Nhân viên (Khóa chính: Mã nhân viên)
- Thực thể: Đơn hàng (Khóa chính: Mã đơn; Khóa ngoại: Mã khách hàng, Mã nhân viên, Mã sản phẩm)
- Chi tiết đơn hàng (Khóa ngoại: Mã đơn, Mã nhân viên, Mã sản phẩm)