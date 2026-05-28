1. REST yêu cầu dùng danh từ (số nhiều) cho URL, không dùng động từ là Đúng.
Trong REST API, URL nên biểu diễn tài nguyên (resource) bằng danh từ số nhiều, còn hành động sẽ do HTTP Method quyết định.

Ví dụ đúng
/students
/products/1
Ví dụ sai
/getStudents
/deleteProduct/1

2. Ví dụ đúng và sai cho API quản lý sinh viên
   Ví dụ đúng
   GET /students
   POST /students

   Ví dụ sai
   GET /getAllStudents
   DELETE /removeStudent/5

   3. Ý nghĩa các HTTP Methods
      Method	     Mục đích chính	               Có body không? (thường)
      GET	         Lấy dữ liệu	               Không
      POST	         Thêm mới dữ liệu	           Có
      PUT	         Cập nhật toàn bộ dữ liệu	   Có
      PATCH	         Cập nhật một phần dữ liệu	   Có
      DELETE	     Xóa dữ liệu	               Thường không
4. Phân biệt PUT và PATCH
PUT dùng để cập nhật toàn bộ tài nguyên, nên các trường không gửi lên có thể bị ghi đè.
PATCH chỉ cập nhật các trường được gửi lên, các trường khác giữ nguyên.

   5. HTTP Status Codes
      Mã	   Ý nghĩa	                                                Tình huống ví dụ
      200	OK – Thành công	                                         Lấy danh sách sinh viên thành công
      201	Created – Tạo mới thành công	                         Thêm sinh viên mới thành công
      204	No Content – Thành công nhưng không có dữ liệu trả về	 Xóa sinh viên thành công
      400	Bad Request – Request không hợp lệ	                     Thiếu dữ liệu hoặc sai định dạng JSON
      404	Not Found – Không tìm thấy tài nguyên	                 Không tìm thấy sinh viên có id = 10
      500	Internal Server Error – Lỗi phía server	                 Lỗi database hoặc lỗi code backend