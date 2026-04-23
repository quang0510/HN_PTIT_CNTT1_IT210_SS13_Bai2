Tại sao Hibernate bắt buộc phải có @Id?
Định danh duy nhất: Hibernate (ORM) quản lý các đối tượng trong
bộ nhớ tương ứng với các hàng trong Database. @Id dùng để đánh dấu thuộc tính là Khóa chính (Primary Key).
Không có khóa chính, Hibernate không thể phân biệt được các bản ghi, 
không thể thực hiện các thao tác quan trọng như update(), delete() hay findById().

Persistence Context: Hibernate dựa vào ID để quyết định xem một đối tượng là "mới" 
(cần INSERT) hay "đã tồn tại" (cần UPDATE).

Cách cấu hình tên bảng khác với tên Class? Mặc định, Hibernate sẽ lấy tên Class làm tên bảng.
Để đổi tên bảng theo quy định (ví dụ: medicines), chúng ta sử dụng Annotation @Table(name = "tên_bảng") 
đặt ngay phía dưới @Entity.