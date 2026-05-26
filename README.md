# 1. Thành phần của HTTP Request

- **Method:** `POST`  
  → Dùng để tạo dữ liệu mới trên server.

- **URL:** `/api/sanpham`  
  → Đường dẫn API xử lý sản phẩm.

- **Headers:**
  - `Host: example.com`  
    → Tên domain server.
  - `Content-Type: application/json`  
    → Dữ liệu gửi đi ở dạng JSON.
  - `Authorization: Bearer abc123`  
    → Token xác thực người dùng.
  - `Content-Length: 48`  
    → Độ dài dữ liệu body.

- **Body:**
```json
{"ten":"Laptop","gia":15000000,"tonkho":10}
```

# 2. Thành phần của HTTP Response
Status line: HTTP/1.1 201 Created
Headers:
Date → thời gian phản hồi
Content-Type → kiểu dữ liệu trả về
Location → URL tài nguyên vừa tạo
Body:
{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
Mã 201 Created
Thuộc nhóm: 2xx (Success)
Ý nghĩa: Tạo tài nguyên thành công.

# 3. GET /api/sanpham/999 không tồn tại
Mã trả về: 404 Not Found
Ý nghĩa: Server không tìm thấy tài nguyên yêu cầu.

# 4. Lỗi xử lý phía server
Mã thường dùng: 500 Internal Server Error
Thuộc nhóm: 5xx (Server Error)
Ý nghĩa: Server gặp lỗi nội bộ khi xử lý request.