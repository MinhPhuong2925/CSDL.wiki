# 1.	Xác định các thực thể và thuộc tính chính
- Thực thể: Sinh viên (Thuộc tính: mã sinh viên, họ tên, ngày sinh, giới tính, email, khoa)
- Thực thể: Môn học (Thuộc tính: mã môn, tên môn, số tín chỉ, khoa phụ trách)
- Thực thể: Giảng viên(Thuộc tính: mã giảng viên, họ tên, học vị, email, khoa)
- Thực thể: Lớp học phần (Thuộc tính: mã lớp học phần, học kỳ, năm học, phòng học)
# 2.	Xác định mối quan hệ giữa các thực thể
a. Giảng viên dạy Lớp học phần nào
- Mối quan hệ: 1- N . Một giảng viên có thể dạy nhiều lớp học phần, nhưng một lớp học phần chỉ do một giảng viên phụ trách chính

b. Lớp học phần thuộc về Môn học nào
- Mối quan hệ: N - 1 . Một môn học có thể có nhiều lớp học khác nhau theo kỳ học, nhưng mỗi lớp học phần chỉ thuộc về một môn học cụ thể

c. Sinh viên đăng ký Lớp học phần nào
- Mối quan hệ: N – N . Một sinh viên có thể đăng ký nhiều lớp học phần, và một lớp học phần có thể có nhiều sinh viên đăng ký
- Bảng trung gian: Đăng ký được tạo ra để tách mối quan hệ N - N.

# 3. Vẽ bảng ERD

<img width="1637" height="951" alt="SS1 drawio" src="https://github.com/user-attachments/assets/3d5b3661-8a68-4488-86bb-856a8246b7e1" />

# 4. Chỉ rõ khóa chính, khóa ngoại, và thuộc tính đa trị

- Thực thể: Sinh viên (Khóa chính: Mã sinh viên)
- Thực thể: Môn học (Khóa chính: Mã môn; Khóa ngoại: Mã sinh viên)
- Thực thể: Giảng viên(Khóa chính: Mã giảng viên)
- Thực thể: Lớp học phần (Khóa chính: Mã lớp học phần; Khóa ngoại: Mã giảng viên)
- Đăng kí (Khóa ngoại: Mã sinh viên, mã học phần)