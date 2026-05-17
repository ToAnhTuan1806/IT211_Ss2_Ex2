Phân tích logic

- POST thường dùng để tạo mới tài nguyên
  Ví dụ: POST /api/customers
Mỗi lần gửi POST, server có thể tạo ra một khách hàng mới. Vì vậy POST thường không có tính idempotent.
- PUT thường dùng để cập nhật hoặc thay thế một tài nguyên cụ thể đã có.
  Ví dụ: PUT /api/customers/1
Gửi nhiều lần cùng một request PUT với cùng dữ liệu thì kết quả cuối cùng vẫn giống nhau. Vì vậy PUT có tính idempotent.

- Trong code ban đầu, lỗi nằm ở chỗ dùng chung POST cho cả tạo mới và cập nhật. 
  Nếu gửi customer có id nhưng server không tìm thấy id đó, chương trình lại tạo mới:
    customers.add(customer);
    return new ResponseEntity<>(customer, HttpStatus.CREATED);
Điều này sai nghiệp vụ vì cập nhật thì chỉ được sửa bản ghi đã tồn tại, 
    không được tự tạo bản ghi mới. Vì vậy dễ gây trùng dữ liệu.