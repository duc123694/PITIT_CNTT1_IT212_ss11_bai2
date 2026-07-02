## Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

### 1. Lỗ hổng của prompt thô sơ

Prompt: “Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]” chưa hiệu quả vì:

- Không có vai trò cụ thể cho AI, nên câu trả lời dễ chung chung.
- Không nêu ngữ cảnh nghiệp vụ của hệ thống chiết khấu.
- Không giải thích ý nghĩa các biến cũ như `a`, `b`, `c`.
- Không yêu cầu chuẩn đầu ra cụ thể như Javadoc, comment inline hay bảng mapping biến.
- Không đặt ràng buộc giữ nguyên logic code, nên AI có thể tự ý sửa thuật toán.

### 2. Prompt tối ưu theo cấu trúc 5 thành phần

Bạn có thể dùng prompt sau:

```text
Đóng vai Senior Java Developer kiêm Business Analyst trong dự án E-commerce.

Mục tiêu:
Hãy phân tích đoạn code Java cũ tính chiết khấu đơn hàng, giải thích rõ logic nghiệp vụ và bổ sung tài liệu hóa code để đội bảo trì có thể hiểu mà không làm thay đổi hành vi hiện tại.

Ngữ cảnh:
Đội dự án đang bảo trì một hàm cD do developer cũ để lại. Hàm này không có comment, tên biến khó hiểu như a, b, c. Đây là logic tính chiết khấu trước khi khách hàng thanh toán. Quy ước nghiệp vụ:
- a là tổng giá trị đơn hàng.
- b là loại thành viên:
  - b = 1 tương ứng Silver.
  - b = 2 tương ứng Gold.
- c là trạng thái voucher freeship:
  - c = true nghĩa là có voucher freeship.
  - c = false nghĩa là không có voucher freeship.

Ràng buộc:
- Không được thay đổi logic tính toán gốc.
- Không đổi kiểu dữ liệu, tên hàm hoặc thứ tự xử lý nếu không cần thiết.
- Phải map rõ từng biến cũ sang ý nghĩa nghiệp vụ.
- Phải chỉ ra các nhánh điều kiện chính của hàm.
- Phải sinh Javadoc chuẩn cho hàm.
- Phải thêm comment inline cho các dòng điều kiện hoặc phép tính phức tạp.
- Nếu có điểm nào không chắc chắn từ code, hãy ghi rõ là “giả định” thay vì tự bịa.

Định dạng đầu ra:
1. Bảng mapping biến.
2. Giải thích logic nghiệp vụ ngắn gọn.
3. Code Java đã được bổ sung Javadoc và inline comment.
4. Ghi chú rủi ro bảo trì nếu có.

Đây là đoạn code cần phân tích:
[Đoạn code]