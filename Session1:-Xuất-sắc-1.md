# 1.	Xác định các thực thể và thuộc tính chính
- Thực thể: Người dùng (User) (Thuộc tính: mã người dùng, tên, email, mật khẩu, vai trò (student/instructor/admin); Khóa chính: mã người dùng)
- Thực thể: Sự kiện (Event) (Thuộc tính: mã sự kiện,tên, mô tả, địa điểm, thời gian bắt đầu – kết thúc, người tổ chức (organizer_id); Khóa chính: mã sự kiện)
- Thực thể: Loại vé (TicketType) (Thuộc tính: mã loại vé, tên vé (VIP, Regular...), giá, số lượng tối đa, event_id; Khóa chính: mã loại vé)
- Thực thể: Danh mục (Category) (Thuộc tính: mã danh mục, tên danh mục; Khóa chính: mã danh mục)
- Thực thể: Bài học (Lesson) (Thuộc tính: mã bài học, tiêu đề, nội dung, thời lượng, thuộc khóa học; Khóa chính: mã bài học)
- Thực thể: Bài kiểm tra (Quiz) (Thuộc tính: mã quiz, tiêu đề, số câu hỏi, thuộc bài học nào; Khóa chính: mã quiz)
- Thực thể: Kết quả (Result) (Thuộc tính: mã kết quả, điểm, ngày làm, thuộc về học viên nào, thuộc về quiz nào; Khóa chính: mã kết quả)
# 2.	Xác định mối quan hệ giữa các thực thể
a. Một giảng viên có thể dạy nhiều khóa học
- Mối quan hệ: 1- N . 1 Giảng viên dạy Nhiều Khóa học

b. Một khóa học thuộc về một danh mục
- Mối quan hệ: N - 1 . Nhiều Khóa học thuộc 1 Danh mục

c. Một khóa học có nhiều bài học, mỗi bài học có thể có quiz
- Mối quan hệ: 1 – N . Khóa học có nhiều Bài học (1:N), 1 Bài học có nhiều Quiz (1:N)

d. Một học viên có thể học nhiều khóa học
- Mối quan hệ: N – N . 1 Học viên học Nhiều Khóa học, 1 Khóa học có Nhiều Học viên.

e. Một học viên có thể làm nhiều quiz, mỗi lần làm có một Result riêng
- Mối quan hệ: N – N . 1 Học viên làm Nhiều quiz, 1 Quiz có Nhiều Result (bởi nhiều học viên)

# 3. Vẽ bảng ERD

<img width="894" height="827" alt="khó 2 drawio" src="https://github.com/user-attachments/assets/101c3da8-fa15-43b8-8b61-3f3d4f511d43" />

# 4. Đề xuất thêm bảng Payment hoặc Certificate để mở rộng hệ thống
- Nếu thêm bảng Payment gồm các thuộc tính mã thanh toán (khóa chính), ngày thanh toán, phương thức, trạng thái (đã nộp, chưa nộp), khóa ngoại: mã người dùng, mã khóa
- Mối quan hệ: 

+) 1 - N: 1 học viên có thể thanh toán cho nhiều khóa

+) 1 - N : 1 khóa có thể có nhiều khoản thanh toán
